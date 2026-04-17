# CBM（codebase-memory-mcp）深度剖析

承接 `gitnexus_deep_dive.md` —— 聚焦 CBM 的**持久化 + 多 pass 管线 + 项目范围**三块核心。GitNexus 教"AI agent 生态怎么做"，CBM 教"大规模代码索引工程怎么做"。

关注问题：
1. CBM 的持久化方案到底做到什么级别？和我们 gzip-JSON 的简单方案差距在哪？
2. 多 pass 管线究竟是什么（之前在 competitive_landscape 里有过误判）？
3. 它的"项目范围"怎么处理？对我们的 `project_scope_confirmation.md` 方案有什么借鉴？

---

## 一、项目全貌

```
src/
  main.c                       主入口
  foundation/                  基础设施（arena / compat / thread / fs ）
  store/          5701 行      SQLite 图存储（核心！）
    store.h   645 行           对外 API（node/edge/file_hash 类型 + 查询接口）
    store.c  5056 行           实现
  pipeline/                    多 pass 管线（核心！）
    pipeline.c                 编排 4 个 phase
    pipeline_incremental.c     增量索引
    pass_*.c  (20 个 pass)     每个 pass 一个文件
  discover/                    文件发现
    discover.c     522 行      目录遍历 + 嵌套 gitignore 栈
    gitignore.c    381 行      自实现的 gitignore 匹配器（完整 spec）
    language.c                 语言检测
    userconfig.c               用户配置扩展（.cbmignore 等）
  mcp/            4150 行      MCP server（14 个 tool）
  cypher/                      Cypher 子集解释器
  semantic/                    语义关系分析
  simhash/                     相似度 / MinHash
  graph_buffer/                构建期内存图
  traces/                      运行时 trace 摄取
  watcher/                     文件监听
```

**数量级**：核心代码 ~15,000 行 C。对比本项目 Python 源码 80,000 行 —— CBM 更精炼，但信息密度高。

---

## 二、SQLite Schema（最值得偷的设计）

`store/store.c:214-257` 的建表 DDL，5 张表搞定一切：

### 1. projects（项目注册表）
```sql
CREATE TABLE projects (
    name TEXT PRIMARY KEY,
    indexed_at TEXT NOT NULL,      -- ISO 8601
    root_path TEXT NOT NULL
);
```
**一个 SQLite 数据库可管多项目**。这和我们当前 `.tree-sitter-cache/` 只管一个项目不同。

### 2. file_hashes（增量索引的根基）
```sql
CREATE TABLE file_hashes (
    project TEXT NOT NULL REFERENCES projects(name) ON DELETE CASCADE,
    rel_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    mtime_ns INTEGER NOT NULL DEFAULT 0,
    size INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (project, rel_path)
);
```
- `ON DELETE CASCADE` —— 删项目时所有 hash 自动清掉
- **mtime_ns + size 先粗筛，不匹配才算 sha256** —— 和本项目 `project_index.py` 思路一致

### 3. nodes（核心！）
```sql
CREATE TABLE nodes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    project TEXT NOT NULL REFERENCES projects(name) ON DELETE CASCADE,
    label TEXT NOT NULL,            -- Function / Class / Method / Module / File / Folder / ...
    name TEXT NOT NULL,             -- short name
    qualified_name TEXT NOT NULL,   -- full dotted path
    file_path TEXT DEFAULT '',
    start_line INTEGER DEFAULT 0,
    end_line INTEGER DEFAULT 0,
    properties TEXT DEFAULT '{}',   -- 任意 JSON 扩展
    UNIQUE(project, qualified_name)
);
```

**三个关键设计决策**：
- **label 是开放字符串**，不是枚举 —— 加新类型不改 schema
- **properties 是 JSON** —— 扩展字段不改 schema
- **`UNIQUE(project, qualified_name)`** —— 符号级稳定 ID（和 codesight 的 `file::qualified_name#kind` 同思路但更简洁）

