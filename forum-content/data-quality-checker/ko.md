# 더러운 데이터 5만 행을 0.38초 만에 검증하기: CSV에 0~100점을 매기고 깨진 행을 짚어 주는 Python 오픈소스

데이터 파이프라인에는 꼭 이 순간이 와요. 상류에서 CSV가 도착했는데 그 안에 빈 이메일, 150이라는 나이, 중복된 기본 키, ` HangZhou `처럼 공백과 대문자로 적힌 도시명, start가 end보다 큰 행이 숨어 있어요. 그런 파일이 웨어하우스에 들어가면 리포트 숫자가 안 맞기 시작하고, 문제 행을 찾는 데 오후가 다 가요.

data-quality-checker는 바로 그 입구 관문을 위해 만든 의존성 제로 Python 라이브러리예요. 코드나 YAML로 규칙을 선언하면 0~100 품질 점수가 나오고, 모든 문제가 행·필드·규칙·실제 값까지 특정돼요. 바뀐 행만 다시 검증하거나, 두 번의 실행 결과 품질 추세를 Markdown 리포트로 비교할 수도 있어요. 아래 출력은 모두 제 환경에서 `PYTHONPATH=src python3 examples/demo.py`를 실행한 실제 결과예요.

## 3단계로 첫 점수 내기

```bash
git clone https://github.com/xx6708603-sys/data-quality-checker.git
cd data-quality-checker
PYTHONPATH=src python3 examples/demo.py
```

demo에는 일부러 더럽힌 고객 데이터 5행이 들어 있어요. 실제 출력이에요.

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

5행에 문제 7건, 전부 행 번호가 붙어 있어요. 점수는 완전성·유일성·일관성·유효성 4개 차원으로, 각 차원은 `100 * (1 - 문제 수 / 검사 수)`, 가중치(기본 0.30 / 0.25 / 0.20 / 0.25)로 합쳐져 A ≥ 95, B ≥ 85, C ≥ 70, D ≥ 50, F는 50 미만이 돼요.

## 핵심 기능

### 코드로 써도 YAML로 써도 결과는 동일해요

코드로 쓰는 방식은 demo에서 이렇게 돼 있어요.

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

같은 규칙 세트를 YAML 형식 파일(`examples/rules.yaml`)로 쓸 수도 있어요. 파서는 표준 라이브러리로 직접 작성해서 PyYAML이 필요 없어요.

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

demo에서 두 형식이 일치하는 걸 보여 줘요.

```text
=== Declarative rules from examples/rules.yaml ===
Rules loaded from DSL: 7
Code-built score: 79.64 | DSL score: 79.64
Identical issue lists: True
```

지원 범위 밖의 표기(플로우 매핑, 블록 스칼라, 탭 들여쓰기, 키 중복)는 조용히 잘못 읽지 않고 행 번호가 붙은 `DSLError`를 발생시켜요.

### 실제로 실행할 수 있는 수정 제안

규칙마다 복구 전략이 연결돼 있고, 결정적인 헬퍼(`dedupe`, `fill_missing`, `normalize_field`, `clamp_range`)로 적용할 수 있어요.

```text
=== Fix suggestions ===
[map_to_allowed] enum:status on status (1 issues): Map near-miss status values to the allowed set via a lookup table; send unmapped values back to the source system.
[normalize_format] format:city on city (1 issues): Rewrite city to its canonical form (trim, case-fold, ISO dates) before loading downstream.
[fill_missing] not_null:email on email (1 issues): Fill missing email with the column mode (categorical) or median (numeric), or a documented default; flag imputed rows.
[clamp_or_quarantine] range:age on age (1 issues): Quarantine out-of-range age rows for source review; clamp only when the business rule allows it, never silently.
[dedupe_keep_first] unique:id on id (1 issues): Drop later duplicates of id, keep the first occurrence; log dropped row numbers for audit.
```

적용하고 다시 검사하면 이렇게 돼요.

```text
=== Apply fixes and re-check ===
Rows after dedupe: 4
Score before fixes: 79.64 (grade C)
Score after fixes: 93.33 (grade B)
Remaining issues: 3
```

