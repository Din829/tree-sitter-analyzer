# codesight-mcp 源码笔记

亲自读过 `parser/symbols.py`（80 行）和 `storage/index_store.py` 前 250 行后的笔记。没做 GitNexus 那种完整深剖。

## 值得学的 4 个 Symbol 设计决策

**1. ID 格式防御性设计**（`symbols.py:35-65`）

```python
safe_path = file_path.replace("::", "%3A%3A")
safe_name = qualified_name.replace("#", "%23")
safe_name = safe_name[:400]   # TM-1: 防恶意仓库超长 identifier
return result[:500]           # 总长度封顶
```

不是随手拼字符串。把威胁模型编号写进注释（TM-1）。

**2. ID 和 content_hash 分离**（`symbols.py:27` 注释：`"for drift detection ... but not as a primary ID"`）

- ID 稳定（文件路径 + qualified name + kind）→ 跨重索引仍指向同一符号
- content_hash 只做漂移检测 → 内容变了，ID 不变

**3. 继承和实现分开**（`symbols.py:30-31`）

```python
inherits_from: list[str]   # Parent class/trait
implements: list[str]      # Interface/protocol
```

不合并成 "parents"。和 octocode 14 种关系的思路同构。

**4. complexity 是 dict，不是固定字段**（`symbols.py:32`）

未来加新指标不动 schema。

---

## CodeIndex 的 3 个工程老练之处（`index_store.py:167-248`）

**1. 故意存 `list[dict]` 而不是 `list[Symbol]`**（第 176 行）

Symbol dataclass 可能随版本演进。存活实例 → 旧 index + 新代码可能反序列化失败。牺牲类型安全换 schema 演进能力。

**2. duplicate ID 告警不报错**（第 195-199 行）

遇异常数据记 warning，继续处理，不崩。

**3. 延迟导入打破循环依赖**（第 247 行）

`_score_symbol` 要调 `tools._common`，但 `tools._common` 又 import `IndexStore`。**函数内 import** 破环。

---

## 威胁模型编号追溯（`index_store.py` 前 100 行）

每个防御都有编号：
- `TM-1` 恶意仓库超长 identifier → 内存攻击
- `TM-4` POSIX ACL 残留 → Linux 权限绕过
- `ADV-HIGH-1` gzip decompression bomb
- `ADV-LOW-2` 文件描述符泄漏
- `ADV-LOW-5` 控制字符注入
- `O_NOFOLLOW` 符号链接攻击

**本项目的 SecurityValidator 也严肃，但没有"编号 + 代码 grep 可追溯"的纪律**。

---

## 对本项目 `CodeElement` 的对照（`tree_sitter_analyzer/models.py`）

现有字段：`name / start_line / end_line / raw_text / language / docstring / element_type / node_type`

对比 codesight Symbol 缺失：
- 稳定 ID（文件改了行号就漂移）
- qualified_name（`MyClass.login` vs `OtherClass.login` 分不清）
- byte_offset（只能按行读）
- content_hash（符号漂移检测不了）
- inherits_from / implements（继承关系靠 edge extractor 另外抓）

### 优先级建议（从便宜到贵）

1. **稳定 ID + qualified_name** — 成本低、收益高，先补
2. **content_hash** — 本项目已有文件级 mtime+size hash，类比到符号级不难
3. **byte_offset/byte_length** — 要求 tree-sitter 抓取时记录 byte 位置，中等成本
4. **inherits_from/implements 分离** — 等做 CodeGraph 重构时一起做

**不必全抄**，按项目需要逐步演进。
