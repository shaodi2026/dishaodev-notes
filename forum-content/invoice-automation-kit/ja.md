# 請求書1万件を9秒で照合：中国語・英語混在、重複、多通貨を一括処理するPython製オープンソース

確定申告の時期に一番つらいのは、請求書の量よりも「バラバラさ」です。中国語の請求書には「价税合计」、英語には Total と書かれ、日付は `2026年12月8日` と `Dec 8, 2026` が混在し、金額には千単位のカンマや ¥ 記号が入っています。同じ請求書を2回ダウンロードしてしまうこともあります。Excelに手で転記して、途中で台帳と50セント合わないことに気づくと、最初からやり直しになります。

invoice-automation-kit は、請求書テキスト（.txt/.md/.csv、PDFのテキストレイヤーを含みます）のフォルダを1コマンドで照合済みの帳簿に変える、依存関係ゼロのPythonツールです。Excelでそのまま開けるCSV、月次集計、重複レポート、台帳との差異を行番号まで特定する照合レポートが出力されます。金額計算はすべて Decimal でセント単位まで正確に処理します。以下に出てくる出力は、すべて私の環境で `examples/demo.py` を実際に実行した結果です。

## 3ステップで始める

ステップ1：クローンします。

```bash
git clone https://github.com/xx6708603-sys/invoice-automation-kit.git && cd invoice-automation-kit
```

ステップ2：基本処理（抽出・検証・集計）を実行します。

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09
```

ステップ3：v2の全機能（多通貨換算・重複レポート・台帳照合・Excel方言）を有効化します。

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09 --rates examples/rates.json --ledger examples/ledger.csv --dedup-report --excel-csv
```

`python3 examples/demo.py` を実行するだけでも構いません。demoは8個のサンプルファイル（中国語・英語の通常請求書、完全な重複、近似重複、異常データ、項目不足、CSVエクスポート、中国語の漢数字金額）を生成し、v2のパイプライン全体を実行します。実際の出力は次のとおりです。

```text
Sample invoices written: 8 files
Reference date for date checks: 2026-12-09

Processed 8 file(s), found 9 invoice(s).
Grand total (duplicates excluded): 35386.00
Grand tax (duplicates excluded): 1396.00
Anomalies: 3 invoice(s) with issues, 1 duplicate(s).

Monthly summary (month | vendor | count | total | tax | anomalies):
  2026-11 | Beta Studio | 2 | 756.00 | 56.00 | 0
  2026-11 | 上海明州贸易有限公司 | 1 | 12000.00 | 0.00 | 0
  2026-11 | 杭州云帆科技有限公司 | 2 | 21200.00 | 1200.00 | 1
  2026-12 | Acme Cloud Services Inc. | 1 | 1080.00 | 80.00 | 0
  2027-01 | Gamma Consulting | 1 | 50.00 | 60.00 | 1
  unknown | Delta Design Co. | 1 | 300.00 | 0.00 | 1

Flagged invoices:
  044001900111 [03_cn_duplicate.txt]: DUPLICATE
  INV-FUTURE-7 [04_anomaly.txt]: TAX_EXCEEDS_TOTAL, AMOUNT_MISMATCH, FUTURE_DATE
  (no number) [05_missing_fields.txt]: MISSING_INVOICE_NUMBER, MISSING_DATE, MISSING_TAX_ID
```

INV-FUTURE-7 は1件で3つのルールに引っかかっています。税額が合計を超え、小計+税額が合計と合わず、発行日が未来です。手作業のチェックで見落としやすいタイプです。

## 主な機能

### 中国語・英語の項目抽出と正規化

請求書番号、発行日、販売者、税務ID、通貨、小計、税額、合計について、中国語と英語のラベル表記の両方を認識します（发票号码/Invoice No.、价税合计/Total、税号/Tax ID など）。マッチングは行頭アンカー＋最長ラベル優先なので、`Tax` が `Tax ID` の中で誤ってマッチすることはありません。日付は7種類以上の形式に対応し、中国語の漢数字金額「壹万贰仟元整」も 12000 として解析できます。demoの `044001900222` の 12000.00 はこの漢数字から抽出されています。

### 多通貨の基準通貨への換算

レート表JSONを渡すと、すべての金額が基準通貨に換算されます。クロスレートは基準通貨経由で導出されます。

