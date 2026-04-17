# 竞品全景 & 可借鉴清单

8 个参考项目对比本项目的观察。

**⚠️ 本文档定位**：3-5 分钟快速速览，宏观地图，**不是行动指南**。8 个项目一次性打包处理，每项建议的颗粒度只到"方向"。真要落地改动：

- 深度细节 → `gitnexus_deep_dive.md` / `cbm_deep_dive.md` / `codesight_notes.md`
- 具体方案 → `../plans/project_scope_confirmation.md` / `../plans/impact_analysis_roadmap.md` / `../plans/redundant_tools_review.md`

**关于证据等级**：
- 本项目源码断言（`xx.py` 里是什么）—— 已亲自核对
- 竞品功能断言 —— 基于子代理调研 + 部分抽样亲验，可能有细节偏差
- "独有 / 没人做" 这类绝对化判断 —— 仅基于 8 个抽样项目，不代表整个生态
- **宏观建议（"抄 X 的 Y"）** —— 颗粒度粗，具体落地前应先做一次 deep dive

---

## 一、各项目赌什么（速览）

| 项目 | 主要差异化 | 要付出的代价 |
|------|-----------|-------------|
| **tree-sitter-analyzer**（本项目） | `modification_guard` 四级裁决 + TOON 预渲染 + 21 语言 tree-sitter 插件 + 安全边界 | 有项目级索引但无符号级索引；PageRank 的 edge extractor 只覆盖 3 种语言；和 Claude Code 部分功能重叠 |
| **CBM**（codebase-memory-mcp） | C 单二进制 + SQLite 图 + Cypher 子集 DSL | C 代码维护门槛高；纯读模型，无写前校验 |
| **GitNexus** | 预计算 community+process + 多仓 + 混合检索 | Node+KuzuDB+embedding 栈重；非商用许可 |
| **jcodemunch-mcp** | SQLite WAL + 会话预算 + 分支增量 | 60+ tools 过于臃肿；商业许可 |
| **codesight-mcp** | byte-offset 精取 + 安全工具一等公民 + ToolAnnotations | 超大仓受限于 gzip-JSON 上限；无合成决策 |
| **narsil-mcp** | Rust + 90 tools + taint/SBOM/SPARQL | 90 tool schema ~12k tokens；部分功能属 feature creep |
| **octocode** | Rust + LanceDB 向量 + 14 种关系类型 GraphRAG | 依赖云端 embedding API；语言覆盖较少 |
| **sonarqube-mcp** | SonarQube Cloud wrapper，企业级规则 | 必须有账号；Java+Docker 启动重 |
| **wrale/mcp-server-tree-sitter** | 最小可行基线，暴露 AST + query 原语 | 无安全、无宏观概览、近一年活跃度一般 |

---

## 二、按派系的可借鉴清单

### 🗺️ 图谱派（CBM + GitNexus）—— 抄架构和边界

**可以学**：

- **多仓注册表**（GitNexus）—— `~/.gitnexus/registry.json` 全局索引 + 每个 repo 自己的 `.gitnexus/` 目录。对照本项目的 7 个 bug：**直接解决 #1（参考项目污染）/ #4（文件数统计错）/ #7（file_hashes 全量缓存）**，部分缓解 #3（目录分类反直觉——对 monorepo 子项目有帮助，但关键字误伤治不了）。其余 bug（#2 README 启发式、#5 语言覆盖、#6 过滤不一致）与此无关。改造成本较低。
- **多 pass 管线**（CBM）—— `pass_definitions → pass_calls → pass_pkgmap → ...` 每个 pass 一个文件。**注意**：本项目 `edge_extractors/` 已经是"加语言 = 加文件"的架构（见 `__init__.py` 注释），不需要重构。真正的问题是 **extractor 只覆盖 3 种语言而不是 21 种**——这是扩充工作量，不是架构问题。CBM 的多 pass 解决的是"同语言不同阶段"的分层，和"按语言拆"不在同一维度。若未来需要在同一语言内做多阶段处理（如"先抓定义、再抓调用、再抓路由"），多 pass 才值得参考。
- **`context` 合成工具**（GitNexus）—— 一次调用返回 symbol + caller + callee + 参与流程。对照本项目，若 agent 要了解某符号全貌要串调多个工具，合成能省 token。

**不建议抄**：

- CBM 的 C 代码栈（维护门槛和 Python 生态不匹配）
- GitNexus 的 KuzuDB + transformers.js（违背"pip install 即用"的低门槛优势）
- Leiden 社区检测（相对 PageRank 是锦上添花，不是刚需）

---

### 💾 索引派（jcodemunch + codesight）—— 抄数据模型和工艺

**可以学**：

