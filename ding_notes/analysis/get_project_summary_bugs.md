# get_project_summary 工具的 7 个 Bug

源码核对结论。每个 bug 附代码位置 + 根因。

## 总览

| # | Bug | 严重度 | 根因 |
|---|-----|--------|------|
| 1 | 参考项目污染 critical nodes | 🔴 高 | first-party 判定太宽松 |
| 2 | README "what:" 抓错 | 🟡 中 | 优先 blockquote 启发式太脆弱 |
| 3 | 目录分类反直觉 | 🔴 高 | 关键字匹配 + monorepo 误判 |
| 4 | 文件数统计错 | 🟡 中 | fd 路径不过滤，os.walk 过滤不全 |
| 5 | 只有 3 种语言有 PageRank | 🔴 高 | REGISTRY 硬编码，其他语言静默失败 |
| 6 | entry_points 过滤不一致 | 🟢 低 | 两处 artifact 过滤未对齐 |
| 7 | file_hashes.json 全量缓存 | 🟢 低 | 复用污染的 file 列表 |

## 最本质的缺陷

**工具没有"项目源码范围"这个抽象**。它假设 `project_root/` 下所有文件都是"本项目代码"，但实际上混有：

- 参考项目 / vendor / third_party
- 构建产物 / 生成代码
- 子项目（monorepo）
- 文档站点

**只要加一个 `include_paths` 或 `source_packages` 参数**，7 个 bug 能解决 5 个。

---

## Bug 1：参考项目污染 critical nodes

**症状**：本项目的 critical nodes 7 个里 6 个来自 `reference_projects/`：`IndexStore` / `Symbol` / `PipelineResult` / `LocalBackend` / `SupportedLanguages` 都不是本项目的类。

**代码**：

`project_index.py:353-360` —— PageRank 的文件过滤：

```python
_test_path_markers = {"/test/", "/tests/", "/testFixtures/", "/testing/"}
edges = []
for fp in all_files:
    if any(marker in fp for marker in _test_path_markers):
        continue  # 只过滤测试目录
    edges.extend(self._extract_edges_from_file(Path(fp)))
```

`edge_extractors/python.py:29-36` —— first-party 判定：

```python
def _is_first_party(module: str) -> bool:
    top = module.split(".")[0]
    if top in _STDLIB:
        return False
    if top in _get_third_party():  # pip 装过的包
        return False
    return True
```

**实测**：`codesight_mcp`、`jcodemunch_mcp`（reference_projects 里的）都被判为 first-party，import 关系贡献到 PageRank。

**修法**：加 `exclude_paths` 参数；或基于主包名白名单。

---

## Bug 2：README "what:" 抓错

**症状**：sonarqube-mcp-server 的 what 是 "Note: While the examples below use docker..."（使用警告），不是项目介绍。

**代码**：`project_index.py:594-602`

```python
# First pass: prefer blockquote lines
for line in text.splitlines():
    stripped = line.strip()
    if stripped.startswith(">"):
        inner = stripped.lstrip(">").strip()
        if inner and not _is_noise(inner):   # 只过滤空行/heading/badge/图片/代码围栏
            cleaned = _clean(inner)
            if cleaned:
                return cleaned[:200]          # 第一个非噪声的 > 行就返回
```

`_is_noise` 不会过滤 `> **Note:** ...` 这种警告 blockquote — 所以 sonarqube 翻车。

**实测**：

| 项目 | 第 1 个 `>` | 是否项目介绍 |
|------|------------|-------------|
| 本项目 | "Tree-Sitter-Analyzer is a local-first..." | ✅ |
| GitNexus | "Like DeepWiki, but deeper..." | ✅ |
| sonarqube | "**Note:** While the examples below use docker..." | ❌ |

**修法**：限定只看 README 前 N 行的 blockquote；或优先找 `> *...*`（斜体 tagline 格式）。

---

## Bug 3：目录分类反直觉

**症状**：
- 本项目的 `tree_sitter_analyzer/`（源码本体）被归类为 `tooling`
- GitNexus 的 `gitnexus/`（主代码包，2051 文件）被归类为 `context`（"参考项目"）

**代码**：`project_index.py:697-711`

