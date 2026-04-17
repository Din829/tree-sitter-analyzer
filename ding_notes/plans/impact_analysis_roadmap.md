# 影响分析工具优化路线

对标 `trace_impact` + `modification_guard` 两个工具。先看现状问题，再看参考项目怎么做，最后给优化方针。

源码证据都核对过，参考项目的做法是**真实看了代码**，不是凭印象。

---

## 一、现状问题（按严重度）

### 🔴 P1：`trace_impact` 只靠字符串匹配

源码：`trace_impact_tool.py:307-308`

```python
fixed_strings=True,
word=True,
```

- 搜 `login` → 注释/字符串字面量/同名变量全算
- 搜 `get` 这种短词 → 假阳性爆炸
- **本项目已有 21 种 tree-sitter 插件（`analyze_code_structure` 在用），但 `trace_impact` 没用**

**后果**：call_count 偏高 → `modification_guard` 把 SAFE 错判为 UNSAFE。

### 🟡 P2：PageRank 缓存 90% 错误（范围污染）

`modification_guard_tool.py:329` 读 `.tree-sitter-cache/critical_nodes.json`，但缓存里 top-7 有 6 个来自 `reference_projects/codesight-mcp`。

**这个问题 `project_scope_confirmation` 落地后自动消失**，不单独处理。

### 🟡 P3：没有深度分档

`trace_impact` 返回**平铺的 caller 列表**，没有 d=1/d=2/d=3 概念。agent 看到 263 条 caller 只能一条条理解，没有"按风险分档"的快速决策路径。

### 🟡 P4：VERDICT / 阈值硬编码

两处硬编码，散在不同文件：

- **裁决映射** `modification_guard_tool.py:24-36`
  ```python
  _VERDICT_MAP = {"none": "SAFE", "low": "CAUTION", "medium": "REVIEW", "high": "UNSAFE"}
  ```
- **档位阈值** `trace_impact_tool.py:31-71`（`_get_impact_level`）
  ```python
  # 0 → none / ≤5 → low / ≤20 → medium / >20 → high
  ```

阈值拍脑袋，大小项目都一样。**现在够用，长期要改**。

### 🟢 P5：`trace_impact` 的默认排除列表不够

`trace_impact_tool.py:287-294` 内置追加 6 项：`node_modules / .git / vendor / __pycache__ / *.min.js / *.min.css`。

用户**可以通过 `exclude_patterns` 参数追加**（L285 `exclude_globs = list(exclude_patterns)`），不是完全封闭。**问题在默认值**：没有 `reference_projects/`、`.venv/`、测试 fixture 等——和 `get_project_summary` 同样的污染敞口。

P0 落地后应该让 `trace_impact` 的默认 exclude 自动读 scope 方案里的 `excluded_paths`。

### 🟢 P6：没有批量影响分析

一次只能查一个符号。想对 PR 里改动的 10 个符号做评估，得调 10 次。

---

## 二、参考项目怎么做

| 项目 | 主方法 | 关键能力 | 数据源 |
|------|-------|---------|-------|
| **GitNexus** | `impact` 单工具 | direction / maxDepth / relationTypes / minConfidence / includeTests | LadybugDB 图数据库（从 KuzuDB 迁移而来） |
| **CBM** | `detect_changes` 单工具 | 基于 git diff → 符号 → BFS 下游 | SQLite 图 |
| **codesight** | `get_impact` 单工具 | BFS + calls/inherits/implements/imports 分开 | 内存 CodeGraph + 持久化 JSON |
| **jcodemunch** | **7 个独立工具** | get_blast_radius / check_rename_safe / get_impact_preview / get_changed_symbols / plan_refactoring / get_symbol_provenance / get_pr_risk_profile | SQLite |
| **narsil** | `trace_taint` / `get_data_flow` / `get_reaching_definitions` | 数据流 + taint 追踪（安全方向） | tantivy（全文）+ usearch（向量）+ bincode 序列化 |
| **本项目** | `trace_impact` + `modification_guard` | ripgrep 字符串 + 4 档裁决 + PageRank 升级 | **只有 ripgrep，无图** |

