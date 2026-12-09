# 정책을 지어내지 않는 상담 봇, 어떻게 만들까요? 의존성 0개 파이썬 키트 3단계 체험

작은 쇼핑몰을 운영해 보셨다면 상담 흐름이 익숙하실 거예요. "표준 배송은 며칠 걸려요?" "급행은요?" "미사용 제품 교환 돼요?" "주문 ORD-12345 환불해 주세요." 질문 자체는 어렵지 않아요. 힘든 건 반복이고, 챗봇이 가게에서 약속한 적 없는 배송 기간이나 반품 규칙을 그럴듯하게 만들어 버리는 위험이에요. 고객이 화면을 캡처해 두면, 쓴 적 없는 정책을 떠안게 돼요.

도움말 문서를 대형 모델에 넣는다고 이 문제가 자동으로 해결되지는 않아요. 모델은 "3 to 5 business days"를 다른 표현으로 바꿀 수 있고, 어떤 문장을 근거로 삼았는지도 잘 보여 주지 않아요. `ai-support-agent-kit`은 더 좁고 감사하기 쉬운 길을 택해요. 파이썬 표준 라이브러리만으로 로컬에서 실행하고, 내 `.txt` / `.md` 도움말 문서에서 근거를 찾아 사실 문장마다 출처를 붙인 답변 초안을 만들어요. 근거가 부족하거나, 의도가 민감하거나, 신뢰도가 낮으면 억지로 답하지 않고 기계가 읽을 수 있는 이유를 붙여 사람에게 넘겨요. 기본 로컬 모드에서는 네트워크 호출이 없고, API 키도 필요 없으며, 정책을 지어내지 않아요.

## 3단계로 실행하기

1단계, 저장소를 클론해요.

```bash
git clone https://github.com/xx6708603-sys/ai-support-agent-kit.git
cd ai-support-agent-kit
```

2단계, 동봉된 데모를 실행해요. 배송, 반품, 보증 문서 3개와 7턴 대화가 들어 있어요.

```bash
python3 examples/demo.py
```

3단계, 결과를 확인해요. 제가 로컬에서 실행한 출력의 앞부분을 그대로 가져왔어요.

```text
Knowledge base: 3 documents, 3 chunks (incremental index, 72 terms)

Multi-turn conversation (session demo-1):

Q: How long does standard shipping take?
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days after your order ships. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
   confidence=0.261 intent=shipping intent_confidence=0.667 escalate=False category=shipping priority=normal

Q: What about express?
   resolved_query: long standard shipping take What about express?
```

눈여겨볼 점이 두 가지예요. 첫째, 사실 문장 끝에 `[Source: shipping.md#0]` 같은 출처가 붙어서 원래 청크까지 추적할 수 있어요. 둘째, 두 번째 질문 "What about express?"는 혼자서는 의미가 없어서, 세션 메모리가 이전 턴의 주제 단어로 확장한 뒤 검색해요. 확장된 `resolved_query`가 모든 답변에 붙으니 동작을 감사할 수 있어요.

## 핵심 기능: 출처 붙은 초안, 멀티턴 기억, 사람 인계 큐

내 문서로 향하게 하는 코드는 몇 줄이면 돼요. 아래 조각도 로컬에서 실행해 봤어요.

```python
from ai_support_agent_kit import (
    HandoffQueue, IncrementalIndex, MemoryStore, Responder,
)

index = IncrementalIndex()
index.add_document("shipping.md", "Standard shipping takes 3 to 5 business days.\nExpress shipping takes 1 to 2 business days and costs $12.", source="shipping.md")
queue = HandoffQueue()
agent = Responder.from_index(index, memory=MemoryStore(), handoff_queue=queue)

a = agent.chat("customer-42", "How long does standard shipping take?")
print(a.text)
print(f"confidence={a.confidence:.3f} intent={a.intent} escalate={a.escalate}")
f = agent.chat("customer-42", "What about express?")
print("resolved:", f.resolved_query)
```

실제 출력이에요.

```text
Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
confidence=0.255 intent=shipping escalate=False
resolved: long standard shipping take What about express?
```

검색은 두 경로를 합쳐요. 직접 쓴 TF-IDF 코사인 유사도와 해시 벡터 코사인 유사도를 융합하고, 각 결과에 `score`, `tfidf_score`, `vector_score`가 붙어요. 기본 초안 생성기는 로컬 템플릿이라 근거 문장만 고르니, 문서에 없는 사실을 구조적으로 쓸 수 없어요. 호스팅 모델로 말투를 다듬고 싶으면 내 배포 코드에서 `LLMProvider` 프로토콜을 구현하면 돼요. 출처, AI 고지, 에스컬레이션 층은 그대로 동작해요.

사람 인계 큐가 이 키트와 단순 채팅 데모를 가르는 지점이에요. 데모 고객이 "This is terrible, I want a refund of $80 right now!"라고 쓰면, 에이전트는 답을 멈추고 네 가지 이유와 함께 넘겨요.

