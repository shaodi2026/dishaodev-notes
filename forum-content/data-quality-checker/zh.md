# 5 万行脏数据 0.38 秒验完：给 CSV 打 0-100 分、问题定位到行的 Python 开源工具

数据入库前最怕的场景：上游甩来一份 CSV，邮箱列混着空值和 `not-an-email`，年龄列冒出 150，主键 id 悄悄重复了两行，城市写着 ` HangZhou `（带空格大写），还有一行的 start 比 end 还大。等这些进了数仓，报表对不上，再回头查是哪一行出的问题，能查一下午。

data-quality-checker 是我写的一个零依赖 Python 库：用代码或 YAML 声明规则，跑完给一个 0-100 的质量分，每个问题都定位到行号、字段、规则和实际值；还能只复验改过的行，并生成前后两次运行的趋势对比。下面所有输出都是我本机实跑 `PYTHONPATH=src python3 examples/demo.py` 的真实结果。

## 3 步上手

```bash
git clone https://github.com/xx6708603-sys/data-quality-checker.git
cd data-quality-checker
PYTHONPATH=src python3 examples/demo.py
```

demo 内置 5 行「脏」客户数据：id 重复、邮箱为空、年龄 150、城市格式不规范、start 大于 end。真实输出：

```text
=== Single dataset check ===
Source: customers
Rows: 5
Quality score: 79.64 (grade C)
Dimension scores:
  completeness: 80.00 (1 issues / 5 checks)
  consistency: 80.00 (2 issues / 10 checks)
  uniqueness: 80.00 (1 issues / 5 checks)
  validity: 78.57 (3 issues / 14 checks)
Issues: 7
  row 2 | city | format:city | consistency | actual=' HangZhou ' | city=' HangZhou ' should be 'hangzhou' (trimmed lowercase city)
  row 2 | email | not_null:email | completeness | actual='' | email is missing
  row 3 | age | range:age | validity | actual='150' | age=150.0 is above maximum 120
  row 3 | id | unique:id | uniqueness | actual='2' | duplicate key ('2',), first seen at row 2
  row 3 | start+end | le:start<=end | consistency | actual=('9', '5') | start must be <= end
  row 4 | email | regex:email | validity | actual='not-an-email' | email='not-an-email' does not match [^@\s]+@[^@\s]+\.[^@\s]+
  row 4 | status | enum:status | validity | actual='unknown' | status='unknown' not in ['active', 'closed', 'pending']
```

5 行数据 7 个问题，一眼看清哪行哪列坏了。评分分四个维度：完整性、唯一性、一致性、有效性，每维度 `100 * (1 - 问题数/检查数)`，总分加权（默认完整性 0.30、唯一性 0.25、一致性 0.20、有效性 0.25），等级 A≥95、B≥85、C≥70、D≥50、F<50。

## 核心功能

### 1. 规则两种写法：代码或 YAML，结果一致

代码写法（demo 里就是这么建的）：

```python
def build_checker() -> QualityChecker:
    return QualityChecker([
        NotNullRule("email"),
        UniqueRule("id"),
        RangeRule("age", 0, 120),
        EnumRule("status", ["active", "pending", "closed"]),
        RegexRule("email", r"[^@\s]+@[^@\s]+\.[^@\s]+"),
        FormatRule("city", strip_lower, "trimmed lowercase city"),
        numeric_le("start", "end"),
    ])
```

同样的规则写成 YAML（`examples/rules.yaml`），用手写 stdlib 解析器编译成同一批规则对象，不用装 PyYAML：

```yaml
rules:
  - type: not_null        # completeness
    field: email
  - type: unique          # uniqueness
    field: id
  - type: range           # validity
    field: age
    min: 0
    max: 120
  - type: enum            # validity
    field: status
    allowed: [active, pending, closed]
  - type: regex           # validity
    field: email
    pattern: "[^@\\s]+@[^@\\s]+\\.[^@\\s]+"
  - type: format          # consistency
    field: city
    normalizer: strip_lower
    description: trimmed lowercase city
  - type: cross_field     # consistency
    relation: le
    left: start
    right: end
```

实跑验证两种写法产出完全一致：

```text
=== Declarative rules from examples/rules.yaml ===
Rules loaded from DSL: 7
Code-built score: 79.64 | DSL score: 79.64
Identical issue lists: True
```

DSL 解析器对超出支持子集的写法（流式映射、块标量、制表符缩进、重复键）会抛带行号的 `DSLError`，不静默误读。

### 2. 修复建议可直接执行

报告不止报问题，还给每条规则配修复策略，demo 输出节选：

```text
=== Fix suggestions ===
[map_to_allowed] enum:status on status (1 issues): Map near-miss status values to the allowed set via a lookup table; send unmapped values back to the source system.
[normalize_format] format:city on city (1 issues): Rewrite city to its canonical form (trim, case-fold, ISO dates) before loading downstream.
[fill_missing] not_null:email on email (1 issues): Fill missing email with the column mode (categorical) or median (numeric), or a documented default; flag imputed rows.
[clamp_or_quarantine] range:age on age (1 issues): Quarantine out-of-range age rows for source review; clamp only when the business rule allows it, never silently.
[dedupe_keep_first] unique:id on id (1 issues): Drop later duplicates of id, keep the first occurrence; log dropped row numbers for audit.
```

配套的确定性修复函数有 `dedupe`、`fill_missing`、`normalize_field`、`clamp_range`，修完复验：

```text
=== Apply fixes and re-check ===
Rows after dedupe: 4
Score before fixes: 79.64 (grade C)
Score after fixes: 93.33 (grade B)
Remaining issues: 3
```

