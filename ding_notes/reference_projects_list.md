# 调研参考项目清单

本次调研深入对比了 8 个参考项目。**本仓库不存储源码**（体积 1.5 GB + 部分许可证限制），源码位于本机 `reference_projects/`，已在 `.gitignore` 中排除。

如需深入某个项目，按下表 URL 自行 clone。commit hash 记录的是调研时的精确版本，用于复现。

## 清单（8 个项目）

| 项目 | GitHub | 许可证 | 本次引用的核心位置 |
|------|--------|--------|------------------|
| **GitNexus** | https://github.com/abhigyanpatwari/GitNexus | PolyForm Noncommercial 1.0.0 | `gitnexus-claude-plugin/` hooks + skills + plugin 结构<br>`gitnexus/src/storage/repo-manager.ts`（多仓 registry）<br>`gitnexus/src/config/ignore-service.ts`（双层 ignore）<br>`gitnexus/src/mcp/tools.ts`（16 tool 定义） |
| **CBM**（codebase-memory-mcp） | https://github.com/DeusData/codebase-memory-mcp | MIT | `src/store/store.c:214-257`（5 表 SQLite schema）<br>`src/store/store.h:29-62`（Node/Edge 开放 schema）<br>`src/discover/gitignore.c`（自实现 gitignore 匹配器 381 行）<br>`src/discover/discover.c:360-371`（嵌套 gitignore）<br>`src/pipeline/` 20 个 pass |
| **codesight-mcp** | https://github.com/cmillstead/codesight-mcp | MIT | `src/codesight_mcp/parser/symbols.py`（Symbol dataclass）<br>`src/codesight_mcp/storage/index_store.py`（CodeIndex 持久化）<br>`src/codesight_mcp/tools/get_impact.py`（BFS 影响分析） |
| **jcodemunch-mcp** | https://github.com/jgravelle/jcodemunch-mcp | Dual-Use License（非商用 / 商用需付费） | `src/jcodemunch_mcp/storage/sqlite_store.py`（2141 行 SQLite schema 迁移链）<br>`src/jcodemunch_mcp/server.py`（63 个 tool 清单） |
| **narsil-mcp** | https://github.com/postrv/narsil-mcp | MIT OR Apache-2.0 | `src/tool_metadata.rs`（88 tool 声明，对标 preset 机制） |
| **octocode** | https://github.com/Muvon/octocode | Apache-2.0 | `src/indexer/graphrag/types.rs:37-71`（14 种 RelationType + 权重） |
| **sonarqube-mcp-server** | https://github.com/SonarSource/sonarqube-mcp-server | SONAR Source-Available License v1.0 | `src/main/java/org/sonarsource/sonarqube/mcp/tools/`（SchemaToolBuilder 工艺）<br>`...authentication/AuthenticationFilter.java`（Bearer token） |
| **wrale/mcp-server-tree-sitter** | https://github.com/wrale/mcp-server-tree-sitter | MIT | `src/mcp_server_tree_sitter/tools/registration.py`（22 tool + 5 MCP Prompt） |

## 调研时的精确版本（commit hash）

```
GitNexus                   02739085
codebase-memory-mcp        bebc6d8d
codesight-mcp              e57173d2
jcodemunch-mcp             3613ca53
narsil-mcp                 c100d66b
octocode                   78c8101f
sonarqube-mcp-server       5a2bfc5a
mcp-server-tree-sitter     6c8992ea
```

如需复现某文档里的行号，先切换到对应 commit：

```bash
cd /path/to/GitNexus
git checkout 02739085
```

## 按"派系"看

| 派系 | 项目 | 学到什么 |
|------|------|---------|
| 图谱派 | GitNexus, CBM | 多仓 registry、SQLite schema、多 pass 管线、嵌套 gitignore |
| 索引派 | jcodemunch, codesight | Symbol ID 稳定格式、CodeIndex 持久化、ToolAnnotations |
| Rust 派 | narsil, octocode | Preset 分层、关系类型 + 权重（不建议重写 Rust） |
| 企业/基线派 | sonarqube, wrale | MCP Prompts、schema 类型化、Bearer token |

详见 `analysis/competitive_landscape.md`。

## 一个诚实说明

本仓库**只存储我们的笔记和方案**，不存储参考项目源码。这是刻意设计：

1. **体积**：参考项目总 1.5 GB（含大量编译产物），不适合进 git
2. **许可证**：部分项目（GitNexus PolyForm、jcodemunch Dual-Use、SonarQube）是非商用或有使用限制，不宜在公开 fork 里分发
3. **可复现性**：commit hash 记录在案，需要时按 URL + hash 准确复现

阅读笔记时如果要验证某个具体行号，按上面的方法 clone 对应项目即可。