```text
Q: This is terrible, I want a refund of $80 right now!
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. I cannot confirm the answer to that from our help documents, so I am escalating this to a human agent who can help you directly.
   confidence=0.000 intent=refund intent_confidence=0.714 escalate=True category=refund priority=urgent
   reasons: refund_intent:refund, negative_sentiment:terrible, low_confidence:0.000, no_evidence
   handoff_ticket: 2
```

의료 질문 "I have chest pain, what medication dosage should I take?"도 `medical_topic:chest pain`, `sensitive_intent:medical` 같은 이유로 즉시 넘어가요. 넘어간 대화는 우선순위별 SLA 예산과 대기 시간 가중을 가진 큐에 들어가요. 데모에서 시계를 400초 앞으로 돌리면 긴급 환불 티켓이 `sla=breached`가 되어 맨 앞에 와요. 상담원이 `claim()`하면 중복 답변이 생기지 않아요. 큐는 중복 제거, 해결, 재투입, JSON 내보내기도 지원해요.

문서를 바꿀 때 전체 재인덱싱은 필요 없어요. 데모에서 배송 정책을 "3 to 5"에서 "4 to 6"으로 바꾸면 출력은 `update touched 1 chunk(s); corpus still 3 chunks`가 되고, 다음 답변은 새 정책을 `[Source: shipping.md#3]`로 인용해요. 증분 인덱스는 바뀐 문서의 포스팅만 건드리고 JSON으로 저장할 수 있으며, 무작위 차분 테스트로 처음부터 다시 만든 결과와 같다는 점이 증명돼요. 티켓 분류와 분석도 함께 와요. `'Urgent: my package tracking shows lost, order is $650' -> category=shipping priority=urgent` 같은 분류와 `total_interactions: 8`, `auto_resolution_rate: 0.5`, `escalation_rate: 0.5` 같은 세션 통계를 얻을 수 있어서 주간 보고서 재료로 쓰기 좋아요.

## 벤치마크 (로컬 실측)

실행 명령은 `python3 benchmarks/bench.py`예요. 환경은 Python 3.12.3, x86_64 공유 머신이라 숫자는 크기 감각으로 보시고, 본인 환경에서 다시 돌려 보세요.

| 벤치마크 | 로컬 실측 결과 |
| --- | --- |
| 문서 5,000개 인덱싱 | 0.864s (0.173 ms/doc) |
| 쿼리 1,000회 (top_k=3) | 20.679 ms/query |
| 문서 100개 증분 업데이트 | 0.059s (0.589 ms/doc) |
| 문서 5,000개 전체 재구축 | 2.153s — 증분 업데이트가 36.6배 빠름 |
| 인계 큐: 티켓 1,000건 등록과 수령 | 2.454 ms/ticket |

합성 코퍼스는 어휘가 작아서 거의 모든 문서가 쿼리 후보가 되니 지연 시간에는 최악의 경우예요. 실제 도움말 센터는 표현이 더 다양해서 후보 집합이 작아져요. 저장소에는 메모리, 의도, 인계 큐, 증분 인덱싱, 종단 간 통합을 다루는 자동 테스트 195개가 들어 있어요.

## 배포 전에 알아 둘 함정

1. 검색은 어휘 기반이지 의미 기반이 아니에요. 원문과 겹치는 단어가 없는 바꿔 말하기는 놓칠 수 있어요. 문서에 유의어 줄을 넣거나, 자주 쓰는 표현을 FAQ 본문에 적거나, `Retriever` 인터페이스 뒤에 임베딩 검색을 붙여 보세요.
2. 의도 신뢰도는 키워드 기반이고, 기본 인계 임계값 0.45는 이커머스 상담 표현에 맞춰져 있어요. 업종이나 언어가 바뀌면 내 로그로 키워드와 임계값을 다시 맞춘 뒤 배포하세요.
3. 로컬 템플릿 초안은 근거 문장을 복사할 뿐이에요. 말투를 바꾸거나 번역하거나 문서를 가로질러 추론하지 않아요. 표현을 다듬으려면 `LLMProvider`를 쓰되, 근거 범위 안에서만 쓰고 출처를 남기게 하세요.
4. 청킹은 문단과 길이 기준이라 표와 복잡한 마크다운 배치는 일반 텍스트로 취급돼요. 정책 표는 넣기 전에 평문 문장으로 풀어 주세요.
5. 메모리와 인계 큐는 프로세스 안에 있어요. 재시작 뒤에도 남기려면 `export()` / `to_dict()`로 저장하세요. 그리고 모든 답변 앞의 AI 고지는 지우지 마세요. 많은 플랫폼과 지역에서 요구하는 항목이에요.

## 마무리

도움말 문서 폴더가 이미 있고 고객 대화를 벤더 클라우드로 보내고 싶지 않다면, 이 키트를 납품 기반으로 쓰기 좋아요. 수집, 임계값 조정, 에스컬레이션 이유 검토, 주간 통계 내보내기까지 전부 로컬에서 끝나요. 저장소는 https://github.com/xx6708603-sys/ai-support-agent-kit 이에요. 출처를 붙이고 사람에게 넘길 수 있는 AI 워크플로를 내 문서와 규칙에 맞게 다듬고 싶으시다면, Fiverr 프로필 dishaodev에 맞는 AI 고객 상담 워크플로 서비스가 있어요.
