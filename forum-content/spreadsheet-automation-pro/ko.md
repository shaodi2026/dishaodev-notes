# 매주 CSV 정리에 2시간씩 쓰시나요? 의존성 0개 파이썬으로 병합·정리·수식 재계산을 3단계로

월요일 아침 매출 내보내기는 시간을 빼앗는 데 재주가 있어요. 시스템 A는 금액을 `$1,200.50`로 쓰고, 시스템 B는 주문 키를 `order_id`가 아니라 `OID`라고 불러요. 날짜는 `2026/01/02` 형식으로 오고, 이메일은 대소문자와 여분 공백이 섞여 있으며, 중간에 중복 행과 빈 금액이 숨어 있어요. 복사하고 붙이고 서식을 고치고 수식을 눈으로 확인하다 보면 두 시간이 사라져요. 더 골치 아픈 건 원본 숫자 하나를 고쳤을 때 "하위 셀 중 무엇이 바뀌었고, 맞는가"를 감사할 수 있게 답하지 못한다는 점이에요. 두 표가 중복 키를 공유하면 부주의한 조인이 행 수를 조용히 불려서, 오류 메시지 하나 없이 보고서가 틀려져요.

`spreadsheet-automation-pro`는 이 귀찮은 일을 의존성 0개 파이썬 파이프라인으로 바꿔요. 병합, 정리, 검증, 피벗, 전후 비교 보고서에 더해 진짜 셀 수식 엔진이 들어 있어요. 수식은 의존성 그래프로 파싱되어 위상 순서로 평가돼요. 셀 하나를 고치면 하위 의존 셀만 다시 계산되고, 순환 참조나 0으로 나누기는 충돌이 아니라 명시적인 오류 값이 돼요. Python 3.11+ 표준 라이브러리만으로 돌아가요. pandas도 openpyxl도 필요 없고 설치할 것도 없어요.

## 3단계로 실행하기

1단계, 저장소를 클론해요.

```bash
git clone https://github.com/xx6708603-sys/spreadsheet-automation-pro.git
cd spreadsheet-automation-pro
```

2단계, 데모를 실행해요. 지저분한 매출 CSV 두 개를 만들고 전체 파이프라인을 돌린 뒤, 수식, 증분 재계산, 순환 탐지, 조인, 폭발 가드를 보여 줘요.

```bash
python3 examples/demo.py
```

3단계, 결과를 확인해요. 제가 로컬에서 실행한 출력 중 정리 부분을 그대로 가져왔어요. `OID`가 `order_id`로 매핑되고, 중복 행이 사라지고, 빈 금액이 설정한 전략대로 0으로 채워지는 점을 보세요.

```text
=== Merge (left join, OID -> order_id) ===
Merged headers: ['order_id', 'region', 'amount', 'date', 'email', 'category', 'qty']
Merged rows: 3

=== Clean ===
Cleaned rows: 3
{'order_id': 1, 'region': 'North', 'amount': 1200.5, 'date': '2026-01-02', 'email': 'alice@example.com', 'category': 'Widgets', 'qty': 10}
{'order_id': 2, 'region': 'South', 'amount': 800.0, 'date': '2026-01-03', 'email': 'bob@example.com', 'category': 'Gadgets', 'qty': 5}
{'order_id': 3, 'region': 'North', 'amount': 0.0, 'date': '2026-01-04', 'email': 'carol@example.com', 'category': 'Widgets', 'qty': 2}

=== Validate ===
Violations: 0
Accepted: 3 Rejected: 0
```

`$1,200.50`은 실수 1200.5가 됐고, `2026/01/02`는 `2026-01-02`가 됐고, ` Alice@Example.COM `은 `alice@example.com`이 됐어요. 검증은 작은 규칙 DSL로 빈 키, 금액 범위, 이메일 모양, 유일성을 확인해요. 엄격 모드에서는 위반 행이 이유와 함께 거부 행 파일로 가서 보고서에 조용히 섞이지 않아요.

