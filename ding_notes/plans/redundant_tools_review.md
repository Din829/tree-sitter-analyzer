# 冗余工具取舍评估

本文档**只记录问题和待收集的数据**，不做决策。目的是等数据齐了再判断 4 个 fd/rg 工具该砍、该改还是该留。

## 一、问题背景

本项目 15 个 MCP tool 里，有 4 个在功能上**与 Claude Code 内置的 Grep / Glob / Bash 重叠**：

| 工具 | 文件 | 规模 | 能力重合面 |
|------|------|------|-----------|
| `list_files` | list_files_tool.py | 484 行 | Claude Code 的 Glob |
| `search_content` | search_content_tool.py | 947 行 | Claude Code 的 Grep |
| `find_and_grep` | find_and_grep_tool.py | 744 行 | Glob + Grep 组合 |
| `batch_search` | batch_search_tool.py | 195 行 | 多个 Grep 并行 |
| 合计 | | 2,370 行 | |

之前一度认为"冗余 = 直接砍"，但核对后发现它们**不是纯 wrapper**，有这些边际能力：

- 缓存层（避免重复 rg/fd 执行）
- 自动 .gitignore 检测（`gitignore_detector.py`）
- TOON 格式化（token 效率）
- 搜索结果文件输出管理
- 输出格式校验

砍掉会丢失这些能力，保留会继续和 Claude Code 内置工具竞争。

## 二、三种可能处理方式

| 方式 | 做法 | 风险 |
|------|------|------|
| **1. 全部保留** | 啥都不改 | 和 Claude Code 职责重叠，agent 不知道用哪个 |
| **2. 全部删除** | 直接砍 4 个 + `fd_rg_utils.py` | 丢掉缓存 / .gitignore / TOON 等边际价值 |
| **3. 分层暴露** | 做 tool preset 分层：默认只暴露核心工具，这 4 个放 `standard` / `full` 档 | 保留能力，但 agent 默认看不到 |

直觉上方式 3 最稳，但要有数据支撑。

## 三、待收集的数据

**暂停做决定，先收集以下数据再判断**：

### D1：实际调用频率

问题：这 4 个工具在真实使用中**被调用多少次**？相比 `modification_guard` / `get_project_summary` 这些核心工具呢？

方法：MCP server 加一个简单的计数日志，收集 1-2 周使用数据。

### D2：缓存命中率

问题：这 4 个工具的**缓存机制到底有没有带来实际收益**？命中率 < 10% 就意味着缓存基本没用。

方法：在 `search_cache.py` 加命中/未命中计数，看实际 hit rate。

### D3：.gitignore 检测贡献

问题：`gitignore_detector` 真的在防止 false positive 吗？agent 不加 `--no-ignore` 的情况下，原生 `rg` 能不能做到同样效果？

方法：抽样几个常见场景对比：直接 `rg` vs `search_content`。

### D4：TOON 格式省了多少 token

问题：TOON 比 Claude Code 原生 Grep 输出省多少 token？

方法：同一查询跑两种，对比 token 数。

### D5：重合度真实数据

问题：用户用 `search_content` 的查询，Claude Code 原生 `Grep` 能否等价替代？多少比例不能？

方法：抽样调用记录，人工判断可替代性。

## 四、可能的决策矩阵（等数据后填）

```
假设数据收集完:
  D1 调用频率: ___
  D2 缓存命中: ___
  D3 gitignore 贡献: ___
  D4 TOON 节省: ___
  D5 重合比例: ___

决策逻辑:
  if 调用频率低 and 重合比例高:
      → 砍（方式 2）
  elif 缓存命中低 and TOON 节省 < 20%:
      → 砍（边际价值不够）
  elif 核心能力不可替代 (如 batch 并行或 .gitignore 严格过滤):
      → 保留核心场景（方式 3）
  else:
      → 保留全部（方式 1）
```

## 五、现阶段不做什么

- **不动代码**
- **不宣布方向**
- **不和 `project_scope_confirmation.md` 绑定** — 那是独立任务，优先做

## 六、何时回头看？

触发条件（任一即可）：

- `project_scope_confirmation.md` 完成且稳定运行 1-2 周
- 有用户反馈"工具太多，不知道用哪个"
- 数据收集器（D1-D5）跑够 2 周

不急。