- **持久化符号级 `CodeIndex` + gzip-JSON**（codesight）—— `Symbol` 统一 dataclass + byte_offset 精取。对照本项目：目前有**项目级** ProjectIndex（`.tree-sitter-cache/project-index.json`，存 file_count / top_level_structure / critical_nodes 等元数据），但**没有符号级索引**（函数/类的 byte_offset、qualified_name 等没落盘）。进程重启后 AST 内存缓存丢失，符号信息要重新 parse。不一定要上 SQLite，gzip-JSON 即可。
- **`CodeGraph` 统一构图**（codesight）—— calls/imports/inherits/implements 四类边分离的邻接表。对照本项目，现在 3 个 edge extractor 各自抓不同类型的边（Java 抓 extends/implements、Python 抓符号引用、TS 抓相对路径 import），没有统一的边类型枚举和权重模型；重构后每类边独立，且易于扩到其他语言。
- **MCP ToolAnnotations**（codesight）—— 每个 tool 加 `readOnlyHint` / `destructiveHint` 标注。核对发现 MCP SDK 的 `Tool` 类确实支持 `annotations` 字段，但本项目 15 个 tool 的 `get_tool_definition()` 都没填。`modification_guard` 的 UNSAFE 裁决可以映射到 `destructiveHint`，让客户端自动决策权限。改造成本低。
- **Symbol ID 稳定格式**（jcodemunch）—— `file::qualified_name#kind`，文件改了行号不失效。对照本项目 `CodeElement` 基类只有 `start_line/end_line`，没有 qualified name 或稳定 ID；文件改动后符号定位会漂移。

**不建议抄**：

- jcodemunch 的 SQLite WAL（2000+ 行迁移链，中型项目 gzip-JSON 已够）
- 两家都没做合成决策（这是本项目的优势，别退化）
- jcodemunch 的 60+ tools（反面教材）

---

### 🦀 Rust 派（narsil + octocode）—— 抄工艺，不抄语言

**可以学**：

- **Preset 分层**（narsil）—— tools 分 `minimal/balanced/full`。对照本项目，15 个 tool 全裸暴露，有些场景只用 3-4 个；分档降低 agent context 压力。
- **模式驱动规则**（narsil）—— taint 规则走 YAML 而非硬编码 if/else。对照本项目，`modification_guard._VERDICT_MAP` 是硬编码，但**只有 4 条**（SAFE/CAUTION/REVIEW/UNSAFE），现阶段改成 YAML 纯仪式感，实际收益低。**真正该走数据驱动的时机**是未来扩维度（如加入"CI 覆盖度"、"测试覆盖度"、"文件近期变更频率"等）导致规则组合爆炸时——那时一起做，现在不急。
- **14 种关系类型 + 权重**（octocode）—— 不只 calls/imports，还有 extends/implements/configures/declares_route 等。对照本项目，3 个 edge extractor 各抓各的语义（Java 是继承关系，Python/TS 是符号引用），但都统一塞进同一个 edge list 做 PageRank，没有类型区分、没有权重；如果引入类型枚举 + 权重，架构重要度会更准。

**不建议抄**：

- Rust 重写（8 万行 Python 迁移 = 从零做新项目；narsil 自己都因 90 tools 膨胀要上网关自救）
- octocode 的 LanceDB 云端向量检索（依赖 Voyage API，违背本地优先）
- SPARQL / WASM / CCG 等垂直功能（绝大多数用户用不上）

---

### 🏢 企业/基线派（sonarqube + wrale）—— 抄 MCP 协议工艺

**可以学**：

- **MCP Prompts**（wrale）—— 协议里 Prompts 是和 tools 并列的一等公民。**8 个项目里只有 wrale 做了**，其他全都忽略。对照本项目，可以把 `modification_guard + trace_impact + get_project_summary` 编排成 "重构评估"、"架构审查"、"修改前检查" 等 Prompt 模板。**和之前讨论的 skills 方向几乎同构。**
- **`get_node_at_position(row, col)`**（wrale）—— 光标坐标 → AST 节点。对照本项目没有这个原语。**紧迫度低**：本项目当前主要场景是给 Claude Code 当 MCP server，而 Claude Code 已内置 LSP 支持（2.0.74+），坐标查询能力已有。如果未来做编辑器插件或自建 IDE 交互才需要。
- **Query template 作为一等公民**（wrale）—— 除了可消费的模板，还有 `list_query_templates` / `get_query_template` / `build_query` / `adapt_query` / `get_node_types` 五个 tool 围绕模板。对照本项目：`queries/*.py` 里已经有 `PYTHON_QUERIES` 等 dict 作为预定义模板，`query_code` 也支持传 key（`functions`/`classes`/`imports`/...），**但没有独立的 tool 让 agent 列出可用模板或交互式构建 query**，agent 得自己读代码或猜 key 名。
- **输出 schema 类型化**（sonarqube）—— 每个 tool 配 Response dataclass，schema 从 dataclass 自动生成。对照本项目 tool 返回结构散在代码里无统一类型。

