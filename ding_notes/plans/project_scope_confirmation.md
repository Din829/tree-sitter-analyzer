# 项目范围确认机制

解决 `get_project_summary` 把 `reference_projects/` 扫进本项目的根因问题。思路：让 agent 首次使用前猜一次范围、问用户确认、落盘记住。

## 一、问题

`project_index.py` 的 `_list_files()` 用硬编码的 11 项 skip_dirs 黑名单，不读 `.gitignore`，不接受外部排除参数。后果：

- 本项目实测扫进 7,089 个文件，实际源码只有 179 个 py
- PageRank 的 critical nodes 7 个里 6 个来自 `reference_projects/codesight-mcp`（IndexStore / Symbol / PipelineResult ...）
- 下游的 `modification_guard` 架构分数、`trace_impact` 影响面都被污染

同一份病根引发 [get_project_summary_bugs.md](../analysis/get_project_summary_bugs.md) 里 7 个 bug 的其中 3-4 个（#1 #4 #7 直接相关，#3 部分相关）。

## 二、目标

三个原则（按优先级）：

1. **节省人手动** — 绝大多数情况零配置
2. **灵活** — 不同项目可以不同范围，项目结构变了能重新确认
3. **准确** — 用户亲口确认过的范围，不会猜错

## 三、方案概览

```
┌─────────────────────────────────────────────────────┐
│  用户: "帮我分析这个项目"                             │
│         ↓                                            │
│  Claude Code 加载 project-scope skill                │
│         ↓                                            │
│  读 .tree-sitter-cache/project-index.json            │
│         ↓                                            │
│  ┌──────────────┐         ┌──────────────────────┐  │
│  │ 已 confirmed │         │ 未 confirmed / 无缓存 │  │
│  │      ↓       │         │          ↓           │  │
│  │  直接使用    │         │  进入确认流程         │  │
│  └──────────────┘         └──────────────────────┘  │
│                                    ↓                │
│                     读 .gitignore + pyproject.toml   │
│                     猜测合理范围                      │
│                                    ↓                │
│                     向用户呈现猜测 + 可调整选项       │
│                                    ↓                │
│                     用户确认 → confirm_project_scope │
│                                    ↓                │
│                     写 scope 字段 + user_confirmed   │
└─────────────────────────────────────────────────────┘
```

关键点：**"猜"在 skill 里做**（灵活），**"存"和"查"在工具里做**（稳定）。两者分离。

## 三点五、与 analysis 文档的证据关联

本方案的关键设计决策都有 analysis 层的证据支撑：

| 方案决策 | 证据来源 | 要点 |
|---------|---------|------|
| 为什么做这个方案 | `get_project_summary_bugs.md` | 7 个 bug 里 #1 #4 #7 直接同根，#3 部分同根 |
| .gitignore 联动的正确姿势 | `cbm_deep_dive.md` 第四节 | 嵌套 `.gitignore` 栈（git 原生行为）+ 项目自定义 ignore 文件 |
| 为什么不自己实现 gitignore 匹配器 | `cbm_deep_dive.md` 第七节 | CBM 写了 381 行 C 自实现；Python 有 `pathspec` 库成熟方案 |
| scope 字段序列化策略 | `codesight_notes.md` 第二段 | codesight 故意存 `list[dict]` 而非 `list[Symbol]` 以支持 schema 演进 |
| 未来扩展到多仓是什么样 | `gitnexus_deep_dive.md`（repo-manager） | `~/.gitnexus/registry.json` 全局索引 + 每 repo 局部 `.gitnexus/` |

这些关联不是装饰——**后续如果 skill 层出现需要深度验证的问题，直接回头看对应 analysis 文档即可**。

## 四、任务拆解

### 工具侧（动 Python 代码）

**T1：`project_index.py` 支持范围参数**

- 给 `ProjectIndexManager.build()` 加两个可选参数：`source_paths: list[str] | None`、`exclude_paths: list[str] | None`
- `_list_files()` 在现有黑名单过滤基础上，叠加这两个参数
- 向后兼容：不传参数时保持当前行为

