# GitNexus 深度剖析：AI agent 原生生态怎么做

承接 `deep_dive_two_references.md` —— 那份只看了 `repo-manager.ts`（370 行）。本文聚焦 **`gitnexus-claude-plugin/`**，这是 8 个参考项目里**唯一把 Claude Code 当一等公民**的设计。

关注问题：**本项目如果走 skill 方向，具体该长什么样？**

---

## 一、整体架构

GitNexus 把工具能力分成三层：

```
┌─────────────────────────────────────────────┐
│ gitnexus-claude-plugin/                     │   ← 给 Claude Code 装的"插件包"
│                                              │      (通过 marketplace 或本地路径装载)
│   .claude-plugin/plugin.json    ← 元数据     │
│   .mcp.json                      ← MCP 启动   │
│                                              │
│   hooks/                                     │
│     hooks.json                   ← 事件订阅   │
│     gitnexus-hook.js  (266 行)   ← 拦截器    │
│                                              │
│   skills/                                    │
│     gitnexus-guide/     (64 行)   ← 导航     │
│     gitnexus-exploring/ (78 行)   ← 任务     │
│     gitnexus-debugging/ (89 行)              │
│     gitnexus-impact-analysis/ (97 行)         │
│     gitnexus-refactoring/ (121 行)            │
│     gitnexus-pr-review/ (163 行)              │
│     gitnexus-cli/       (82 行)   ← 操作参考 │
│                                              │
└─────────────────────────────────────────────┘
            ↓                    ↓
     启动 npx gitnexus mcp   拦截 Grep/Glob/Bash
            ↓                    ↓
┌─────────────────────────────────────────────┐
│ MCP Server (TypeScript, src/mcp/)            │   ← 实际的能力提供方
│   16 个 tool + 多个 resource + Cypher DSL    │
│   (含 5 个 group_* 跨仓工具)                 │
└─────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────┐
│ LadybugDB (KuzuDB WASM)                      │   ← 持久化图数据库
│ ~/.gitnexus/registry.json (全局)             │
│ <repo>/.gitnexus/ (局部)                     │
└─────────────────────────────────────────────┘
```

**关键洞察**：**插件包本身不做计算**，只做"使用引导"。真正的能力在 MCP server 和图数据库里。插件包的价值是**让 Claude 知道何时、怎么、用什么顺序调这些能力**。

---

## 二、Hooks：PreToolUse / PostToolUse 的实战用法

`hooks.json` 只有 30 行，但能力密度极高：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Grep|Glob|Bash",
        "hooks": [{ "command": "node <plugin>/hooks/gitnexus-hook.js",
                    "timeout": 10,
                    "statusMessage": "Enriching with GitNexus graph context..." }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "command": "node <plugin>/hooks/gitnexus-hook.js",
                    "timeout": 10,
                    "statusMessage": "Checking GitNexus index freshness..." }]
      }
    ]
  }
}
```

### 2.1 PreToolUse：拦截搜索，注入图谱上下文

Claude 想用 `Grep "validateUser"` 之前，hook 先跑：

1. **提取关键词**（`extractPattern`, 第 49-102 行）——手写解析器剥离 `-A/-B/-C` 等 flag，从 bash `rg -i "foo"` 这种命令里**准确拿到 pattern**
2. **运行 `gitnexus augment -- <pattern>`**——让图谱基于关键词查"周边信息"
3. **返回 `additionalContext`**——结果注入到 Claude 的本次工具调用上下文

**效果**：Claude 以为自己在 Grep，实际上先被"喂"了一份图谱视角的摘要。原生 Grep 依然执行，但 Claude 的推理中多了一层先验知识。

### 2.2 PostToolUse：变更检测 + 状态告知

Claude 跑完 `git commit` 之后，hook 要干的**不是自动 reindex**（作者明确注释"会阻塞 120 秒 + LadybugDB 可能损坏"），而是：

1. **检查命令是否成功**（`exit_code !== 0` 直接 return）
2. **读 `.gitnexus/meta.json` 里的 lastCommit**
3. **和当前 `git rev-parse HEAD` 对比**
4. **不同则通知 agent**："GitNexus index is stale (last indexed: abc1234). Run `npx gitnexus analyze`..."

**效果**：agent 看到提示会自己决定何时去 reindex（可能这次对话结束前都不用）。

### 2.3 安全细节

第 108-110 行注释：
> "Never use shell: true with user-controlled arguments. On Windows, invoke gitnexus.cmd directly."

Windows 下优先 `gitnexus.cmd`，找不到再降级到 `npx.cmd`。spawnSync 全程 `stdio: ['pipe', 'pipe', 'pipe']` 避免 shell 注入。

### 2.4 优雅降级

- gitnexus CLI 找不到 → 静默跳过
- 图谱查询失败 → 什么也不做
- JSON 解析失败 → 退化成"无上下文"
- 错误**只在 `GITNEXUS_DEBUG=1` 时才输出**

**哲学**：hook 不能让原生工具变慢或报错。它**只做"锦上添花"，不做"必要前置"**。

---

## 三、Skill 的设计模式

**7 个 skill 总共 694 行**（guide / exploring / debugging / impact-analysis / refactoring / pr-review / cli），每个 60-160 行。**结构高度模板化**，但不机械。注意 `pr-review` 是唯一**没有自己 `mcp.json`** 的 skill——其他 6 个 skill 目录下都冗余声明了一份。

### 3.1 YAML frontmatter = 触发条件

```yaml
---
name: gitnexus-impact-analysis
description: "Use when the user wants to know what will break if they change something,
              or needs safety analysis before editing code.
              Examples: \"Is it safe to change X?\", \"What depends on this?\""