## 핵심 기능: 수식 의존성 그래프, 증분 재계산, 폭발을 거부하는 조인

정리 뒤 데모는 금액과 수량을 `Sheet`에 넣고 수식을 써요.

```text
=== Formulas: dependency graph + topological evaluation ===
C1 = '=A1*B1' -> 12005.0
C2 = '=A2*B2' -> 4000
C3 = '=A3*B3' -> 0
D1 = '=SUM(C1:C3)' -> 16005.0
D2 = '=IF(D1>10000,"big","small")' -> big
D3 = '=AVERAGE(A1:A3)' -> 666.8333333333334
dependencies of D1: ['C1', 'C2', 'C3']
dependents of A1: ['C1', 'D3']
```

지원하는 문법에는 `+ - * / % ^`, 비교 연산, 셀 참조, `A1:A5` 같은 범위, 그리고 `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `ROUND`, `IF`, `AND`, `OR` 같은 함수가 들어 있어요. `IF`는 지연 평가라 타지 않는 분기는 평가되지 않아요. 평가는 반복형 위상 순서라 셀 10,000개짜리 의존 체인도 재귀 한계에 걸리지 않아요.

증분 재계산은 제가 가장 먼저 가져가고 싶은 기능이에요. 셀을 고치면 영향받는 하위 셀만 다시 계산하고 목록을 돌려주니 작업을 감사할 수 있어요.

```text
=== Incremental recalculation ===
set A3=250 -> recomputed ['C3', 'D1', 'D2', 'D3'] (count=4)
C3=500 D1=16505.0 D2=big D3=750.1666666666666
set B2=6 -> recomputed ['C2', 'D1', 'D2'] (count=3)
D1=17305.0 (full recalculation would recompute 6 cells)
```

API도 똑같이 곧아요. 제가 로컬에서 실행한 조각이에요.

```python
from spreadsheet_automation_pro import Sheet

