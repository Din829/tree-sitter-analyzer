# ding_notes

个人工作区，不推上游。用来沉淀对项目的理解、想法和未来方向。

## 目录

- `analysis/` — 对现状、bug、竞品的观察
- `plans/` — 想做的事情、改造方案
- `skills/` — Skill / 工作流设计讨论（暂空）

## 路由表：遇到 X 看哪份

| 你想做什么 | 打开哪份 |
|-----------|---------|
| 改 get_project_summary 的 bug | [analysis/get_project_summary_bugs.md](analysis/get_project_summary_bugs.md) |
| 动手做项目范围确认机制 | [plans/project_scope_confirmation.md](plans/project_scope_confirmation.md) |
| 向非技术读者解释"范围方案有啥用" | [plans/project_scope_before_after.md](plans/project_scope_before_after.md) |
| 做 trace_impact / modification_guard 优化 | [plans/impact_analysis_roadmap.md](plans/impact_analysis_roadmap.md) |
| 写 skill / 搭 agent 工作流 | [analysis/gitnexus_deep_dive.md](analysis/gitnexus_deep_dive.md) |
| 做持久化索引 / 处理嵌套 gitignore | [analysis/cbm_deep_dive.md](analysis/cbm_deep_dive.md) |
| 设计符号级数据模型（CodeIndex / Symbol ID） | [analysis/codesight_notes.md](analysis/codesight_notes.md) |
| 3-5 分钟看全局（竞品 + 候选优先级） | [analysis/competitive_landscape.md](analysis/competitive_landscape.md) |
| 评估是否砍掉 fd/rg 工具 | [plans/redundant_tools_review.md](plans/redundant_tools_review.md) |
| 查参考项目的 GitHub URL 和 commit hash | [reference_projects_list.md](reference_projects_list.md) |

路由表本身不是事实来源 — 真要动手时以对应文档为准。

## 写法约定（参考，不强求）

- 文件名小写 + 下划线，例如 `get_project_summary_bugs.md`
- 开头一句话说清这文档是干嘛的
- 结论和证据优先，流水账留给 git log
- 判断性内容区分"观察"和"推论"，不要把假设写成事实

文档过期了就直接改或删，不追求历史完整性。