---
```

**关键**：`description` 不是"这个 skill 干什么"，而是**"什么时候该加载这个 skill"**。Claude Code 基于这段判断是否激活 skill。

### 3.2 SKILL.md 的固定章节

所有 skill 都遵循类似结构：

| 章节 | 作用 |
|------|------|
| `# Title + intro` | 1-2 句说明 |
| `## When to Use` | 触发语境示例（列点） |
| `## Workflow` | 编号步骤 + 工具调用顺序 |
| `## Checklist` | 可核对清单 |
| `## Understanding Output` | **教 Claude 解读原始数据** ← 关键 |
| `## Risk/Severity Assessment` | **把数字翻译成档位** ← 关键 |
| `## Tools` | 调用语法 + 预期输出结构 |
| `## Example` | 端到端真实走通一次 |
| `## Output Format`（部分） | 规定最终回复格式 |

### 3.3 最核心的两块：Output 解读 + 风险翻译

以 `gitnexus-impact-analysis/SKILL.md` 为例：

```markdown
## Understanding Output

| Depth | Risk Level       | Meaning                  |
| ----- | ---------------- | ------------------------ |
| d=1   | **WILL BREAK**   | Direct callers/importers |
| d=2   | LIKELY AFFECTED  | Indirect dependencies    |
| d=3   | MAY NEED TESTING | Transitive effects       |

## Risk Assessment

| Affected                       | Risk     |
| <5 symbols, few processes      | LOW      |
| 5-15 symbols, 2-5 processes    | MEDIUM   |
| >15 symbols or many processes  | HIGH     |
| Critical path (auth, payments) | CRITICAL |
```

**这两张表不是给用户看的，是给 Claude 看的**。它告诉 Claude：
- 拿到 `impact` 返回后，怎么把深度值翻译成"WILL BREAK / LIKELY / MAY NEED"
- 怎么根据数量和路径类型合成 LOW/MEDIUM/HIGH/CRITICAL 等级
- 怎么识别"关键路径"（auth、payments）自动升级

**这才是 skill 最有价值的部分 —— 把离散的工具数据合成判断**。

### 3.4 Workflow：不是命令序列，是思考脚本

```
1. gitnexus_impact({target: "X", direction: "upstream"})  → What depends on this
2. READ gitnexus://repo/{name}/processes                   → Check affected flows
3. gitnexus_detect_changes()                               → Map current changes
4. Assess risk and report to user
```

每一步都标注了**"这一步得到什么信息"**（`→` 后的注释），不只是"调什么函数"。这让 Claude 在中间任何一步发现信号不对时能调整。

### 3.5 `gitnexus-guide`：元 skill（领航员）

最特殊的一个 skill。它本身不做任务，只教 Claude 选 skill：