### 最值得学的两个做法

#### GitNexus 的 `impact` 参数设计（`tools.ts:247-297`）

```typescript
{
  target,              // 符号名
  direction,           // upstream / downstream
  maxDepth,            // 默认 3
  relationTypes,       // 默认 CALLS/IMPORTS/EXTENDS/IMPLEMENTS
  minConfidence,       // 0-1，默认 0.7
  includeTests,        // 默认 false
  repo                 // 多仓场景
}
```

**输出**包含：
- `risk`: LOW / MEDIUM / HIGH / CRITICAL
- `byDepth`: 按 d=1/d=2/d=3 分组
- `affected_processes`: 涉及的执行流
- `affected_modules`: 涉及的模块
- 每条边带 **confidence 分数**

**优势**：
1. **direction 双向**（upstream = 谁依赖我 / downstream = 我依赖谁）—— 本项目只做 upstream
2. **relationTypes 可配置**—— 用户可以只看"继承影响"或"调用影响"
3. **minConfidence 过滤**—— 不确定的关系可以被过滤掉
4. **按深度分组**—— agent 不用自己推理

#### codesight 的 BFS 实现（`get_impact.py:60-128`）

```python
def _collect_affected(sid, depth):
    # 1. Callers (反向调用边)
    for caller_id in graph.get_callers(sid): ...

    # 2. Inheritance children
    for child_id in graph.get_type_hierarchy(sid)["children"]: ...

    # 3. Implementations
    for impl_id in hierarchy["implemented_by"]: ...

    # 4. File importers (仅 depth=1)
    if depth == 1:
        for importer_file in graph.get_importers(target_file): ...
```

**优势**：
1. **关系类型分开跑**，每条影响边**带 `relationship` 字段**（"calls" / "inherits" / "implements" / "imports"）
2. **文件级 import 只在 d=1 算**（避免传递 import 无限扩散）
3. **max_depth 硬上限 10** + **_MAX_IMPACTED = 500** 防爆炸

### 不推荐直接学的做法

- **narsil 的 taint 分析** —— 安全垂直方向，本项目不做
- **jcodemunch 拆 7 个工具** —— 太散，agent 不知道用哪个（这也是 jcodemunch 的公认短板）
- **CBM 自建 C 代码 BFS** —— Python 实现成本高

---

## 三、优化方针（按优先级）

### 【P0】等 `project_scope_confirmation` 落地（自动收益）

- `critical_nodes.json` 变干净 → `modification_guard` 架构升级准确
- `trace_impact` 扩展 exclude_globs（加上 scope 里的 excluded_paths）→ 假阳性减少

**工作量**：0（scope 方案做完就有）

---

### 【P1】`trace_impact` 加 `precise` 模式

**思路**：
- 保留 ripgrep 作为默认快速路径
- 新增 `precise: bool = False` 参数
- `precise=true` 时：ripgrep 粗筛 → tree-sitter 语法树过滤（保留真正的符号引用，过滤注释/字符串/同名变量）

**参考**：
- codesight 的做法是"直接用图"（没有字符串粗筛阶段）
- GitNexus 也是直接查图
- **本项目没有图，所以走"ripgrep + tree-sitter 验证"的混合路线**

**为什么不默认精确**：
- tree-sitter 解析比 ripgrep 慢 10-50x（取决于文件大小）
- 默认快速，需要精确时用户明确要

**工作量**：中（2-3 天）

---

### 【P2】引入深度分档

**思路**：
- 基础版：基于**已有的 `call_count` + ripgrep 结果**分 d=1，不做深度遍历（低成本）
- 进阶版：**真正的 BFS**，需要持久化符号图（依赖未来的 CodeGraph 重构）