### 4. edges（核心！）
```sql
CREATE TABLE edges (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    project TEXT NOT NULL,
    source_id INTEGER NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    target_id INTEGER NOT NULL REFERENCES nodes(id) ON DELETE CASCADE,
    type TEXT NOT NULL,              -- CALLS / HTTP_CALLS / IMPORTS / CONTAINS_FILE / ...
    properties TEXT DEFAULT '{}',
    url_path_gen TEXT GENERATED ALWAYS AS (json_extract(properties,'$.url_path')),
    UNIQUE(source_id, target_id, type)
);
```

**精妙点**：
- `type` 开放字符串 —— 加新关系不改 schema
- **`GENERATED ALWAYS AS (json_extract(...))`** —— SQLite 的生成列，从 JSON properties 自动拍平 url_path 字段，可以建索引做高速查询。**这是用 SQLite 做图数据库的老练手法**。
- `ON DELETE CASCADE` —— 删节点时连带删边

### 5. FTS5 虚拟表（BM25 全文搜索）
```sql
CREATE VIRTUAL TABLE nodes_fts USING fts5(
    name, qualified_name, label, file_path,
    content='',                       -- 无内容模式，只存倒排索引
    tokenize='unicode61 remove_diacritics 2'
);
```

**`content=''`（contentless 模式）+ camelCase 拆分**：
- 不存文本副本，只存索引 → 省空间
- 插入时把 `getUserName` 拆成 `get`/`user`/`name` 再喂给 FTS5 → 查 "user" 也能命中
- **FTS5 不可用时静默降级**（编译时不强依赖）

---

## 三、多 pass 管线（修正之前的误判）

### 之前的误解

在 `competitive_landscape.md` 里我写过："本项目 `edge_extractors/` 已经是按语言拆，不需要抄多 pass 管线"。

**核对后**：这个判断**方向对，但理解不全**。

### 管线真实结构

`pipeline.c:815-870` 的 `cbm_pipeline_run`：

```
Phase 0: userconfig_load        读取 .cbm/user_config.json（自定义扩展名等）
Phase 1: discover               文件发现 + 嵌套 gitignore 栈
Phase 2: extraction             ← 这里是多 pass 的主战场
   ├── pass_structure           (串行) 建 Project/Folder/File 节点 + CONTAINS_FILE 边
   ├── pass_definitions         (可并行) 抽取函数/类/方法定义
   ├── pass_calls               (可并行) 抽取 CALLS / HTTP_CALLS 边
   └── ...其余 extraction 并行
Phase 3: enrichment             语义增强
   ├── pass_decorator_tags
   ├── pass_similarity          (MinHash 近似相似)
   ├── pass_semantic_edges      (USES / CONFIGURES / ...)
   ├── pass_configlink          (配置文件 → 代码引用)
   ├── pass_k8s                 (Kubernetes 特殊处理)
   └── pass_tests               (测试映射到被测)
Phase 4: dump_and_persist       graph_buffer → SQLite 落盘 + hash 更新
```

**20 个 pass 实际分 4 阶段调度**（不是平铺）：

| Phase | 性质 | 并行性 |
|-------|------|--------|
| userconfig | 初始化 | 串行 |
| discover | I/O 密集 | 单线程 |
| extraction | CPU 密集 | **按文件并行**（>50 文件启动） |
| enrichment | 跨文件关联 | 串行（依赖全量节点） |
| dump | I/O 密集 | 串行事务写入 |

### 核心洞察

**多 pass 管线的价值不是"按阶段拆"，是"阶段之间的并行边界"**：
- extraction 阶段所有文件**可以并行**（每个文件独立抽取，汇入同一个 graph_buffer）
- enrichment 阶段**必须串行**（要全部节点就位才能做跨文件关联）
- **这个并行边界用阶段划分才能清晰表达**

### 对本项目的启示（修正版）

之前说"本项目已是按语言拆架构，不需要多 pass" —— **这个判断对单个文件处理来说是对的**，但如果**本项目要扩展到"抽取符号 → 做跨文件 PageRank → 落盘"**这种跨文件管线，CBM 的阶段划分就值得参考。

具体到当前计划：
- **现阶段不需要**。project_scope_confirmation 方案里加 source_paths 参数这种小改动，不值得引入管线架构。
- **未来需要**的时机：想支持"增量索引 + 符号级持久化 + 跨文件分析"时，应该参考 CBM 的 phase 划分。

