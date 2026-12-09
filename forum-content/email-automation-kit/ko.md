# 6개 주소 목록에서 함정 3개를 먼저 찾아내는 법: 의존성 없는 Python으로 메일 발송을 실발송 전에 리허설하기

작은 가게의 주간 뉴스레터나 프로모션 발송에서 가장 무서운 건 문장 실력이 아니라, 발송 버튼을 누른 뒤에야 문제가 드러나는 순간이에요. 같은 고객이 Ada@Example.com과 ada+promo@example.com 두 개로 중복돼 있거나, 수신 거부한 분이 목록에 남아 있어 스팸 신고가 들어오거나, 템플릿 변수 이름을 틀려서 {{planet}} 그대로 메일이 나가거나, 발송 업체의 분당 한도를 넘어 일시 정지를 당하는 경우죠. 이런 문제는 실제로 보내지 않아도 찾을 수 있어요. 실발송 전에 한 번 리허설하면 충분해요.

email-automation-kit은 그 리허설을 위한 의존성 없는 Python 3.11+ 툴킷이에요. 수신자 목록 정리, 수신자별 메일 병합, 속도 제한이 걸린 시뮬레이션 발송 큐, 오픈·클릭 집계, 반송 분류와 억제 목록 생성을 다룹니다. 실제 메일은 전혀 보내지 않아요. 시뮬레이션 발송기가 실제 SMTP나 API 발송기와 같은 형태의 로그를 만들기 때문에, 오프라인에서 캠페인 전체를 돌려 보고 로그를 읽으며 목록과 템플릿을 고친 뒤에야 업체 연동 여부를 결정할 수 있어요.

## 3단계로 실행하기

1단계: 저장소를 클론해요.

```bash
git clone https://github.com/xx6708603-sys/email-automation-kit
cd email-automation-kit
```

2단계: 데모를 실행해요. 표준 라이브러리만 사용하므로 설치할 것이 없어요.

```bash
PYTHONPATH=src python3 examples/demo.py
```

3단계: 출력을 읽어요. 데모는 6행짜리 CSV 목록을 수신자 정리, 메일 병합, 속도 제한 시뮬레이션 큐, 오픈·클릭 집계, 반송 억제까지 다섯 단계를 거치게 해요. 아래 출력은 모두 로컬에서 실행한 결과를 그대로 옮긴 거예요.

## 핵심 기능

### 1. 수신자 정리: 중복·무효·수신 거부를 숫자로 보여줘요

정리 과정에서는 주소 정규화(대소문자, +tag 접미사, Gmail 점), 중복 제거, 형식이 잘못된 주소 제외, 수신 거부 목록 필터링을 수행하고 사유별 개수를 리포트로 돌려줘요. 데모 목록에는 중복(ada+promo), 잘못된 형식(not-an-email), 수신 거부(cy@example.com)가 들어 있어요.

```text
== 1. Recipient cleaning ==
total=6 invalid=1 duplicates_removed=1 unsubscribed_removed=1 kept=3
kept: Ada@Example.com, bo@example.com, di@example.com
```

6개가 들어와 3개가 남고, 제외 사유가 전부 숫자로 확인돼요. 나중에 왜 줄었냐는 질문에도 추측이 아니라 리포트로 답할 수 있어요.

### 2. 메일 병합: 변수와 조건 블록