```markdown
## Skills

| Task                                         | Skill to read       |
| Understand architecture / "How does X work?" | `gitnexus-exploring`         |
| Blast radius / "What breaks if I change X?"  | `gitnexus-impact-analysis`   |
| Trace bugs / "Why is X failing?"             | `gitnexus-debugging`         |
| Rename / extract / split / refactor          | `gitnexus-refactoring`       |
| Tools, resources, schema reference           | `gitnexus-guide` (this file) |
| Index, status, clean, wiki CLI commands      | `gitnexus-cli`               |
```

**分层设计**：
- **guide skill** = 决策树的根节点，Claude 不确定时先读这个
- **任务 skill** = 真正解决问题的 Workflow（impact-analysis、debugging、refactoring、pr-review）
- **reference skill** = 工具/资源速查（cli、guide）

### 3.6 工具和 CLI 混搭

`gitnexus-pr-review/SKILL.md` 第 20 行：

```
1. gh pr diff <number>                                    → Get the raw diff
2. gitnexus_detect_changes({scope: "compare", base_ref: "main"})
```

**不把自己当"唯一工具"**——承认外部工具（gh CLI）的价值，让 skill 去编排"**自己的工具 + 标准工具**"的混合工作流。

---

## 四、对本项目的具体参考价值

### 4.1 本项目现状的定位问题

之前讨论过 ding 想走 skill 方向。GitNexus 给的参照让这个方向具体了：

| 层次 | GitNexus 的做法 | 本项目现状 |
|------|---------------|-----------|
| MCP tools（原子能力） | 16 个（含 5 个跨仓 group_* 工具），粒度较大（context/impact/detect_changes 都是合成） | 15 个，粒度混合（4 个接近 Claude Code Grep/Glob，~5 个是合成决策） |
| Hooks（拦截层） | PreToolUse 注入图谱 + PostToolUse 状态提示 | 无 |
| Skills（工作流） | 7 个：guide / exploring / debugging / impact-analysis / refactoring / pr-review / cli | 无 |
| Plugin 包装 | 独立的 `gitnexus-claude-plugin` 目录可装载 | 无 |

### 4.2 可以落地的 3 件事

**1. 写 `CLAUDE.md` 指南给使用 agent 看**（不是给贡献者）

GitNexus 的 CLAUDE.md 前半段是"MUST/NEVER"硬规则，明确 agent 在使用 gitnexus 工具时的边界。本项目可以写一份类似的，告诉 agent：
- 修改代码前应该先调 `modification_guard`
- 探索新项目时先调 `get_project_summary`
- 看到 `is_fresh=false` 应该先 `build_project_index`

**成本低**：几百行文档，无代码改动。**收益**：让 agent 主动用到本项目独特能力。

**2. 做第一个 skill：`modification-guard-workflow`**

本项目最独特的 `modification_guard` 其实已经接近 skill 的"决策合成"——但它是**工具**，不是 **skill**。把它升级成 skill：

```
skills/modification-guard-workflow/
  └── SKILL.md
       ├── When to Use     - 用户说"改这个"、"重构 X"、"rename Y"
       ├── Workflow        - get_project_summary → trace_impact → modification_guard
       ├── Output 解读     - SAFE/CAUTION/REVIEW/UNSAFE 的行动含义
       ├── Risk 翻译       - 怎么根据 caller 数 + 架构分数升级风险
       └── Example         - 完整跑一遍"改 AnalysisRequest"的思考过程
```

**这等于把 `modification_guard` 的决策逻辑从工具内部**搬到 Claude 的 prompt 层**，让决策过程透明、可解释、可定制**。

**3. 做一个 hook：PostToolUse 后提示索引状态**

本项目的 `get_project_summary` 返回 `is_fresh` 字段，**工具描述里已经告诉 agent "是 false 就调 build_project_index"**（`server.py:265`）——但这要求 agent 主动去调查询。GitNexus 的模式是**被动通知**：agent 在 git commit 后会自动收到 "index 陈旧" 的提示。可以模仿做一个轻量 hook：

```javascript
// PostToolUse 在 Edit/Write 之后检查 .tree-sitter-cache/ 是否过期
// 提示 agent："index 可能过期，下次调 get_project_summary 前考虑 rebuild"
```

比全自动 reindex 保守（避免阻塞），比完全不管主动（避免 agent 用到陈旧数据）。

### 4.3 skill 设计的关键取舍（从 GitNexus 学到的）

- ✅ **skill 的价值在"解读 + 编排"，不在"工具说明"**
  - 如果你的 skill 90% 是"调 X 然后调 Y"，那还不如直接让 agent 读工具的 description
  - 真正的价值是教 Claude **把原始数据翻译成决策**（档位表、优先级表）