---

## 四、项目范围：嵌套 gitignore（对我们 project_scope 方案直接相关）

`discover/discover.c` 的处理远超我们方案里的"读根目录 .gitignore"。

### CBM 支持三种 ignore 源

```c
cbm_gitignore_t *gitignore;    // 根目录 .gitignore
cbm_gitignore_t *cbmignore;    // 根目录 .cbmignore（CBM 特有）
cbm_gitignore_t *local_gi;     // 当前子目录的 .gitignore（嵌套）
```

### 嵌套 gitignore 的处理（`discover.c:360-371`）

```c
static cbm_gitignore_t *try_load_nested_gitignore(const walk_frame_t *frame) {
    if (frame->local_gi || frame->prefix[0] == '\0') return NULL;
    char gi_path[CBM_SZ_4K];
    snprintf(gi_path, sizeof(gi_path), "%s/.gitignore", frame->dir);
    struct stat gi_st;
    if (stat(gi_path, &gi_st) == 0 && S_ISREG(gi_st.st_mode)) {
        return cbm_gitignore_load(gi_path);
    }
    return NULL;
}
```

**走进 `subdir/` 时**，如果 `subdir/.gitignore` 存在，就加载它，**作为局部规则叠加**。**这是 git 本身的行为**，只有真正实现过的才知道。

### 自实现的 gitignore 匹配器（`discover/gitignore.c` 381 行）

处理了完整 gitignore 规范：
- `*` 匹配非 `/`
- `**` 匹配任意路径段
- `?` 单字符
- `[abc]` / `[a-z]` 字符类
- `!` 前缀取反
- 尾部 `/` 仅目录
- 含 `/` 的是 rooted 模式（锚定在 base）

**没有依赖 `libgit2` 或其他库**，完全自实现。

### 对我们方案的启示

`project_scope_confirmation.md` 的 T2 任务说 "接入 `.gitignore`"。**细节比想象中多**：

| 细节 | 方案里的描述 | CBM 实际做的 |
|------|-------------|-------------|
| 根目录 .gitignore | ✅ 说了 | ✅ |
| 嵌套 .gitignore | ❌ 没提 | ✅ 走到子目录时动态加载 |
| 项目自定义 ignore | ✅ 说了（"未来"） | ✅ .cbmignore 已实现 |
| 匹配器实现 | "用 pathspec 库" | 自实现 381 行 |
| 取反模式（!） | ❌ 没考虑 | ✅ |

**建议修订 project_scope 方案**：T2 直接用 Python 的 `pathspec` 库（它处理了上面所有细节），不要自己写匹配器。但要**在方案里注明"嵌套 .gitignore 的处理"**，否则 monorepo 场景会漏。

---

## 五、detect_changes vs modification_guard（两种合成决策）

### CBM detect_changes（`mcp.c:3320`）

**思路**：
```
输入: project + base_branch (默认 main) + scope (files/symbols/impact)
步骤:
  1. git diff --name-only base_branch...HEAD → 变更文件列表
  2. git diff --name-only (未提交)          → 加入列表
  3. 对每个文件调 find_nodes_by_file → 找定义在此文件里的符号
  4. (可选) 对每个符号做 BFS 下游遍历
  5. 返回 impacted[] 数组
```

**特点**：
- **基于 git diff**，不是符号名
- **粒度**：文件 → 符号列表 + 下游 BFS
- **无合成裁决**：返回"受影响符号 + 下游"，让调用方自己解读
- **安全**：`cbm_validate_shell_arg` 拒绝 shell 元字符（防命令注入）

### 对比本项目 modification_guard

| 维度 | CBM detect_changes | 本项目 modification_guard |
|-----|-------------------|-------------------------|
| 入口 | git diff（整体视角） | 单个符号名 |
| 输出 | 受影响符号列表 + BFS 下游 | SAFE/CAUTION/REVIEW/UNSAFE + 行动建议 |
| 用户场景 | "我改完想看看都影响了啥" | "我想改这个，会不会炸" |
| 决策合成 | 不做，给数据 | 做，给结论 |

### 对本项目的启示

**两者互补，不是竞争**。可以考虑：