79.64 分 C 级修到 93.33 分 B 级，还剩 3 个问题——修复不会偷偷把业务含义改掉，钳制和填充只是策略建议，执行与否你定。

### 3. 增量复验：只查改过的行

每天来一份新数据，全量重查浪费。`snapshot` 给每行算 SHA-256 指纹存档，下次 `check_incremental` 只重查新增/变更行，唯一性这条全局规则会全量重扫，合并结果与全量检查逐字节一致（随机 oracle 测试验证过）。实跑输出：

```text
=== Incremental check ===
Incremental check: customers-v2 (base: customers-v1)
Rows: 4 unchanged, 1 changed, 1 new, 0 removed
Rows rechecked: 2 (uniqueness scanned 6 rows)
Issues: 4 new, 2 fixed, 5 unchanged
Quality score: 84.17 (grade C)
New issues:
  row 6 | age | range:age | actual='999' | age=999.0 is above maximum 120
  row 6 | city | format:city | actual='BJ' | city='BJ' should be 'bj' (trimmed lowercase city)
  row 6 | email | regex:email | actual='bad-email' | email='bad-email' does not match [^@\s]+@[^@\s]+\.[^@\s]+
  row 6 | status | enum:status | actual='new' | status='new' not in ['active', 'closed', 'pending']
Fixed issues:
  row 2 | city | format:city | was actual=' HangZhou ' | city=' HangZhou ' should be 'hangzhou' (trimmed lowercase city)
  row 2 | email | not_null:email | was actual='' | email is missing
```

新问题、已修复、未变化三类分开列，适合做每日数据交付的回归门禁。规则集变了会拒绝增量检查、要求重新全量快照，不猜。

### 4. 趋势对比：清洗前后一图说清

`compare_reports(before, after)` 输出 Markdown 趋势报告，给客户看「清洗后质量提升多少」特别顺手。实跑输出节选：

```text
# Data quality trend: customers -> customers-fixed

Score: 79.64 (grade C) -> 93.33 (grade B) (+13.69)
Rows: 5 -> 4 | Issues: 7 -> 3 (-4)

## Dimension scores

| Dimension | Score before | Score after | Delta | Issues before | Issues after |
|---|---|---|---|---|---|
| completeness | 80.00 | 100.00 | +20.00 | 1 | 0 |
| consistency | 80.00 | 87.50 | +7.50 | 2 | 1 |
| uniqueness | 80.00 | 100.00 | +20.00 | 1 | 0 |
| validity | 78.57 | 83.33 | +4.76 | 3 | 2 |
```

另外还有批量 CSV 检查（`check_csv`/`check_batch`/`check_directory`），供应商丢来一文件夹 CSV 时按分数排名：

```text
=== Batch CSV check ===
Batch: 2 files, 5 rows, 7 issues
Average quality score: 79.80 (grade C)
  customers_a.csv: score 71.88 (grade C), 5 issues / 3 rows
  customers_b.csv: score 91.67 (grade B), 2 issues / 2 rows
```

## 基准数字（本机实测）

`PYTHONPATH=src python3 benchmarks/bench.py` 生成 50000 行带脏值的数据，以下是我这台机器刚实跑的数字（Python 3.12.3）：

```text
Dataset: 50000 dirty rows (generated in 0.52s)
Full check:        0.384s  (130,335 rows/s, 7961 issues, score 97.63)
Snapshot (full + fingerprints): 1.696s
Incremental check: 0.355s  (600 of 50100 rows rechecked, 16 new issues, 35 fixed)
Incremental speedup vs full check of updated data: 1.6x
Incremental result verified identical to full check: yes

Heavy rule set (16 rules):
Full check:        0.510s  (98,318 rows/s)
Incremental check: 0.292s  (600 of 50100 rows rechecked)
Incremental speedup: 1.7x
Incremental result verified identical to full check: yes
```

全量检查约 13 万行/秒。增量检查的下限是指纹扫描 + 唯一性重扫，所以规则越重、增量优势越大；规则很轻时加速比趋近 1 倍，这是如实标注的边界。全仓 163 个测试，含四类随机 oracle 对照（引擎 vs 暴力参考、DSL vs 手写规则、增量 vs 全量、趋势差值 vs 朴素重算）。

## 常见坑

1. CSV 读进来的都是字符串，枚举值要加引号。YAML 标量保留类型，数据是字符串时写 `allowed: ["1", "2"]`，否则 `"1"` 和 `1` 对不上、误报一片。
2. 增量检查按位置认行。在中间插入一行，后面所有行都会被标记为已变更重查——保守但永远正确；追加型数据流收益最大，整表乱序重排则基本全量重查。
3. 数字格式先规范化。范围和跨字段数值检查用 `float()` 解析，带千分位逗号的数字要先清洗；解析不了的值会报成问题，不会让检查崩掉。
4. 超大文件先分块。库是内存内处理，多 GB 文件请调用方分块喂入；CSV 之外的数据转成 `list[dict]` 也能查。
5. 修复建议别无脑全开。`clamp_range` 钳制、`fill_missing` 填充都会改变数据含义，业务规则允许才用，并给被改的行打标记留审计。

## 仓库与后续

代码在 GitHub：https://github.com/xx6708603-sys/data-quality-checker ，MIT 协议，纯标准库 Python 3.11+，不用装 pandas 也不用装 YAML 解析器。入库前跑一遍打分、低于 B 级拦下，是我给客户做数据清洗时最常用的门禁。如果你手头有脏 CSV/Excel 需要清洗成可分析的数据，或者想给数据管道加一层质量门禁，可以看看我的 Fiverr 主页 dishaodev。

本文由 AI 辅助创作，代码与输出均经本机实跑验证。
