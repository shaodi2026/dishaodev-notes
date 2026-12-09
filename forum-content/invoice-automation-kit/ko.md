# 송장 1만 건을 9초 만에 대사하기: 중국어·영어 혼합, 중복, 다중 통화를 한 번에 처리하는 Python 오픈소스

세금 신고 시즌에 제일 힘든 건 송장 수보다 뒤죽박죽인 형식이에요. 중국어 송장에는 "价税合计", 영어 송장에는 Total이라고 적혀 있고, 날짜는 `2026年12月8日`와 `Dec 8, 2026`이 섞여 있어요. 금액에는 천 단위 쉼표와 ¥ 기호가 들어가 있고, 같은 송장을 두 번 다운로드한 적도 있죠. 스프레드시트에 손으로 옮기다가 장부와 50센트 안 맞는 걸 발견하면 처음부터 다시 해야 해요.

invoice-automation-kit은 송장 텍스트(.txt/.md/.csv, PDF 텍스트 레이어 포함) 폴더를 명령어 하나로 대사 완료된 장부로 바꿔 주는 의존성 제로 Python 도구예요. Excel에서 바로 열리는 CSV, 월별 요약, 중복 리포트, 그리고 장부와의 차이를 행 번호까지 짚어 주는 대사 리포트가 나와요. 금액 계산은 전부 Decimal로 센트 단위까지 정확하게 처리해요. 아래 출력은 모두 제 환경에서 `examples/demo.py`를 실제로 실행한 결과예요.

## 3단계로 시작하기

1단계: 클론해요.

```bash
git clone https://github.com/xx6708603-sys/invoice-automation-kit.git && cd invoice-automation-kit
```