```json
{"base": "CNY", "rates": {"USD": "7.20", "EUR": "7.80", "JPY": "0.048", "GBP": "9.10"}}
```

実際の出力です。

```text
--- v2: base-currency normalization (rates.json, base CNY) ---
  044001900111: 10600.00 CNY -> 10600.00 CNY (rate 1)
  INV-2026-0042: 1080.00 USD -> 7776.00 CNY (rate 7.20)
  INV-FUTURE-7: 50.00 USD -> 360.00 CNY (rate 7.20)
  (no number): 300.00 USD -> 2160.00 CNY (rate 7.20)
  INV-B1: 540.00 USD -> 3888.00 CNY (rate 7.20)
  INV-B2: 216.00 USD -> 1555.20 CNY (rate 7.20)
  044001900222: 12000.00 CNY -> 12000.00 CNY (rate 1)
  044001900118: 10600.00 CNY -> 10600.00 CNY (rate 1)
Grand total in CNY (duplicates excluded): 48939.20
```

レートが未登録の通貨があると、その通貨名を明示した `MissingRateError` が発生します。黙って 1.0 として扱うことはありません。帳簿では「静かに間違える」より「うるさく止まる」ほうが安全です。

### SHA-256フィンガープリントによる重複検出

v2では請求書番号＋金額＋日付＋販売者の税務IDをSHA-256でハッシュ化します。バッチをまたいで保存・比較できます。完全な重複は自動でグループ化されます。近似重複（同じ販売者・同じ金額・日付がウィンドウ内・フィンガープリントが異なるもの。新しい番号で再発行された請求書など）は自動除外せず、人の確認用にレポートします。

```text
--- v2: duplicate report (SHA-256 fingerprint) ---
Duplicate scan: 9 invoice(s), 1 exact duplicate(s) in 1 group(s), 2 near-duplicate pair(s) (window 3 day(s)).
  EXACT 97bdf0ee2ba1... canonical 044001900111 [01_cn_normal.txt]
        duplicate 044001900111 [03_cn_duplicate.txt]
  NEAR  044001900111 [01_cn_normal.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  NEAR  044001900111 [03_cn_duplicate.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  Weak fingerprints (<3 of 4 fields, review manually): (no number) [05_missing_fields.txt]
```

項目が不足してフィンガープリントが弱い請求書は、無理に判定せず「手動確認」として別に列挙されます。

### 台帳照合：差異を行番号まで特定

台帳をCSVでエクスポートし（最低限、請求書番号と金額の列が必要です。中国語ヘッダーも可）、`--ledger` を渡すと、一致した行、金額差異（正確な差額付き）、台帳にない請求書、台帳にあるのに請求書がない行が、台帳の行番号付きで出力されます。

```text
Ledger: 4 matched, 1 amount mismatch(es) (delta -0.50), 4 missing in ledger, 1 missing in invoices.
  missing_in_ledger: 044001900111 at 03_cn_duplicate.txt (invoice 10600.00, ledger -, delta -)
  missing_in_ledger: INV-FUTURE-7 at 04_anomaly.txt (invoice 50.00, ledger -, delta -)
  missing_in_ledger: (no number) at 05_missing_fields.txt (invoice 300.00, ledger -, delta -)
  amount_mismatch: INV-B2 at ledger line 5 (invoice 216.00, ledger 216.50, delta -0.50)
  missing_in_ledger: 044001900118 at 08_cn_neardup.txt (invoice 10600.00, ledger -, delta -)
  missing_in_invoices: INV-GHOST at ledger line 7 (invoice -, ledger 999.00, delta -)
```

INV-B2 は -0.50 の差異で、台帳の5行目を確認するよう示されます。マッチングは請求書番号による1対1の順序マッチングなので、どちらかで番号が重複していると誤って一致せず、未マッチとして表面化します。

### Excelでそのまま開けるCSV方言

`invoices_excel.csv` はUTF-8 BOM、RFC 4180の引用、CRLF改行、そして数式インジェクション対策（`=`、`+`、`-`、`@` で始まるセルにシングルクォートを付加）を備えています。中国語の取引先名もExcelで文字化けせずに開けます。

```text
--- v2: Excel dialect check ---
invoices_excel.csv: BOM=True, CRLF=True, parseable=True, rows=9
```