79.64(C)가 93.33(B)가 되고, 문제 3건이 솔직하게 남아요. 헬퍼가 업무 의미를 추측하지는 않아요. 클램프와 채우기는 사용자가 선택하는 전략이에요.

### 증분 재검증

피드는 매일 오니까 전부 다시 검사하는 건 낭비예요. `snapshot()`은 행마다 SHA-256 지문을 기록해요. `check_incremental()`은 새 행과 바뀐 행만 다시 평가하고(유일성이라는 유일한 전역 규칙은 전체를 다시 스캔해요), 문제를 신규·수정됨·변경 없음으로 분류해요. 합쳐진 리포트는 전체 검사와 동일하다는 게 변형 데이터셋에 대한 무작위 오라클 테스트로 증명됐어요.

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

스냅샷 이후 규칙 세트가 바뀌었으면 증분 검사는 추측하지 않고 전체 스냅샷을 다시 찍으라고 거부해요.

### 추세 리포트와 일괄 검사

`compare_reports(before, after)`는 Markdown 추세 리포트를 만들어요. 클라이언트가 실제로 읽는 "수정 전후" 증거로 쓸 수 있어요.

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

또 `check_directory()`로 벤더 CSV 폴더 전체를 점수 순으로 매길 수 있어요.

```text
=== Batch CSV check ===
Batch: 2 files, 5 rows, 7 issues
Average quality score: 79.80 (grade C)
  customers_a.csv: score 71.88 (grade C), 5 issues / 3 rows
  customers_b.csv: score 91.67 (grade B), 2 issues / 2 rows
```

## 벤치마크 (본기 실측)

`PYTHONPATH=src python3 benchmarks/bench.py`는 시드 고정으로 생성한 더러운 데이터 50,000행을 써요. 제 환경(Python 3.12.3)에서 실측한 수치예요.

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

전체 검사는 초당 약 13만 행이에요. 증분 검사의 하한은 지문 스캔과 유일성 재스캔이라 규칙이 무거울수록 이점이 커지고, 가벼운 규칙에서는 1배에 가까워져요. 이 점은 숨기지 않고 명시했어요. 테스트는 163개로, 무작위 오라클 4종(엔진 대 브루트포스, DSL 대 수작업 규칙, 증분 대 전체, 추세 차이 대 단순 재계산)을 포함해요.

## 자주 빠지는 함정

1. CSV 값은 문자열이에요. YAML 열거값에 따옴표를 붙여 주세요. 스칼라는 타입을 유지하니 데이터가 문자열로 오면 `allowed: ["1", "2"]`로 써야 해요. 안 그러면 `"1"`과 `1`이 일치하지 않아요.
2. 증분 행 동일성은 위치 기준이에요. 중간에 한 행을 끼우면 그 뒤 행이 전부 변경으로 표시돼요. 보수적이고 항상 옳은 설계지만, 추가 중심 피드에서 효과가 가장 커요.
3. 숫자 형식은 미리 정규화해 주세요. 범위 검사와 숫자 교차 필드 검사는 `float()`로 파싱해요. 천 단위 구분자는 미리 제거해 주세요. 파싱 못 하는 값은 크래시가 아니라 문제로 보고돼요.
4. 아주 큰 파일은 나눠 주세요. 처리는 메모리 안에서 이뤄져요. 수 GB 입력은 호출 쪽에서 청크로 나눠 주세요. CSV가 아니어도 `list[dict]` 형태로 바꾸면 검사할 수 있어요.
5. 수정을 무턱대고 적용하지 마세요. 클램프와 채우기는 데이터 의미를 바꿔요. 업무 규칙이 허용할 때만 적용하고, 채운 행에는 감사 플래그를 붙여 주세요.

## 받는 방법

소스는 여기예요: https://github.com/xx6708603-sys/data-quality-checker (MIT, Python 3.11+ 표준 라이브러리만. pandas도 YAML 라이브러리도 필요 없어요). "B등급 이상 아니면 적재하지 않기" 게이트는 제가 클라이언트 데이터 클리닝에서 쓰는 워크플로예요. 더러운 CSV를 분석 가능한 상태로 만들거나 파이프라인에 품질 게이트를 넣고 싶다면 Fiverr 프로필 dishaodev를 봐 주세요.