**不建议抄**：

- SaaS wrapper 模型（没品牌没云，走不上 SonarSource 的路）
- Java + Docker 栈（违背低门槛）
- 企业质量规则引擎（SonarSource 20 年积累的东西，复刻不现实）

---

## 三、一些值得琢磨的观察

### 观察 1：tree-sitter-analyzer 可能处在一个"中间位置"

对比下来，各派都有明确的极端打法：
- 图谱派极致图化
- 索引派极致 token 效率
- 垂直派极致专业域
- 基线派极致简洁

而本项目的 `modification_guard` 是**另一种玩法**——不追求数据极致，而是把影响面、架构地位、修改类型合成为**一个离散的决策等级**。对照下来：
- jcodemunch 有 `check_rename_safe` / `get_pr_risk_profile`，但返回的是数值分数，没有 SAFE/UNSAFE 这种离散档位
- CBM 的 `detect_changes` 会给"受影响符号 + 风险分级"，但风险用字符串描述，没有固定档位枚举
- 其他项目基本只给原始影响面数据，让 LLM 自己判断

所以"四级裁决 + 架构分数会自动升级 verdict"这个具体形态目前看是独特的。至于值不值得坚守——取决于用户场景。值得观察。

### 观察 2：抄来的东西之间似乎有协同

如果按优先级逐步做下去，会发现：

```
多仓边界（GitNexus）—— 每个项目独立索引空间
  ↓
持久化 CodeIndex（codesight）—— 索引可安全复用
  ↓
统一 CodeGraph + 多边类型（codesight + octocode）—— PageRank 扩到 21 种语言
  ↓
ToolAnnotations + Preset（codesight + narsil）—— 客户端自动决策权限
  ↓
MCP Prompts（wrale）—— 工具编排成工作流
```

**最后一层 Prompts 和 skills 方向完全重叠**。如果这个路径走通，"skills 为主、工具为辅"这个定位会自然落地——工具是零件，Prompts/skills 是装配线。

### 观察 3：一个被忽视的市场空位

所有 8 个项目**没有一个**把 MCP Prompts 当一等公民用。这背后可能的原因：
- 大多数作者精力放在工具能力上
- Prompts 的价值在工作流编排，不是单次调用
- 客户端对 Prompts 的支持还在早期

如果这个判断对，**本项目切 Prompts/skills 方向可能正好赶上一波空档**。

---

## 四、粗略的候选优先级（不是承诺，只是排序）

> **⚠️ 这是候选池，不是路线图**。下表 9 项是"理论上值得做"的全集，**目前只有"多仓边界"启动了正式方案**（见 `../plans/project_scope_confirmation.md`）。其他项暂无对应 plan，真要做需要先写方案。

| 梯度 | 候选动作 | 主要价值 | 状态 |
|------|---------|---------|------|
| **高收益 + 低成本** | ToolAnnotations（标注 15 个 tool） | 小改造，立竿见影 | 未启动 |
| 高收益 + 低成本 | 多仓边界（project registry） | 解决 7 bug 根因 | **进行中** → `../plans/project_scope_confirmation.md` |
| 高收益 + 低成本 | 重新评估 4 个 fd/rg 工具 | 和 Claude Code Glob/Grep 重叠，值得取舍 | 观察中 → `../plans/redundant_tools_review.md` |
| **高收益 + 中成本** | 持久化 CodeIndex | 冷启动复用 | 未启动 |
| 高收益 + 中成本 | 统一 CodeGraph + 多边类型 | PageRank 扩 21 语言 | 未启动 |
| 高收益 + 中成本 | MCP Prompts 体系 | skills 方向的落地形态 | 未启动 |
| 高收益 + 中成本 | 影响分析工具优化 | trace_impact 加 precise 模式等 | 路线已定 → `../plans/impact_analysis_roadmap.md` |
| **中收益 + 低成本** | `get_node_at_position` 原语 | 补齐基础能力 | 未启动 |
| 中收益 + 中成本 | Preset 分层（minimal/standard/full） | 减 agent context 压力 | 未启动 |
| 中收益 + 中成本 | Response dataclass 体系 | schema 工艺升级 | 未启动 |

**暂缓或不做**：Rust 重写、SaaS wrapper、企业认证系统、向量语义检索（除非有具体场景驱动）、安全垂直（taint/SBOM/SPARQL）。

---

## 五、如果要一句话定位

> **tree-sitter-analyzer 或许可以定位成 "带修改护栏的本地代码结构大脑"**
> —— 比 wrale 多一层合成决策和安全边界，比 codesight 多一层裁决语义，比 CBM 易维护，比 narsil 克制。

这是一种**可能的**定位，未必是唯一选项。如果未来发现"决策派"需求不足，也可以调整。