- ✅ **guide skill 先建**
  - 一开始就只有 1-2 个任务 skill 时，guide skill 显得多余
  - 但一旦超过 3 个 skill，没有 guide 就会导致 Claude 不知道激活哪个
  - GitNexus 的 guide 是 64 行，成本极低

- ✅ **skill 编号任务，不编号工具**
  - Workflow 里的 `1.` `2.` `3.` 是"思考步骤"，不是"一定按顺序调 N 个工具"
  - 中间任何一步发现信号不对都可以跳过剩下的步骤

- ⚠️ **skill 不要抢 description 的活**
  - tool description 写"这个工具是干什么的"
  - skill 写"什么时候、为什么、如何组合使用这些工具"
  - 两者分工清晰

---

## 五、对之前 competitive_landscape 判断的修订

### 原判断需要升级

之前说"MCP Prompts 是被忽视的机会"。**不准确**——

GitNexus 没有用 MCP Prompts（协议里的 Prompts 一等公民），它用的是 **Claude Code 的 plugin/skill 机制**。这两者有区别：

| 机制 | 规范 | 加载方 |
|------|------|--------|
| MCP Prompts | MCP 协议原生 | MCP 客户端（跨 Claude Code / Cursor / 其他） |
| Claude Code Skills | Claude Code 专属 | Claude Code 本地 plugin 系统 |

**GitNexus 押注的是 Claude Code 独占生态**，不是 MCP 泛标准。这是一个**商业选择**——赌 Claude Code 成为事实标准，所以深度集成。

对本项目的含义：
- 如果想**跨 agent 客户端**通用，走 MCP Prompts（但 GitNexus 没有这样做，说明作者觉得 ROI 不够）
- 如果想**在 Claude Code 里体验最好**，走 skills/hooks/plugin（GitNexus 路线）
- 两者不互斥，但资源有限的话要选一个先做

**目前本项目大部分使用场景就是 Claude Code，GitNexus 路线更务实。**

### 原判断保留

- "本项目的 `modification_guard` 四级裁决有独特价值" ✅ 依然成立
- "本项目的 7 bug 根因在缺少项目范围抽象" ✅ GitNexus 的 `findRepo` 沿目录上爬 + `.gitnexus/meta.json` 本地存储刚好是标准答案

---

## 六、下一步建议（具体到文件）

如果要走 skill 路线，建议按这个顺序落地：

1. **`ding_notes/skills/plan_skill_structure.md`**（讨论设计，不写代码）
   - 列出本项目应该有几个 skill、分别覆盖什么场景
   - 参考 GitNexus 的 guide/impact/refactor/pr-review 分类，映射到本项目的 analyze/impact/modify/review 分类

2. **`CLAUDE.md` 使用者章节**（文档，几百行）
   - 在现有贡献者规则之外加一个"给 AI agent 的操作手册"章节
   - 模仿 GitNexus 的 "Always Do / Never Do / When to Use" 风格

3. **第一个 skill：`modification-guard-workflow`**（文档，~100-150 行）
   - 用 GitNexus 的 skill 模板
   - 把 `modification_guard` + `trace_impact` + `get_project_summary` 编排成完整工作流

4. **最后才考虑 hook**
   - hook 的价值需要 skill 先跑通才能看出来
   - 先不做 hook，看实际使用中有没有真正的拦截需求

**不建议直接做 plugin package**——先把 skill 写完，确认有效果，再打包。

---

## 附：有意思的工程细节（可能对本项目有启发）

1. **hook 的 timeout 是 10 秒**（hooks.json:10）—— 不是 30 也不是 60，说明作者优先 agent 响应速度
2. **extractPattern 的长度阈值是 3**（hook.js:169）—— 太短的 pattern 图谱查询信噪比低，直接跳过
3. **`GITNEXUS_HOME` 环境变量覆盖**（repo-manager.ts:215）—— CI/容器场景可改写
4. **skill 的 mcp.json 冗余声明**（7 个 skill 里 6 个有 mcp.json，pr-review 例外）—— 猜测是支持 skill 级别的独立 MCP server，虽然实际都指向同一个
5. **`statusMessage` 字段**（hooks.json:11）—— 给用户看的进度提示，不是技术日志。这个细节本项目完全可以抄