```python
def _classify_dir(self, path):
    name_lower = path.name.lower()
    if name_lower in self._BUILD_DIR_NAMES:
        return "core"
    # 关键字匹配：含 tool/analyzer/plugin 就是 tooling
    if any(kw in name_lower for kw in ("tool", "analyzer", "plugin")):
        return "tooling"
    # 独立项目：有 README + 有 build 文件就是 context
    has_readme = (path / "README.md").exists()
    has_build = any((path / f).exists() for f in self._BUILD_FILE_NAMES)
    if has_readme and has_build:
        return "context"
    return "core"
```

**问题**：
1. 关键字匹配误伤——项目名叫 `tree-sitter-analyzer`，主代码包叫 `tree_sitter_analyzer` 是正常的
2. monorepo 里每个 workspace 都有 `package.json`，全会被当成 "独立参考项目"

**修法**：主代码包应该由用户显式指定，不该靠名字猜。

---

## Bug 4：文件数统计错

**症状**：工具说本项目 7,089 files。实际源码只有 179 个 py 文件，7,089 是算上了 `reference_projects/`、测试 fixture 等。

**代码**：`project_index.py:401-439`，有两条路径，各有问题。

**fd 路径（401-416 行）**：

```python
result = subprocess.run(
    ["fd", "--type", "f", "--color", "never", "--absolute-path", "."]
    + abs_roots, ...
)
```

fd 默认会读 `.gitignore`、忽略隐藏文件，**但没传 `--exclude` 参数**。所以 `.gitignore` 没写的污染目录（如测试 fixture、vendored 代码）会被算进去。

**os.walk fallback（420-432 行）**：

```python
skip_dirs = {".git", ".tree-sitter-cache", "node_modules", "__pycache__",
             ".venv", "venv", ".mypy_cache", ".ruff_cache",
             "dist", "build", "target"}
```

列表不含 `reference_projects` / `vendor` / `third_party` / `.pytest_cache` / `htmlcov` 等。

**本次翻车原因**：本机没装 fd，实测走的是 os.walk 路径，skip_dirs 不含 `reference_projects` → 扫进来了。

**修法**：两条路径对齐同一份 exclude 列表；让调用方可以传入额外排除项。

---

## Bug 5：只有 3 种语言有 PageRank

**症状**：
- octocode 是 Rust 项目（68% Rust），输出完全没有 critical 节
- 所有 Go / Ruby / PHP / C# / Kotlin / Swift 项目都无 PageRank

**代码**：`edge_extractors/__init__.py:16-25`

```python
REGISTRY: dict[str, EdgeExtractor] = {
    ".java": JavaEdgeExtractor(),
    ".py": PythonEdgeExtractor(),
    ".ts": TypeScriptEdgeExtractor(),
    ".tsx": TypeScriptEdgeExtractor(),
    ".js": TypeScriptEdgeExtractor(),
    ".jsx": TypeScriptEdgeExtractor(),
}
```

`project_index.py:726-732`：

```python
extractor = get_extractor(suffix)
if extractor is None:
    return []  # 静默返回空，没有任何警告
```

**讽刺点**：项目本体号称支持 21 种语言（tree-sitter 插件全有），但 PageRank 的 edge extractor 用**正则**重写，只覆盖 3 种。

**修法**：要么用项目自己的 tree-sitter 插件提边；要么补全其他语言的正则 extractor；至少要有日志提示"语言 X 不支持"。

---

## Bug 6：entry_points 过滤不一致

`project_index.py:452`（_find_entry_points）只过滤隐藏目录：

```python
if not subdir.is_dir() or subdir.name.startswith("."):
    continue
```

`project_index.py:520`（_build_top_level_structure）过滤 artifact 目录：

```python
if top_dir in self._ARTIFACT_DIRS or top_dir.startswith("."):
    continue
```

**后果**：如果 `build/` 下有 `main.py`，会被算作 entry point。

---

## Bug 7：file_hashes.json 全量缓存

`project_index.py:953-968` 复用 `_list_files`，包含所有污染目录：

```python
def _compute_file_hashes(self, roots):
    result = {}
    for fp in self._list_files(roots):  # 7089 个文件
        ...
```

**后果**：hash 文件 1.16 MB；改 `reference_projects/` 里任何文件都触发本项目增量重建。
