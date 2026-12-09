# How do you reconcile 10,000 mixed Chinese/English invoices in 9 seconds? A zero-dependency Python kit

Tax season has one special pain: invoices in two languages. Chinese ones say 价税合计， English ones say Total. Dates show up as `2026年12月8日` and `Dec 8, 2026`. Amounts carry thousand separators and ¥ symbols. The same invoice got downloaded twice. You paste everything into a spreadsheet, and halfway through the ledger is off by fifty cents — back to square one.

invoice-automation-kit turns that folder of invoice texts (.txt/.md/.csv, including PDF text layers) into reconciled books with one command: an Excel-ready CSV, a monthly summary, a duplicate report, and a ledger reconciliation that pins every difference to a row number. Money math is `Decimal`-exact to the cent, and the whole thing is pure Python 3.11+ standard library. Every output below is verbatim from running `examples/demo.py` on my machine.

## 3 steps to your first run

Step 1 — clone:

```bash
git clone https://github.com/xx6708603-sys/invoice-automation-kit.git && cd invoice-automation-kit
```

Step 2 — basic pass (extract, validate, summarize):

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09
```

Step 3 — full v2 pipeline (currency normalization, dedup report, ledger reconciliation, Excel dialect):

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09 --rates examples/rates.json --ledger examples/ledger.csv --dedup-report --excel-csv
```

Or just run the demo: `python3 examples/demo.py`. It generates 8 sample files (normal CN/EN invoices, an exact duplicate, a near duplicate, an anomaly, missing fields, a CSV export, a Chinese-uppercase total) and runs the full v2 pipeline. Real output:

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

One invoice, INV-FUTURE-7, trips three rules at once: tax greater than total, subtotal+tax not matching the total, and a future issue date. That is exactly the kind of row manual checking misses.

## Core features

### Bilingual extraction and normalization

Invoice number, issue date, vendor, tax ID, currency, subtotal, tax, total — Chinese and English label variants are both recognized （发票号码/Invoice No., 价税合计/Total, 税号/Tax ID). Matching is anchored at line start with longest-label-first, so `Tax` never matches inside `Tax ID`. Dates cover 7+ formats, and Chinese uppercase amounts parse too: 壹万贰仟元整 becomes 12000 (that is how invoice `044001900222` got its 12000.00 total in the demo).

### Multi-currency normalization

Pass a rates file and every amount converts to your base currency, with cross rates derived through the base:

```json
{"base": "CNY", "rates": {"USD": "7.20", "EUR": "7.80", "JPY": "0.048", "GBP": "9.10"}}
```

Real output:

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

A currency with no rate raises `MissingRateError` naming it. Amounts are never silently treated as 1.0 — in bookkeeping, a loud error beats a quiet wrong number.

### SHA-256 duplicate fingerprints, exact and near

The v2 fingerprint hashes invoice number + amount + date + seller tax ID, so it can be stored and compared across batches. Exact duplicates group automatically. Near duplicates (same seller, same amount, dates within a window, different fingerprint — e.g. a re-issued invoice with a new number) are reported for human review, never auto-excluded:

```text
--- v2: duplicate report (SHA-256 fingerprint) ---
Duplicate scan: 9 invoice(s), 1 exact duplicate(s) in 1 group(s), 2 near-duplicate pair(s) (window 3 day(s)).
  EXACT 97bdf0ee2ba1... canonical 044001900111 [01_cn_normal.txt]
        duplicate 044001900111 [03_cn_duplicate.txt]
  NEAR  044001900111 [01_cn_normal.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  NEAR  044001900111 [03_cn_duplicate.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  Weak fingerprints (<3 of 4 fields, review manually): (no number) [05_missing_fields.txt]
```

Invoices with too few fields get listed as weak fingerprints instead of being forced into a verdict.

### Ledger reconciliation located to the line

Export your ledger as CSV (invoice number + total at minimum; Chinese headers work), pass `--ledger`, and you get matched rows, amount mismatches with the exact delta, invoices missing from the ledger, and ledger rows with no invoice — each with its ledger line number:

```text
Ledger: 4 matched, 1 amount mismatch(es) (delta -0.50), 4 missing in ledger, 1 missing in invoices.
  missing_in_ledger: 044001900111 at 03_cn_duplicate.txt (invoice 10600.00, ledger -, delta -)
  missing_in_ledger: INV-FUTURE-7 at 04_anomaly.txt (invoice 50.00, ledger -, delta -)
  missing_in_ledger: (no number) at 05_missing_fields.txt (invoice 300.00, ledger -, delta -)
  amount_mismatch: INV-B2 at ledger line 5 (invoice 216.00, ledger 216.50, delta -0.50)
  missing_in_ledger: 044001900118 at 08_cn_neardup.txt (invoice 10600.00, ledger -, delta -)
  missing_in_invoices: INV-GHOST at ledger line 7 (invoice -, ledger 999.00, delta -)
```

INV-B2 is off by -0.50 and you are told to open ledger line 5. Matching is one-to-one in order by invoice number, so duplicated numbers on either side surface as unmatched rows instead of false matches.

### An Excel dialect that opens clean

`invoices_excel.csv` ships UTF-8 BOM, RFC 4180 quoting, CRLF endings, and a formula-injection guard (cells starting with `=`, `+`, `-`, `@` get a leading quote). Chinese vendor names open in Excel with no mojibake:

```text
--- v2: Excel dialect check ---
invoices_excel.csv: BOM=True, CRLF=True, parseable=True, rows=9
```

The same pipeline is available as a library:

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

## Benchmarks (measured locally)

`python3 benchmarks/bench.py` generates 10,000 synthetic invoices (mixed Chinese/English, 5 currencies, planted exact and near duplicates) and times every stage. Fresh numbers from my machine (Python 3.12.3); yours will vary:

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

Parsing is the bottleneck; every other stage runs at five-figure throughput. The duplicate scan is O(n) grouping plus bucketed date comparison, and randomized tests verify it finds exactly the pairs an O(n²) all-pairs scan finds. The repo carries 173 automated tests, including brute-force oracle tests.

## Common pitfalls

1. Scanned invoices extract nothing. This kit reads text layers only: run `pdftotext -layout invoice.pdf invoice.txt` first, and OCR scans before that. Unreadable fields surface as `MISSING_*` flags rather than invented numbers.
2. A currency missing from your rates file stops the run with `MissingRateError`. Add the rate and rerun. Built-in rates are an illustrative snapshot — use your accounting source for real books.
3. Do not auto-delete near duplicates. Same seller, same amount, one day apart can be a re-issue or two real purchases. The report flags them; you decide.
4. Ambiguous dates follow fixed conventions: dotted dates are `DD.MM.YYYY`, slash dates with year last are `MM/DD/YYYY`, year-first is always year-month-day. Normalize your source if it disagrees.
5. When reconciliation disagrees, start from the line number. `ledger_diffs.csv` gives the exact delta and ledger line for every mismatch; invoices without numbers cannot match and are listed separately.

## Get it

Source: https://github.com/xx6708603-sys/invoice-automation-kit — MIT, Python 3.11+, zero dependencies. If you have a pile of invoices and ledgers that need cleaning and reconciling, or want this pipeline adapted to your own fields and rules, my Fiverr profile is dishaodev — data cleaning and automation gigs are my main thing there.
