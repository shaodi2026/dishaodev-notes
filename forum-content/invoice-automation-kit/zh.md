# 1 万张发票 9 秒对账：中英混排、重复票、多币种一次跑完的 Python 开源工具

报税前最怕的不是票多，是票乱。中文票写「价税合计」，英文票写 Total，日期有 `2026年12月8日` 也有 `Dec 8, 2026`，金额里塞着千分位和 ¥ 符号，同一张票还被重复下载了两次。手动抄进 Excel，抄到一半发现台账差了 5 毛钱，又得从头对。

invoice-automation-kit 是个零依赖的 Python 工具：把一文件夹发票文本（.txt/.md/.csv，包括 PDF 文本层）丢进去，一条命令出来 Excel 明细表、月度汇总、重复票报告，和一份能定位到台账行号的对账差异表。金额全程用 Decimal 算到分。下面所有输出都是本机实跑 `examples/demo.py` 的真实结果。

## 3 步上手

第一步，克隆：

```bash
git clone https://github.com/xx6708603-sys/invoice-automation-kit.git && cd invoice-automation-kit
```

第二步，先跑基础版（抽取 + 校验 + 汇总）：

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09
```

第三步，开 v2 全功能（多币种折算 + 去重报告 + 台账对账 + Excel 方言）：

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09 --rates examples/rates.json --ledger examples/ledger.csv --dedup-report --excel-csv
```

或者直接跑完整 demo：`python3 examples/demo.py`。demo 会生成 8 个样本文件（正常中英票、精确重复、近似重复、异常票、缺字段票、CSV 导出、中文大写金额），然后跑完整条 v2 流水线。真实输出开头是这样：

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

异常票 INV-FUTURE-7 一张踩中三个问题：税额比总额大、价税对不上、日期在未来——手动核对很容易漏掉。

## 核心功能

### 1. 中英双语字段抽取 + 规范化

发票号码、日期、销售方、税号、币种、金额、税额、价税合计，中英文标签都认（发票号码/Invoice No.、价税合计/Total、税号/Tax ID）。匹配行首锚定、最长标签优先，`Tax` 不会误匹配 `Tax ID`。日期认 7 种以上格式，中文大写「壹万贰仟元整」能解析成 12000——demo 里 `044001900222` 的 12000.00 就是这么抽出的。

### 2. 多币种折算到本位币

给一个汇率表 JSON，所有金额折算到记账币种，交叉汇率经本位币推导。汇率表长这样（`examples/rates.json`，含义是「1 单位外币 = X 单位本位币」）：

```json
{"base": "CNY", "rates": {"USD": "7.20", "EUR": "7.80", "JPY": "0.048", "GBP": "9.10"}}
```

实跑输出（节选）：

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

某个币种没配汇率时会直接抛 `MissingRateError` 并点名币种，绝不悄悄按 1.0 算——账上最怕的就是这种「看起来跑通了」的错。

### 3. SHA-256 指纹去重：精确重复 + 近似重复

v2 用发票号码+金额+日期+卖方税号算 SHA-256 指纹，跨批次可存档比对。精确重复自动分组；近似重复（同卖方、同金额、日期在窗口内、指纹不同）只报告不自动排除，留给人工判断——比如供应商重开了一张新号码的票。实跑输出：

```text
--- v2: duplicate report (SHA-256 fingerprint) ---
Duplicate scan: 9 invoice(s), 1 exact duplicate(s) in 1 group(s), 2 near-duplicate pair(s) (window 3 day(s)).
  EXACT 97bdf0ee2ba1... canonical 044001900111 [01_cn_normal.txt]
        duplicate 044001900111 [03_cn_duplicate.txt]
  NEAR  044001900111 [01_cn_normal.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  NEAR  044001900111 [03_cn_duplicate.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  Weak fingerprints (<3 of 4 fields, review manually): (no number) [05_missing_fields.txt]
```