**T2：`project_index.py` 默认尊重 `.gitignore`**

实现要点（根据 CBM 深挖修订）：

- **必须用 `pathspec` 库**，不能用现有 `gitignore_detector.py`
  - 核对确认：`gitignore_detector.py` 只是启发式判断"要不要给 rg/fd 加 `--no-ignore`"，**不是真正的 gitignore 规则解析/匹配器**
  - `pathspec 0.12.1` 已在 `uv.lock` 里（作为间接依赖），**无需新增依赖声明**
- **必须支持嵌套 `.gitignore`**（参考 `cbm_deep_dive.md` 第四节）
  - 走到子目录时，如果存在子目录 `.gitignore`，加载并**叠加**到当前规则（git 原生行为）
  - 不做这一步，monorepo 场景会漏掉子项目的排除规则
- **支持项目级自定义 ignore 文件**
  - 文件名建议 `.tree-sitter-analyzer-ignore` 或更短的 `.tsa-ignore`（参考 GitNexus 的 `.gitnexusignore` / CBM 的 `.cbmignore`）
  - 用途：git 追踪但不想索引的目录（如 `docs/`、大型 fixture 等）
  - 三层叠加：根 `.gitignore` + 嵌套 `.gitignore` + `.tsa-ignore`
- **加开关**：`respect_gitignore: bool = True`，让调用方能强制关掉（CI 测试等场景可能需要）
- **特殊环境变量**（借 GitNexus 做法）：`TSA_NO_GITIGNORE=1` 时只读 `.tsa-ignore`，便于 `.gitignore` 写错时临时绕过

**反对做的事**：
- ❌ 不自己实现 gitignore 匹配器（CBM 用 C 写了 381 行；Python 生态有 pathspec，没必要造轮子）
- ❌ 不使用 `gitignore_detector.py` 作为过滤器（它的语义是"探测干扰"，不是"应用规则"）

**T3：`ProjectIndex` dataclass 扩展范围字段**

新增字段（均带默认值，使用 `.get(key, default)` 读取兼容旧缓存）：

```python
source_paths: list[str] = field(default_factory=list)    # 用户确认的源码目录
excluded_paths: list[str] = field(default_factory=list)  # 用户确认的排除目录
user_confirmed: bool = False                             # 用户是否确认过范围
confirmed_at: float = 0.0                                # 确认时间戳
```

**schema 兼容策略**（核对发现的细节）：

- 现有 `load()` 在 `schema_version` 不匹配时**直接丢弃全部缓存**（project_index.py:240-246），这对加字段场景**太激进**
- **本次加字段不需要 bump SCHEMA_VERSION** —— 新字段在 `load()` 里用 `.get(key, default)` 读取即可向后兼容
- 只有**破坏性变更**（字段重命名、语义改变）才 bump SCHEMA_VERSION
- 长期建议（不属于本方案）：区分 major/minor schema version，minor 级别兼容读取

**不做的事**：
- ❌ 不加"`properties: dict` 开放扩展位"（之前受 CBM 启发考虑过）
  - CBM 用这个是因为 SQLite schema 难演进
  - Python dataclass 加字段成本极低，加开放字段反而让维护认知更复杂（字段散在两处）
  - 有真实需求时再加，不做仪式性设计

**T4：新增 MCP 工具 `confirm_project_scope`**

入参：

- `source_paths: list[str]` — 要扫描的源码目录
- `exclude_paths: list[str]` — 要排除的目录（可选，默认空）
- `confirm: bool` — 是否确认（防误触）

出参：

- `status`: "confirmed" / "cancelled"
- `source_paths`、`excluded_paths`、`user_confirmed`、`confirmed_at` 的最终值

行为：将范围写入 `.tree-sitter-cache/project-index.json` 的 scope 字段，设置 `user_confirmed=true`。

**T5：`get_project_summary` / `build_project_index` 接入范围**