**参考**：
- GitNexus 和 codesight 都做 d=1/d=2/d=3，但**它们有图数据库/内存图**作为基础
- 本项目现在没有，做真正的 BFS 要先做图

**可以先做的低成本版本**：
```
返回结构加一层:
  byDepth: {
    d1: [...]   # 当前的 ripgrep 结果就是 d=1
    d2: null    # 未来有图数据时填
    d3: null
  }
```

先占位，未来升级不破坏 API。

**工作量**：小（1 天，只是 API 设计）/ 中大（真实现要图支持）

---

### 【P3】`modification_guard` 加 `direction` 参数

**现状**：只做 upstream（谁依赖我）

**改造后**：加 `direction: "upstream" | "downstream" | "both"`

**为什么**：
- 重构场景常需要 downstream（这个类依赖谁 → 我要不要一起改）
- GitNexus 标配

**工作量**：小（0.5 天），**但需要 trace_impact 也支持 direction**

---

### 【P4】新增 `trace_diff_impact` 工具（对标 CBM）

**新工具**：输入 git diff 或文件列表，批量评估。

**参考**：CBM 的 `detect_changes`（基于 git diff → 符号）

**接口**：
```
trace_diff_impact(
  base_branch: str = "main",
  include_uncommitted: bool = True,
  files: list[str] | None = None    # 显式指定文件，跳过 git
) -> {
  changed_files: [...],
  affected_symbols: [...],
  by_severity: { UNSAFE: [], REVIEW: [], ... }
}
```

**工作量**：中（2 天），填补 P6 空白。

---

### 【P5】阈值配置化

**现在**：`_VERDICT_MAP` / 阈值（5 / 20）全硬编码

**改造方向**：
- 允许用户配置（比如 `.tree-sitter-cache/guard_config.json`）
- 小项目用默认，大项目用 10/50，超大项目用 50/200

**但**：**这是过度设计信号**。等用户真的反馈"阈值不合适"再做。

**工作量**：小（0.5 天），**不急**

---

## 四、优化后的理想形态

```
trace_impact 工具增强:
  + precise: bool       (tree-sitter 验证)
  + direction: str      (upstream/downstream/both)
  + byDepth: dict       (分档 API 占位)

modification_guard:
  + 接入干净的 PageRank (scope 方案自动)
  + direction 透传
  + 保留 4 档裁决，不退化

新工具 trace_diff_impact:
  基于 git diff 批量评估
```

---

## 五、为什么不直接抄 GitNexus 的完整方案？

GitNexus 的 `impact` 很漂亮，但依赖：
1. **KuzuDB 图数据库** —— 我们不引入
2. **预索引的调用图** —— 需要先做持久化 CodeGraph（本身是大工程）
3. **confidence scoring** —— 需要每条边有来源追踪

**直接抄 = 要先做 1-2 个月的图基础设施**。

**务实做法**：
- 短期（1-2 周）：在现有 ripgrep 基础上加 precise 模式 + direction
- 中期（1-2 月）：等 `project_scope_confirmation` 稳定，规划持久化 CodeGraph
- 长期（3-6 月）：CodeGraph 做好后，重写 trace_impact 用真正的图

---

## 六、和其他计划的关系

| 依赖 | 对象 |
|------|------|
| `project_scope_confirmation` → 自动解 P2/P5 | **前置** |
| P1/P3/P4 独立可做 | **不依赖** |
| 真正的深度分档 → 依赖未来 CodeGraph | **后置** |

---

## 七、参考文档

证据链都在 analysis/ 里：

- `gitnexus_deep_dive.md` 第五节 —— GitNexus impact 工具
- `cbm_deep_dive.md` 第五节 —— detect_changes vs modification_guard 对比
- `codesight_notes.md` —— 数据模型可借鉴点
- `get_project_summary_bugs.md` —— P2 的 bug 根因

动手前记得回头看。