字段缺太多、指纹太弱的票会单独列出来人工复核，不硬凑判定。

### 4. 台账对账：差异定位到行号

台账导出成 CSV（至少发票号码+金额两列，中文表头也认），`--ledger` 一传，输出对上的、金额差多少的、台账里没有的、台账有但票没有的，每条带台账行号：

```text
Ledger: 4 matched, 1 amount mismatch(es) (delta -0.50), 4 missing in ledger, 1 missing in invoices.
  missing_in_ledger: 044001900111 at 03_cn_duplicate.txt (invoice 10600.00, ledger -, delta -)
  missing_in_ledger: INV-FUTURE-7 at 04_anomaly.txt (invoice 50.00, ledger -, delta -)
  missing_in_ledger: (no number) at 05_missing_fields.txt (invoice 300.00, ledger -, delta -)
  amount_mismatch: INV-B2 at ledger line 5 (invoice 216.00, ledger 216.50, delta -0.50)
  missing_in_ledger: 044001900118 at 08_cn_neardup.txt (invoice 10600.00, ledger -, delta -)
  missing_in_invoices: INV-GHOST at ledger line 7 (invoice -, ledger 999.00, delta -)
```

INV-B2 差 -0.50，直接告诉你看台账第 5 行；INV-GHOST 是台账有、票没有的「幽灵账」。匹配按号码一对一顺序进行，号码重复会暴露成未匹配行，不假对上。

### 5. Excel 方言 CSV

`invoices_excel.csv` 带 UTF-8 BOM、RFC 4180 引号、CRLF 换行，Windows 上 Excel 双击打开中文不乱码；以 `=`、`+`、`-`、`@` 开头的单元格会加单引号前缀，防公式注入。实跑自检一行：

```text
--- v2: Excel dialect check ---
invoices_excel.csv: BOM=True, CRLF=True, parseable=True, rows=9
```

想在代码里嵌流水线也可以，库 API 和 CLI 同一套：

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

## 基准数字（本机实测）

`python3 benchmarks/bench.py` 生成 10000 张合成发票（中英混排、5 种币种、埋了精确+近似重复），逐段计时。以下是我这台机器刚实跑的数字（Python 3.12.3），你的机器会有出入：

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

瓶颈在文本解析，其余阶段都是万级吞吐。去重是 O(n) 分组 + 日期分桶比对，随机测试验证过与 O(n²) 全对扫描结果一致。全仓 173 个测试，含暴力对照 oracle 测试。

## 常见坑

1. 扫描件直接丢进来抽不到字段。这个工具只处理文本层：图片型 PDF 先用 `pdftotext -layout invoice.pdf invoice.txt` 抽文本，扫描件先过 OCR。抽不到的字段会以 `MISSING_*` 标记暴露，不会给你编数字。
2. 汇率表忘了某个币种。会抛 `MissingRateError` 点名币种，补上汇率重跑即可。内置汇率只是示例快照，正式记账请换你自己的汇率源。
3. 近似重复别急着删。近似重复只报告不排除：同卖方同金额相隔 1 天，可能是重开票也可能是两笔真实业务，看完再决定。
4. 日期格式歧义。点分隔日期按 `DD.MM.YYYY` 解，斜杠且年份在后按 `MM/DD/YYYY` 解，年份在前一律年月日。你的票据源若是别的约定，先统一再喂。
5. 台账对账对不上先看行号。`ledger_diffs.csv` 每条差异都带台账行号和精确差额，先定位再查源头；没发票号码的票无法与台账匹配，会单列为 missing_in_ledger。

## 仓库与后续

代码在 GitHub：https://github.com/xx6708603-sys/invoice-automation-kit ，MIT，Python 3.11+ 零依赖。成批发票/台账要清洗对账、或想把流水线改成自己的字段规则，可以看看我的 Fiverr 主页 dishaodev。

本文由 AI 辅助创作，代码与输出均经本机实跑验证。