- 调用时先读 `user_confirmed` 字段
- `user_confirmed=true` → 用存好的范围跑
- `user_confirmed=false` 且没传显式参数 → 返回提示信息："请先确认项目范围，可以使用 `confirm_project_scope` 工具或让 Claude 加载 `project-scope` skill"
- 显式传 `source_paths` 仍然可以覆盖

### skill 侧（只写 SKILL.md）

**S1：`project-scope` skill**

位置（先期）：`ding_notes/skills/project-scope/SKILL.md`

位置（成熟后）：

- `.claude/skills/project-scope/SKILL.md` — Claude Code 原生体验
- MCP Prompt 版本（简化版）— 跨 agent 兼容

结构模板（借鉴 GitNexus）：

```
---
name: project-scope
description: Use when the user first analyzes a project with tree-sitter-analyzer,
             or when they explicitly want to redefine project scope.
             Examples: "analyze this project", "what's in this codebase",
             "reindex the project"
---

## When to Use
- 首次用 tree-sitter-analyzer 工具分析项目
- 调 build_project_index 前
- 用户说"项目结构变了"、"重新分析"

## Workflow
1. 读 .tree-sitter-cache/project-index.json
   - 存在且 user_confirmed=true → 跳过，直接用
   - 不存在或 user_confirmed=false → 进入确认流程
2. 猜测合理范围（多信号融合，见下方"猜测优先级"）
3. 向用户呈现猜测 + **明确标记每一项的置信度**
4. 用户确认 → 调 confirm_project_scope 工具
5. 之后所有工具调用自动用这份范围

## 猜测优先级（多信号融合，避免单点失效）

核心原则：**权威来源 → 启发式 → 兜底**，但任何一层都只是"建议"，最终要用户确认。

### 1. 权威来源（高置信度，找到就用）
Python 项目:
  - pyproject.toml [tool.hatch.build.targets.wheel].packages
  - pyproject.toml [tool.setuptools.packages]
  - setup.py 的 packages 参数（保底）

JS/TS 项目:
  - package.json workspaces 字段（npm/yarn/pnpm monorepo）
  - lerna.json packages
  - pnpm-workspace.yaml

Rust: Cargo.toml 的 [workspace].members
Go: go.work / go.mod 的 replace 路径

### 2. 次权威（中置信度）
- .gitignore 排除列表 → 自动加入 excluded_paths
- .tsa-ignore 自定义规则（如果存在）

### 3. 启发式（低置信度，作为"候选排除"，默认不自动加入）
- 子目录含独立的 README.md + 构建文件（pyproject.toml/package.json/Cargo.toml）
  → **候选 excluded**（vendored 或 reference project 嫌疑）
  → 但不自动排除，而是向用户问："xxx/ 看起来是独立项目，要排除吗？"
- 不只看 workspaces 字段：很多 monorepo（如 GitNexus）**顶层 package.json 没有 workspaces**
  但直接按子目录组织，需要靠启发式识别

### 4. 命名约定兜底（最低置信度，只在上面都没命中时用）
- src/ / lib/ 目录（如果存在）
- 和项目名同名的目录（如 tree_sitter_analyzer/ 对应项目 tree-sitter-analyzer）

### 5. 永远排除（无论上面怎么识别）
  - node_modules / __pycache__ / .git / .venv / venv / dist / build / target
  - .tree-sitter-cache（本工具自己的缓存）
  - 其他约定的构建/缓存目录

## 呈现格式（向用户展示猜测结果）

要标明每一项的置信度来源，让用户知道为什么猜这个:

```
我准备这样分析项目：

**源码目录**（高置信度，来自 pyproject.toml）:
  ✓ tree_sitter_analyzer/

**自动排除**（来自 .gitignore）:
  ✗ reference_projects/
  ✗ ding_notes/
  ✗ .venv/

**候选排除**（看起来是独立项目，需要你确认）:
  ? docs/       (有独立 README，但是项目文档)
  ? examples/   (有独立 pyproject.toml)

**总是排除**（标准黑名单）:
  ✗ node_modules/ __pycache__/ .git/ ...