템플릿은 {{변수}} 치환과 중첩 가능한 {{#if 필드}} 조건 블록을 지원해요. VIP 문단이나 쿠폰 문단은 해당 필드가 있는 수신자에게만 보여요. 변수가 없을 때의 정책은 error, keep, blank, default 네 가지 중에서 고를 수 있어요.

```python
from email_automation_kit import (
    SendQueue, SimulatedSender, clean_recipients,
    load_from_csv_text, render_template,
)

csv_text = "email,name,city,vip,coupon\nAda@Example.com,Ada,Hangzhou,yes,SAVE20\n"
result = clean_recipients(load_from_csv_text(csv_text), unsubscribed=[])
template = "Hi {{name}}, your {{city}} picks are ready.{{#if vip}} VIP early access is on.{{/if}}"
for r in result["recipients"]:
    print(render_template(template, r.context()))
```

실행 결과를 보면 하나의 템플릿에서 세 가지 메일이 만들어져요.

```text
== 2. Mail merge ==
[Ada@Example.com] Ada, this week's picks for Hangzhou
  Hi Ada, your Hangzhou store picks are ready. VIP early access is on. Use SAVE20 today.
[bo@example.com] Bo, this week's picks for Shanghai
  Hi Bo, your Shanghai store picks are ready. Use SAVE10 today.
[di@example.com] Di, this week's picks for Hangzhou
  Hi Di, your Hangzhou store picks are ready.
missing=keep: Hi Ada from {{planet}}
missing=default: Hi friend
```

Ada에게는 VIP 문장과 SAVE20이, Bo에게는 SAVE10만, Di에게는 둘 다 보이지 않아요. missing=keep 줄이 바로 리허설의 가치예요. keep 정책에서는 빠진 필드가 {{planet}} 그대로 고객에게 갈 수 있거든요. 그걸 오프라인에서 잡아내는 게 핵심이에요.

### 3. 속도 제한 시뮬레이션 발송 큐

큐는 분당 속도로 발송을 예약하고, 일시 정지와 재개, 실패 시 재시도, 시도마다 분 단위 로그 기록을 지원해요. 데모는 분당 2통으로 돌고, di@example.com은 항상 실패, bo@example.com은 한 번 실패한 뒤 성공하도록 설정돼 있어요.

```text
== 3. Simulated send queue (rate 2/min, no real email) ==
paused process: {'sent': 0, 'failed': 0, 'retried': 0, 'paused': True, 'pending': 3}
resumed process: {'sent': 2, 'failed': 1, 'retried': 3, 'paused': False, 'pending': 0}
  minute=0 Ada@Example.com status=sent attempt=1
  minute=1 bo@example.com status=retry attempt=1
  minute=2 di@example.com status=retry attempt=1
  minute=1 bo@example.com status=sent attempt=2
  minute=3 di@example.com status=retry attempt=2
  minute=3 di@example.com status=failed attempt=3
summary: {'pending': 0, 'sent': 2, 'failed': 1, 'total': 3, 'log_entries': 6, 'simulated_minutes': 4}
```

속도를 업체 한도에 맞추면 캠페인 전체 소요 시간과 재시도가 차지할 할당량을 실제 할당량을 쓰기 전에 가늠할 수 있어요.

### 4. 오픈·클릭 집계와 최적 발송 시간

send, open, click 이벤트를 가져오면 캠페인별 고유 오픈과 고유 클릭을 집계하고 발송 시간대 순위를 매겨요. ada+tag@example.com의 오픈은 Ada 본인에게 귀속되기 때문에 고유 오픈 수가 부풀지 않아요.

```text
== 4. Open/click analytics ==
evening-flash: sent=2 unique_opens=1 unique_clicks=0 open_rate=0.5 click_rate=0.0 click_to_open=0.0
weekly-picks: sent=3 unique_opens=2 unique_clicks=1 open_rate=0.6667 click_rate=0.3333 click_to_open=0.5
best_hour=9 ranking=[{'hour': 9, 'sent': 3, 'unique_opens': 2, 'open_rate': 0.6667}, {'hour': 20, 'sent': 2, 'unique_opens': 1, 'open_rate': 0.5}]
```

### 5. 반송 분류와 억제 목록

실제 캠페인 뒤에는 업체의 반송 리포트를 가져오면 돼요. SMTP 클래스와 메시지 단서로 hard, soft, complaint, unknown으로 분류하고, 하드 반송과 신고는 자동으로 억제 목록에 들어가요. 다음 발송용 깨끗한 목록도 바로 뽑을 수 있어요.

```text
== 5. Bounce classification & suppression ==
counts: {'hard': 1, 'soft': 1, 'complaint': 1, 'unknown': 1}
suppressed: ['angry@example.com', 'di@example.com']
next send list: ['Ada@Example.com', 'bo@example.com']
```

CLI도 있어서 render, clean, simulate, analytics, bounce 서브커맨드로 파일을 직접 처리할 수 있어요. 크론 작업이나 작은 관리 스크립트에 넣기 좋은 형태예요.

## 벤치마크 (로컬 실측)

저장소에 benchmarks 디렉터리가 없어서 아래 숫자는 로컬 한 대에서 직접 측정한 값이에요.

- 수신자 10000개 정리(CSV 파싱 포함): 0.238초, kept=10000
- 조건 블록이 있는 템플릿 렌더링 10000회: 0.090초
- 전체 데모(examples/demo.py) 3회 실행: 1.215초, 0.882초, 0.456초(인터프리터 시작 포함)
- 테스트 스위트: 57개 전부 통과, 0.063초. 무작위 대조 검증(무작위 수신자 300개를 전수 중복 제거와 비교, 무작위 이벤트 600개를 전수 재집계와 비교)도 포함돼요

수천에서 수만 개 규모 목록이라면 매 발송 전에 리허설을 돌려도 충분히 빨라요.

## 자주 빠지는 함정

1. 실제 메일을 보내지 않아요. SimulatedSender는 결정적이고 오프라인이에요. 운영 환경에서는 같은 send(job) 인터페이스로 SMTP나 업체 API를 구현하고, SPF, DKIM, DMARC, 수신 거부 링크 처리를 직접 추가해야 해요.
2. 주소 검증은 형식만 봐요. DNS나 MX 조회, 메일박스 존재 확인은 하지 않아서, 형식은 맞지만 죽은 주소는 반송 단계에서야 드러나요.
3. 템플릿은 변수와 if 블록만 지원해요. 루프, 필터, HTML 이스케이프가 없으니 HTML 메일에 사용자 데이터를 넣기 전에 직접 이스케이프해 주세요.
4. 최적 발송 시간 분석은 발송 시간대별 고유 오픈만 봐요. 시간대, 요일 효과, 유의성은 모델링하지 않으니 3통에서 나온 0.6667 같은 숫자는 결론이 아니라 힌트로 보세요.
5. 반송 분류는 SMTP 클래스와 메시지 단서를 사용해요. 5.7.1 같은 확장 상태 코드는 앞자리 클래스와 단서로 매칭하고 전체 확장 코드표는 없어서, 업체 고유 코드는 한 번 눈으로 확인하는 게 좋아요.

## 마무리

코드는 https://github.com/xx6708603-sys/email-automation-kit 에 있고 MIT 라이선스예요. 명령어 하나로 전체 데모가 돌아가요. 목록 정리와 병합 템플릿, 발송 리허설을 자기 가게 운영 흐름에 연결하고 싶다면 Fiverr 프로필 dishaodev에 맞춤 자동화 서비스 안내가 있으니 참고해 보세요.
