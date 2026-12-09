# How Do You Build a Support Bot That Never Invents a Policy? A Zero-Dependency Python Kit in 3 Steps

If you run a small shop, your support inbox has a familiar rhythm. "How long does standard shipping take?" "What about express?" "Can I return an unused item?" "Can I get a refund for order ORD-12345?" None of these questions are hard. The pain is repetition, plus the risk that a cheerful chatbot invents a shipping time or a returns rule that your store never promised. A customer screenshots it, and now you own a policy you never wrote.

Feeding your help docs to a large model does not automatically fix that. The model can still paraphrase "3 to 5 business days" into something else, and it rarely shows you exactly which sentence it relied on. `ai-support-agent-kit` takes a narrower, auditable route: it runs entirely on your machine with the Python standard library, retrieves evidence from your own `.txt` / `.md` help documents, drafts replies where every factual sentence carries a citation, and hands risky or low-confidence conversations to a human with machine-readable reasons. No network calls in the default local mode, no API key, and no invented policies.

## 3 steps to run it

Step 1, clone the repo:

```bash
git clone https://github.com/xx6708603-sys/ai-support-agent-kit.git
cd ai-support-agent-kit
```

Step 2, run the bundled demo. It ships three help documents (shipping, returns, warranty) and a seven-turn conversation:

```bash
python3 examples/demo.py
```

Step 3, read the output. Here is the opening of my local run, verbatim:

```text
Knowledge base: 3 documents, 3 chunks (incremental index, 72 terms)

Multi-turn conversation (session demo-1):

Q: How long does standard shipping take?
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days after your order ships. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
   confidence=0.261 intent=shipping intent_confidence=0.667 escalate=False category=shipping priority=normal

Q: What about express?
   resolved_query: long standard shipping take What about express?
```

Two things matter here. Every factual sentence ends with a citation like `[Source: shipping.md#0]`, so you can trace it back to the exact chunk. And the follow-up "What about express?" is meaningless on its own, so the session memory expands it with topic terms from the previous turn before retrieval. That expanded `resolved_query` is exposed on every answer, which makes the behavior auditable instead of magical.

## Core features: cited drafts, multi-turn memory, and a human handoff queue

Pointing the kit at your own documents takes a few lines. I ran this exact snippet locally:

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

The real output:

```text
Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
confidence=0.255 intent=shipping escalate=False
resolved: long standard shipping take What about express?
```

Retrieval is dual-path: a hand-written TF-IDF cosine similarity plus a hashed-vector cosine similarity, fused into one ranking where each result carries `score`, `tfidf_score`, and `vector_score`. The default drafter is a local template that only selects evidence sentences, so it structurally cannot state a fact your documents do not contain. If you want a hosted model for tone, implement the `LLMProvider` protocol in your own deployment code; the citation, AI-disclosure, and escalation layers keep working around it.

The handoff queue is where this kit separates itself from a chat demo. When the demo customer writes "This is terrible, I want a refund of $80 right now!", the agent stops answering and escalates with four reasons:

```text
Q: This is terrible, I want a refund of $80 right now!
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. I cannot confirm the answer to that from our help documents, so I am escalating this to a human agent who can help you directly.
   confidence=0.000 intent=refund intent_confidence=0.714 escalate=True category=refund priority=urgent
   reasons: refund_intent:refund, negative_sentiment:terrible, low_confidence:0.000, no_evidence
   handoff_ticket: 2
```

A medical question ("I have chest pain, what medication dosage should I take?") escalates immediately with reasons including `medical_topic:chest pain` and `sensitive_intent:medical`. Escalated conversations enter a priority queue with per-priority SLA budgets and wait-time aging. In the demo, after the clock advances 400 seconds, the urgent refund ticket shows `sla=breached` and sorts first; an agent calls `claim()` so nobody double-answers. The queue also supports dedupe, resolve, requeue, and JSON export.

Document updates do not need a full reindex. When the demo changes the shipping policy from "3 to 5" to "4 to 6" business days, the output reads `update touched 1 chunk(s); corpus still 3 chunks`, and the next answer cites the new policy as `[Source: shipping.md#3]`. The incremental index only touches that document's postings, persists to JSON, and is covered by randomized differential tests proving it matches a from-scratch rebuild. Ticket triage and analytics come along: `'Urgent: my package tracking shows lost, order is $650' -> category=shipping priority=urgent`, and the session stats report `total_interactions: 8`, `auto_resolution_rate: 0.5`, and `escalation_rate: 0.5` — enough to build a weekly support report.

## Benchmarks (measured locally)

Command: `python3 benchmarks/bench.py`. Environment: Python 3.12.3 on x86_64, a shared machine, so treat these as order-of-magnitude and rerun on your hardware:

| Benchmark | Local result |
| --- | --- |
| Index 5,000 documents | 0.864s (0.173 ms/doc) |
| 1,000 queries, top_k=3 | 20.679 ms/query |
| Incremental update of 100 documents | 0.059s (0.589 ms/doc) |
| Full rebuild of 5,000 documents | 2.153s — incremental update is 36.6x faster |
| Handoff queue: enqueue + claim 1,000 tickets | 2.454 ms/ticket |

The synthetic corpus uses a small shared vocabulary, so almost every document is a query candidate — a worst case for latency. Real help centers have more varied wording and smaller candidate sets. The repo ships 195 automated tests covering memory, intent, the handoff queue, incremental indexing, and end-to-end integration.

## Pitfalls to know before you ship

1. Retrieval is lexical, not semantic. A paraphrase that shares no vocabulary with your documents can miss. Add synonym lines to your docs, write frequent phrasings into the FAQ text, or plug an embedding retriever behind the `Retriever` interface.
2. Intent confidence is keyword-based, and the default 0.45 handoff threshold is calibrated for e-commerce support wording. Re-tune keywords and thresholds on your own logs before going live in a different domain or language.
3. The local template drafter copies evidence sentences. It does not rewrite tone, translate, or reason across documents. Use an `LLMProvider` for phrasing, but constrain it to the evidence and keep the citations.
4. Chunking is paragraph- and length-based; tables and complex Markdown layouts are treated as plain text. Break policy tables into plain sentences before ingestion.
5. Memory and the handoff queue are in-process. Persist them with `export()` / `to_dict()` if you need durability across restarts. And do not remove the AI identity disclosure at the start of every reply — many platforms and jurisdictions require it.

## Wrapping up

If you already have a folder of help documents and would rather not send customer conversations to a vendor cloud, this kit works as a delivery base: ingest, tune the threshold, review escalation reasons, and export the weekly stats, all locally. The repo is at https://github.com/xx6708603-sys/ai-support-agent-kit . If you would like this kind of cited, handoff-ready AI workflow adapted to your own documents and rules, the Fiverr profile dishaodev lists a matching AI customer-support workflow service.