1. **在本项目加一个对应 CBM detect_changes 的工具**（`trace_diff_impact` 之类），入口是 git diff
2. 或者让 **modification_guard 接受"文件列表"输入**，批量评估
3. **保留 SAFE/CAUTION/REVIEW/UNSAFE 的合成决策** —— 这是本项目的差异化

现阶段**先不做**。但值得记在 ding_notes/plans 的未来想法里。

---

## 六、对本项目的具体落地参考

### 修正之前文档里的几处

**1. competitive_landscape.md 里"多 pass 管线"那条**

原文说："本项目 edge_extractors 已是按语言拆，不需要重构"。**这个结论对，但理由不全**。正确理由是：

- 本项目**单个文件处理**已经按语言拆好
- CBM 的多 pass 解决的是**跨文件管线的并行边界**，这是一个**本项目还没遇到的问题**
- 如果未来本项目要做"增量索引 + 跨文件分析"，再抄多 pass 也来得及

**2. project_scope_confirmation.md 的 T2 任务**

原方案说："调用已有的 gitignore_detector.py 或用 pathspec 库"。**应该补充**：

- 本项目 `gitignore_detector.py` 只是启发式判断，**不是真正的 gitignore 匹配器**（核对确认）
- 建议直接用 Python 的 `pathspec` 库
- **要考虑嵌套 `.gitignore`**（monorepo 场景会漏）

### 新增的参考价值

**Node/Edge 的 `properties_json` 设计（P1 价值）**

如果本项目未来做"持久化符号索引"（project_scope_confirmation 方案之外的独立工作），schema 可以学 CBM：
- `label` / `type` 是开放字符串
- `properties` 是 JSON 字典
- 加新字段不改 schema

这比 codesight 的 `Symbol` dataclass 更灵活（dataclass 加字段要改版本号 + 迁移）。

**SQLite 生成列（P3 价值）**

`edges.url_path_gen` 的做法在本项目 JSON 持久化方案里用不上，但**如果未来从 JSON 升级到 SQLite**，这是标准操作。

**FTS5 contentless + camelCase 拆分（P3 价值）**

全文搜索场景本项目暂时用不到，但**如果未来要做"按符号名模糊搜索"**，这是参考。

---

## 七、CBM 的 **不** 值得抄

### 1. 纯 C 栈

5056 行单文件 store.c、4150 行 mcp.c。对 Python 项目来说维护成本爆表。

### 2. 自实现 gitignore 匹配器

381 行。Python 有 `pathspec` 库成熟方案，不用造轮子。

### 3. Cypher 子集解释器

`cypher/cypher.c` 是整个 DSL 实现。对本项目这个量级，MCP 工具参数化已经够用，不需要暴露 DSL。

### 4. 20 个 pass 的野心

很多 pass（`pass_k8s`、`pass_compile_commands`、`pass_envscan`）是 CBM 的垂直能力。本项目不做这些。

---

## 八、修订后的行动清单

### 立即可做（`project_scope_confirmation.md` 落地时）

- [ ] T2 用 Python `pathspec` 库而非启发式 detector
- [ ] T2 支持嵌套 `.gitignore`（walk 到子目录时动态加载）
- [ ] T3 `ProjectIndex` 加字段时，**`properties: dict` 留扩展位**（借 CBM 的 JSON properties 思想）

### 放长期 idea（不急）

- [ ] 考虑"diff-based 批量影响分析"工具（对标 CBM detect_changes）
- [ ] 如果未来符号索引要升级到 SQLite，参考 CBM 的 5 表 schema

---

## 九、和 GitNexus 的互补定位

```
GitNexus:  教 AI agent 生态怎么做（skill / hooks / CLAUDE.md / MCP Prompt）
CBM:       教大规模代码索引工程怎么做（SQLite schema / 多 pass 管线 / 嵌套 ignore）
两者合起来 = 完整参照系:
  上层设计用 GitNexus，底层工程用 CBM
```

对本项目：
- **上层（skill / 决策）**跟 GitNexus 学
- **底层（索引 / 持久化）**跟 CBM 学
- **中层（工具决策合成）**守住 modification_guard 的独特定位