要调整吗？
- "开始" (按上面这样)
- "把 examples/ 也排除"
- "候选排除都不要" / "候选排除都要"
- "只扫 tree_sitter_analyzer/" (最严格)
```

## 呈现格式
"我准备这样分析项目：
 源码目录：
   ✓ <path>
 自动排除：
   ✗ <path> (原因)
 要调整吗？(确认 / 修改 / 取消)"

## Examples
(此处放 2-3 个完整的确认对话示例)
```

## 五、执行顺序

依赖关系：

```
T1 (参数支持) ──┐
                ├──→ T3 (index 字段扩展) ──→ T4 (新工具) ──→ T5 (上层接入) ──→ S1 (skill)
T2 (gitignore) ─┘
```

按这个顺序一步步来。每步完成后可以独立测试。

## 六、改造前后对比

### 第一次用：

**现在**：
```
用户: "帮我分析这个项目"
→ 直接扫 7089 文件
→ PageRank 被 reference_projects 污染
```

**改造后**：
```
用户: "帮我分析这个项目"
Agent: [加载 project-scope skill]
Agent: "我准备扫 tree_sitter_analyzer/ 作为源码，
        排除 reference_projects/(独立项目)、
        ding_notes/(本地笔记)、tests/fixtures/(测试数据)
        要调整吗？"
用户: "可以"
Agent: [调 confirm_project_scope]
→ 写入 scope 字段，user_confirmed=true
→ 扫 ~200 文件
→ PageRank 准确
```

### 第二次以后：

**改造后**：
```
用户: "帮我分析这个项目"
Agent: [读到 user_confirmed=true，直接用]
→ 无交互，结果直接出
```

### 项目大改后：

**改造后**：
```
用户: "项目重构过了，重新索引"
Agent: [检测到 force_refresh 意图，触发 skill 重新确认]
Agent: "项目结构可能变了，再确认一下范围..."
→ 重新走确认流程
```

## 七、工作量估计

| 任务 | 类型 | 估计 |
|------|------|------|
| T1 加参数 | 代码 | 1-2h |
| T2 接 gitignore | 代码 | 1-2h |
| T3 index 字段扩展 | 代码 | 30m |
| T4 新工具 | 代码 | 2-3h |
| T5 工具接入 | 代码 | 1h |
| S1 skill | 文档 | 2-3h |
| 合计 | | ~10h，分 2-3 天 |

## 八、开放问题（需要后续讨论）

1. **`confirm: bool` 防误触参数保留或去掉？**
   - 保留：明确"我真的要确认"的意图信号；也对齐 CBM 在危险操作上的显式校验风格
   - 去掉：`source_paths` 非空本身就是意图；少一个参数更简洁
   - 当前倾向：**保留**，但允许 `source_paths=[]` + `confirm=true` 表示"接受全项目（排除默认黑名单）"

2. **skill 的猜测逻辑写哪里？**
   - 选项 A：写进 SKILL.md 让 Claude 按步骤执行（灵活，但依赖 Claude 理解力）
   - 选项 B：做一个 `suggest_project_scope` 工具把"读配置文件 + 生成候选"下沉到 Python 代码（稳定，但不好改）
   - 选项 C（混合）：Python 工具做"**提供原始信号**"（返回 pyproject.toml 内容 / .gitignore 规则 / 子目录清单），SKILL.md 负责"**整合 + 呈现**"
   - 当前倾向：**C**。把 Python 能稳定做的（读文件）下沉，把 Claude 擅长的（判断 + 交互）留在 skill

3. **跨 agent 支持的优先级**
   - MCP Prompt 版本什么时候做？等 skill 验证有效后？
   - 初步意见：skill 验证 2-4 周后，再做 Prompt 简化版

## 九、与其他工作的关系

- 解决 `analysis/get_project_summary_bugs.md` 里 7 bug 的 3-4 个
- 可作为 skill 路线的**首个验证案例**（证明 skill + 工具协作有效）
- 不碰 fd/rg 冗余工具的取舍（见 `redundant_tools_review.md`）
