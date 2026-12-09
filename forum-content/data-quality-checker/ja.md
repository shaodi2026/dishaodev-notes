# 汚いデータ5万行を0.38秒で検証：CSVに0〜100点を付け、壊れた行を特定するPython製オープンソース

データパイプラインには必ずこの瞬間が来ます。上流からCSVが届き、その中には空のメールアドレス、150という年齢、重複した主キー、` HangZhou ` と空白と大文字で書かれた都市名、そして start が end より大きい行が埋まっています。そんなファイルがデータウェアハウスに入ってしまうと、レポートの数字が合わなくなり、問題の行を探すのに午後いっぱいかかります。

data-quality-checker は、まさにその入口の関門のために作った依存関係ゼロのPythonライブラリです。コードまたはYAMLでルールを宣言すると、0〜100の品質スコアが返り、すべての問題が行・項目・ルール・実際の値まで特定されます。変更された行だけを再検証したり、2回の実行結果の品質推移をMarkdownレポートで比較したりもできます。以下の出力はすべて、私の環境で `PYTHONPATH=src python3 examples/demo.py` を実行した実結果です。

## 3ステップで最初のスコアを出す

```bash
git clone https://github.com/xx6708603-sys/data-quality-checker.git
cd data-quality-checker
PYTHONPATH=src python3 examples/demo.py
```

demoには意図的に汚した顧客データが5行入っています。実際の出力です。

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

5行で7件の問題があり、すべて行番号付きです。スコアは完全性・一意性・一貫性・妥当性の4次元で、各次元は `100 * (1 - 問題数 / チェック数)`、重み（デフォルト 0.30 / 0.25 / 0.20 / 0.25）で合成され、A ≥ 95、B ≥ 85、C ≥ 70、D ≥ 50、F は50未満というグレードになります。

## 主な機能

### コードでもYAMLでも、結果は同一

コードでの書き方は、demoではこうなっています。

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

同じルールセットをYAML形式のファイル（`examples/rules.yaml`）で書くこともできます。パーサーは標準ライブラリで手書きされており、PyYAMLは不要です。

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

demoで両形式が一致することが示されています。

```text
=== Declarative rules from examples/rules.yaml ===
Rules loaded from DSL: 7
Code-built score: 79.64 | DSL score: 79.64
Identical issue lists: True
```

対応サブセット外の書き方（フローマッピング、ブロックスカラー、タブインデント、キー重複）は、黙って誤読せず、行番号付きの `DSLError` を発生させます。

### 実行可能な修正提案

各ルールには修復戦略が対応付けられ、決定的なヘルパー（`dedupe`、`fill_missing`、`normalize_field`、`clamp_range`）で適用できます。

```text
=== Fix suggestions ===
[map_to_allowed] enum:status on status (1 issues): Map near-miss status values to the allowed set via a lookup table; send unmapped values back to the source system.
[normalize_format] format:city on city (1 issues): Rewrite city to its canonical form (trim, case-fold, ISO dates) before loading downstream.
[fill_missing] not_null:email on email (1 issues): Fill missing email with the column mode (categorical) or median (numeric), or a documented default; flag imputed rows.
[clamp_or_quarantine] range:age on age (1 issues): Quarantine out-of-range age rows for source review; clamp only when the business rule allows it, never silently.
[dedupe_keep_first] unique:id on id (1 issues): Drop later duplicates of id, keep the first occurrence; log dropped row numbers for audit.
```

適用して再チェックすると、次のようになります。

```text
=== Apply fixes and re-check ===
Rows after dedupe: 4
Score before fixes: 79.64 (grade C)
Score after fixes: 93.33 (grade B)
Remaining issues: 3
```

79.64（C）が93.33（B）になり、3件の問題が正直に残ります。ヘルパーが業務上の意味を推測することはありません。クランプや補完は、利用者が選ぶ戦略です。

### 増分再検証

フィードは毎日届くので、全部を再チェックするのは無駄です。`snapshot()` は行ごとにSHA-256フィンガープリントを記録します。`check_incremental()` は新規・変更行だけを再評価し（一意性という唯一のグローバルルールは全体を再スキャンします）、問題を新規・修正済み・未変更に分類します。マージ結果は全件チェックと同一であることが、変異データセットに対するランダムオラクルテストで証明されています。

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

スナップショット以降にルールセットが変わっていた場合、増分チェックは推測せず、全件スナップショットの取り直しを求めて拒否します。

### トレンドレポートと一括チェック

`compare_reports(before, after)` はMarkdownのトレンドレポートを生成します。クライアントが実際に読む「修正前後」の証拠として使えます。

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

また、`check_directory()` でベンダーのCSVフォルダ全体をスコア順にランク付けできます。

```text
=== Batch CSV check ===
Batch: 2 files, 5 rows, 7 issues
Average quality score: 79.80 (grade C)
  customers_a.csv: score 71.88 (grade C), 5 issues / 3 rows
  customers_b.csv: score 91.67 (grade B), 2 issues / 2 rows
```

## ベンチマーク（本機実測）

`PYTHONPATH=src python3 benchmarks/bench.py` は、シード固定で生成した汚いデータ50,000行を使います。私の環境（Python 3.12.3）で実測した数値です。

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

全件チェックは毎秒約13万行です。増分チェックの下限はフィンガープリント走査と一意性の再スキャンなので、ルールが重いほど優位性が増し、軽いルールでは1倍に近づきます。この点は隠さず明記しています。テストは163件で、4種類のランダムオラクル（エンジン対ブルートフォース、DSL対手書きルール、増分対全件、トレンド差分対素朴な再計算）を含みます。

## よくある落とし穴

1. CSVの値は文字列です。YAMLの列挙値にはクォートを付けてください。スカラーは型を保持するので、データが文字列で届く場合は `allowed: ["1", "2"]` と書きます。そうしないと `"1"` と `1` が一致しません。
2. 増分の行同一性は位置ベースです。途中に1行挿入すると、それ以降の行はすべて変更扱いになります。保守的で常に正しい設計ですが、追記中心のフィードで最も効果を発揮します。
3. 数値形式は事前に正規化してください。範囲チェックと数値のクロスフィールドチェックは `float()` で解析します。千単位の区切り文字は事前に除去してください。解析できない値はクラッシュではなく問題として報告されます。
4. 非常に大きなファイルは分割してください。処理はメモリ内で行われます。数GB級の入力は呼び出し側でチャンクに分けてください。CSV以外でも、`list[dict]` 形式に変換すればチェックできます。
5. 修正を盲目的に適用しないでください。クランプや補完はデータの意味を変えます。業務ルールで許される場合にのみ適用し、補完した行には監査用のフラグを付けてください。

## 入手方法

ソースはこちらです。https://github.com/xx6708603-sys/data-quality-checker （MIT、Python 3.11+の標準ライブラリのみ。pandasもYAMLライブラリも不要です）。「グレードB以上でなければ投入しない」というゲートは、私がクライアントのデータクリーニングで使っているワークフローです。汚いCSVを分析可能な状態にしたい場合や、パイプラインに品質ゲートを入れたい場合は、Fiverrのプロフィール dishaodev をご覧ください。