同じパイプラインはライブラリとしても使えます。

```python
from datetime import date
from invoice_automation_kit import (
    RateTable, build_reconciliation, find_duplicates, parse_text,
    process_directory, validate_invoice,
)

invoice = parse_text(open("invoice.txt", encoding="utf-8").read())
print(invoice.invoice_number, invoice.total, invoice.currency)
print(validate_invoice(invoice, today=date(2026, 12, 9)))  # [] when clean
print(invoice.fingerprint_hash())  # v2 SHA-256 fingerprint

# v2: full pipeline with rates, ledger reconciliation and Excel CSV
result = process_directory(
    "invoices/", "out/", today=date(2026, 12, 9),
    rates="rates.json",            # or RateTable.from_dict({...})
    ledger_path="ledger.csv",
    dedup_report=True, excel_csv=True,
)
print(result.grand_total, result.anomaly_count, result.duplicate_count)
print(result.dedup_report.exact_duplicate_count, result.reconciliation.matched_count)
```

## ベンチマーク（本機実測）

`python3 benchmarks/bench.py` は10,000件の合成請求書（中国語・英語混在、5通貨、完全重複と近似重複を仕込み済み）を生成し、各段階を計測します。私の環境（Python 3.12.3）で実測した数値です。環境により変動します。

```text
invoice-automation-kit benchmark: 10,000 invoices (seed 20261210)
Python 3.12.3
parse_text x10,000                       7.189 s  (     1,391 invoices/s)
validate_all (incl. v1 dedup)            0.090 s  (   110,987 invoices/s)
normalize_batch -> CNY                   0.202 s  (    49,469 invoices/s)
find_duplicates (exact+near)             0.411 s  (    24,326 invoices/s)
build_reconciliation (+ledger)           0.613 s  (    16,307 invoices/s)
render_excel_csv (with base cols)        0.118 s  (    84,462 invoices/s)
process_directory 2,000 files (v2 on)    1.199 s  (     1,667 invoices/s)

Parsed: 10,000  exact duplicates: 199  near pairs: 101
Ledger matched: 5000  Excel CSV bytes: 1,258,153  file batch invoices: 2,000
In-memory pipeline total: 8.624 s for 10,000 invoices (1,160 invoices/s); wall incl. file stage: 9.980 s
```

ボトルネックはテキスト解析で、それ以外の段階は5桁のスループットです。重複スキャンはO(n)のグループ化＋日付バケット比較で、O(n²)の全ペアスキャンとまったく同じペアを見つけることがランダムテストで検証されています。リポジトリには173件の自動テスト（ブルートフォースのオラクルテストを含みます）があります。

## よくある落とし穴

1. スキャン画像からは抽出できません。本キットはテキストレイヤーのみを処理します。まず `pdftotext -layout invoice.pdf invoice.txt` でテキスト化し、スキャン画像は事前にOCRを通してください。読み取れない項目は数値を捏造せず `MISSING_*` として表示されます。
2. レート表に通貨が不足していると `MissingRateError` で停止します。レートを追加して再実行してください。組み込みレートは説明用のスナップショットです。実務ではご自身の会計レートを使ってください。
3. 近似重複を自動で削除しないでください。同じ販売者・同じ金額・1日違いは、再発行かもしれませんし、2件の実取引かもしれません。レポートを確認してから判断してください。
4. 日付の曖昧さには固定の規約があります。ドット区切りは `DD.MM.YYYY`、年が末尾のスラッシュ区切りは `MM/DD/YYYY`、年が先頭のものは常に年月日です。入力側の規約が異なる場合は事前に統一してください。
5. 照合が合わないときは、まず行番号から確認してください。`ledger_diffs.csv` には各差異の正確な差額と台帳の行番号が入っています。請求書番号のない請求書はマッチングできず、別途列挙されます。

## 入手方法

ソースはこちらです。https://github.com/xx6708603-sys/invoice-automation-kit （MIT、Python 3.11+、依存関係ゼロ）。請求書や台帳の山を整理・照合したい場合、あるいはこのパイプラインをご自身の項目やルールに合わせたい場合は、Fiverrのプロフィール dishaodev をご覧ください。データクリーニングと自動化の仕事を中心に受けています。