2단계: 기본 처리(추출·검증·요약)를 실행해요.

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09
```

3단계: v2 전체 기능(다중 통화 환산·중복 리포트·장부 대사·Excel 방언)을 켜요.

```bash
PYTHONPATH=src python3 -m invoice_automation_kit process sample_invoices --out out --today 2026-12-09 --rates examples/rates.json --ledger examples/ledger.csv --dedup-report --excel-csv
```

`python3 examples/demo.py`만 실행해도 돼요. demo는 샘플 파일 8개(중국어·영어 정상 송장, 완전 중복, 근사 중복, 이상 데이터, 필드 누락, CSV 내보내기, 중국어 한자 숫자 금액)를 만들고 v2 파이프라인 전체를 돌려요. 실제 출력이에요.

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

INV-FUTURE-7은 한 건으로 규칙 세 개에 걸렸어요. 세액이 합계를 넘고, 소계+세액이 합계와 안 맞고, 발행일이 미래예요. 손으로 검사하면 놓치기 쉬운 유형이죠.

## 핵심 기능

### 중국어·영어 필드 추출과 정규화

송장 번호, 발행일, 판매자, 세무 ID, 통화, 소계, 세액, 합계에 대해 중국어와 영어 라벨 표기를 모두 인식해요(发票号码/Invoice No., 价税合计/Total, 税号/Tax ID 등). 매칭은 행 시작 앵커 + 최장 라벨 우선이라 `Tax`가 `Tax ID` 안에서 잘못 매칭되는 일이 없어요. 날짜는 7가지 이상 형식을 지원하고, 중국어 한자 숫자 금액 "壹万贰仟元整"도 12000으로 파싱돼요. demo의 `044001900222`의 12000.00은 이 한자 숫자에서 추출된 거예요.

### 다중 통화 기준 통화 환산

환율표 JSON을 넘기면 모든 금액이 기준 통화로 환산돼요. 교차 환율은 기준 통화를 거쳐 유도돼요.

```json
{"base": "CNY", "rates": {"USD": "7.20", "EUR": "7.80", "JPY": "0.048", "GBP": "9.10"}}
```

실제 출력이에요.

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

환율이 없는 통화가 있으면 통화명을 명시한 `MissingRateError`가 발생해요. 조용히 1.0으로 처리하는 일은 없어요. 장부에서는 "조용히 틀리는 것"보다 "시끄럽게 멈추는 것"이 안전하니까요.

### SHA-256 지문 기반 중복 탐지

v2는 송장 번호 + 금액 + 날짜 + 판매자 세무 ID를 SHA-256으로 해시해요. 배치를 넘어 저장·비교할 수 있어요. 완전 중복은 자동으로 그룹화돼요. 근사 중복(같은 판매자·같은 금액·날짜가 윈도우 안·지문이 다른 경우. 새 번호로 재발행된 송장 등)은 자동 제외하지 않고 사람이 확인할 수 있게 리포트해요.

```text
--- v2: duplicate report (SHA-256 fingerprint) ---
Duplicate scan: 9 invoice(s), 1 exact duplicate(s) in 1 group(s), 2 near-duplicate pair(s) (window 3 day(s)).
  EXACT 97bdf0ee2ba1... canonical 044001900111 [01_cn_normal.txt]
        duplicate 044001900111 [03_cn_duplicate.txt]
  NEAR  044001900111 [01_cn_normal.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  NEAR  044001900111 [03_cn_duplicate.txt] ~ 044001900118 [08_cn_neardup.txt] (same seller, same total, different invoice number, dates 1 day(s) apart; total 10600.00 CNY)
  Weak fingerprints (<3 of 4 fields, review manually): (no number) [05_missing_fields.txt]
```

필드가 부족해 지문이 약한 송장은 억지로 판정하지 않고 "수동 확인"으로 따로 나열돼요.

### 장부 대사: 차이를 행 번호까지 특정

장부를 CSV로 내보내고(최소 송장 번호와 금액 열이 필요해요. 중국어 헤더도 돼요) `--ledger`를 넘기면, 일치한 행, 금액 차이(정확한 차액 포함), 장부에 없는 송장, 장부에 있는데 송장이 없는 행이 장부 행 번호와 함께 나와요.

```text
Ledger: 4 matched, 1 amount mismatch(es) (delta -0.50), 4 missing in ledger, 1 missing in invoices.
  missing_in_ledger: 044001900111 at 03_cn_duplicate.txt (invoice 10600.00, ledger -, delta -)
  missing_in_ledger: INV-FUTURE-7 at 04_anomaly.txt (invoice 50.00, ledger -, delta -)
  missing_in_ledger: (no number) at 05_missing_fields.txt (invoice 300.00, ledger -, delta -)
  amount_mismatch: INV-B2 at ledger line 5 (invoice 216.00, ledger 216.50, delta -0.50)
  missing_in_ledger: 044001900118 at 08_cn_neardup.txt (invoice 10600.00, ledger -, delta -)
  missing_in_invoices: INV-GHOST at ledger line 7 (invoice -, ledger 999.00, delta -)
```

INV-B2는 -0.50 차이로, 장부 5행을 확인하라고 알려 줘요. 매칭은 송장 번호 기준 1대1 순서 매칭이라 어느 한쪽에서 번호가 중복되면 잘못 일치하지 않고 미매칭으로 드러나요.

### Excel에서 바로 열리는 CSV 방언

`invoices_excel.csv`는 UTF-8 BOM, RFC 4180 인용, CRLF 줄바꿈, 수식 인젝션 방지(`=`, `+`, `-`, `@`로 시작하는 셀에 작은따옴표 추가)를 갖췄어요. 중국어 거래처명도 Excel에서 깨지지 않고 열려요.

```text
--- v2: Excel dialect check ---
invoices_excel.csv: BOM=True, CRLF=True, parseable=True, rows=9
```

같은 파이프라인을 라이브러리로도 쓸 수 있어요.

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

## 벤치마크 (본기 실측)

`python3 benchmarks/bench.py`는 합성 송장 10,000건(중국어·영어 혼합, 5개 통화, 완전 중복과 근사 중복 포함)을 생성하고 단계별로 시간을 재요. 제 환경(Python 3.12.3)에서 실측한 수치예요. 환경에 따라 달라질 수 있어요.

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

병목은 텍스트 파싱이고 나머지 단계는 다섯 자리 처리량이에요. 중복 스캔은 O(n) 그룹화 + 날짜 버킷 비교이며, O(n²) 전체 쌍 스캔과 정확히 같은 쌍을 찾는다는 게 무작위 테스트로 검증됐어요. 저장소에는 브루트포스 오라클 테스트를 포함해 자동화 테스트 173개가 있어요.

## 자주 빠지는 함정

1. 스캔 이미지에서는 추출이 안 돼요. 이 키트는 텍스트 레이어만 처리해요. 먼저 `pdftotext -layout invoice.pdf invoice.txt`로 텍스트화하고, 스캔본은 사전에 OCR을 거쳐 주세요. 읽지 못한 필드는 숫자를 지어내지 않고 `MISSING_*`로 표시돼요.
2. 환율표에 통화가 빠져 있으면 `MissingRateError`로 멈춰요. 환율을 추가하고 다시 실행해 주세요. 내장 환율은 예시 스냅샷이니 실무에서는 본인 회계 환율을 써 주세요.
3. 근사 중복을 자동 삭제하지 마세요. 같은 판매자·같은 금액·1일 차이는 재발행일 수도 있고 실제 거래 두 건일 수도 있어요. 리포트를 확인한 뒤 판단해 주세요.
4. 날짜 모호성에는 고정 규칙이 있어요. 점 구분은 `DD.MM.YYYY`, 연도가 맨 뒤인 슬래시 구분은 `MM/DD/YYYY`, 연도가 맨 앞이면 항상 연-월-일이에요. 입력 쪽 규칙이 다르면 미리 통일해 주세요.
5. 대사가 안 맞으면 행 번호부터 확인해 주세요. `ledger_diffs.csv`에는 각 차이의 정확한 차액과 장부 행 번호가 들어 있어요. 송장 번호가 없는 송장은 매칭할 수 없어 따로 나열돼요.

## 받는 방법

소스는 여기예요: https://github.com/xx6708603-sys/invoice-automation-kit (MIT, Python 3.11+, 의존성 제로). 송장과 장부 더미를 정리·대사해야 하거나, 이 파이프라인을 본인 필드와 규칙에 맞게 바꾸고 싶다면 Fiverr 프로필 dishaodev를 봐 주세요. 데이터 클리닝과 자동화 작업을 주로 받고 있어요.