s = Sheet()
s.set_many({"A1": 1200.5, "A2": 800, "B1": "=SUM(A1:A2)", "B2": '=IF(B1>1000,"big","small")'})
print(s.get("B1"), s.get("B2"), sorted(s.dependencies("B1")))
r = s.set("A2", 900)
print(r.recomputed, r.changed, s.get("B1"))
```

출력은 `2000.5 big ['A1', 'A2']`이고, 고친 뒤에는 `['B1', 'B2'] ['B1'] 2100.5`예요. B2는 다시 계산됐지만 "big" 그대로라 `changed`에는 B1만 들어가요. 편집이 실제로 무엇을 바꿨는지 감사할 때 쓸모 있는 작은 구분이에요.

오류는 예외가 아니라 값이에요.

```text
=== Cycle detection + error values ===
cycles: [['E1', 'F1', 'E1']]
E1 -> #CYCLE! (E1 -> F1 -> E1)
G1 (=1/0) -> #DIV/0!
G2 (=Z9+1) -> #REF!
```

순환은 `E1 -> F1 -> E1`이라는 전체 경로를 알려 주고, 원인을 고치면 하위 셀이 정상 값으로 돌아와요. 조인 쪽에서는 `join_tables`가 inner, left, right, full 조인, 다중 열 키, 양쪽에서 다른 키 이름, 키 정규화(공백 제거, 대소문자 접기, 숫자 비교), 충돌 접미사를 지원해요. 데모의 전체 조인은 `stats: matched=2 left_only=1 right_only=1 output=4`로 끝나요. 제가 가장 중요하게 보는 가드는 행을 만들기 전에 작동해요. `blocked: key ('1',) would expand to 400 rows (20 left x 20 right), limit is 100`. pandas의 `merge`라면 그 400행을 기꺼이 만들겠지만, 이 조인은 문제 키와 양쪽 그룹 크기를 짚어 줘요.

파이프라인의 나머지도 갖춰져 있어요. 피벗 테이블(데모는 `{'region': 'North', 'amount_sum': 1200.5}`를 출력해요), 단계별 영향과 형 변화와 널 비율을 담은 전후 비교 보고서, 검증 DSL, 일정 도우미(cron 식, Windows 작업 스케줄러 XML, JSON 작업 파일), 그리고 완전한 CLI예요. CSV 격자 안의 수식은 `python3 -m spreadsheet_automation_pro.cli sheet grid.csv -o computed.csv`로 바로 계산할 수 있고, 순환이나 오류를 찾으면 0이 아닌 값으로 끝나서 파이프라인 문지기 역할을 해요.

## 벤치마크 (로컬 실측)

실행 명령은 `python3 benchmarks/bench.py`예요. 환경은 Python 3.12.3, x86_64, 반복 실행의 중앙값, 공유 머신이에요. 본인 숫자는 본인 환경에서 다시 돌려 보세요.

| 벤치마크 | 로컬 실측 결과 |
| --- | --- |
| 수식 체인 셀 10,000개 (구축과 평가) | 608.72 ms |
| 조인 5,000 × 5,000행 (inner, 고유 키) | 83.70 ms |
| 전체 재계산, 셀 10,000개 체인 | 91.84 ms (9,999셀) |
| 꼬리 증분 편집 A9999 | 0.01 ms (1셀) — 전체보다 7745.3배 빠름 |
| 머리 증분 편집 A1 | 91.60 ms (9,997셀) |

저장소에는 통과하는 테스트 149개가 들어 있어요. 생성한 식을 파이썬 `eval`과 대조하고, 조인을 단순 중첩 루프 참조 구현과 대조하고, 무작위 DAG에서 증분과 전체 재계산을 대조하고, 순환 탐지를 단순 DFS와 대조하는 무작위 오라클 테스트도 포함돼요. "증분이 전체와 같다"는 주장이 아니라 테스트된 사실이에요.

## 믿고 쓰기 전에 알아 둘 함정

1. 설계상 CSV 우선이에요. 기본 `.xlsx` 읽기는 코어 범위 밖이라 Excel이나 Google Sheets에서 다른 이름으로 저장해 CSV로 만든 뒤 돌려 주세요. 대신 코어는 Python 3.11+가 돌아가는 곳이면 어디서든 돌아가요.
2. 처리는 메모리 안에서 해요. 수백만 행 내보내기는 처리 전에 나눠 주세요. 대상은 주간·월간 업무 내보내기이지 스트리밍 빅데이터가 아니에요.
3. 수식 범위는 의도적으로 Excel의 부분집합이에요. 배열 수식은 없고, 외부 통합 문서 참조도 없고, 텍스트 처리는 리터럴과 비교까지이며, 범위는 셀 200,000개가 상한이에요. 범위 밖 수식은 원본에서 동등한 단순 식으로 바꿔 주세요.
4. `merge`와 `join`은 다른 도구예요. `merge`는 v1 키 정렬 결합기(키마다 한 행, 먼저 온 쪽 우선)예요. `join`은 진짜 관계형 조인이라 중복 키가 펼쳐져요. 폭발 가드가 필요하면 `join`을 쓰세요.
5. 의미론을 챙기세요. 설정되지 않은 셀을 참조하면 `#REF!`가 돼요. Excel처럼 0으로 다루려면 `Sheet(empty_as_zero=True)`를 고르세요. `None` 키는 SQL처럼 절대 맞지 않아요. 날짜 파싱은 흔한 형식을 다루고, 드문 형식은 먼저 정규화해야 해요.

## 마무리

반복 업무가 "내보내기 몇 개를 합치고, 정리하고, 수식 열 몇 개를 계산해 요약하기"라면, 이 파이프라인을 한 번 설정해 두고 매 기간 결정적으로 다시 돌릴 수 있고 비교 보고서가 작업 증거가 돼요. 저장소는 https://github.com/xx6708603-sys/spreadsheet-automation-pro 이에요. 표 자동화를 내 파일 배치와 검증 규칙에 맞게 다듬고 싶으시다면, Fiverr 프로필 dishaodev에 맞는 데이터 정리 서비스가 있어요.
