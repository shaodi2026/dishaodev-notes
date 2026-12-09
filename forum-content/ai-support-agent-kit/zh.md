# 小店客服每天重复答200次？用0依赖Python在3步内搭一个带引用、会转人工的本地客服Agent

做过小电商客服的人都熟悉这个场景：上午刚开店，消息就一条接一条进来。“标准配送要几天？”“那加急呢？”“未拆封能换货吗？”“订单 ORD-12345 能退款吗？”问题本身不难，难的是重复。更麻烦的是，普通聊天机器人一旦答错配送时效或退货政策，客户截图留证，后面全是纠纷。把文档喂给大模型也不自动安全：模型可能把“3到5个工作日”顺手改成别的数字，还不告诉你依据在哪。

`ai-support-agent-kit` 处理的是这条更窄、也更可审计的路线：只用 Python 标准库，在本机读取你自己的 `.txt` / `.md` 帮助文档，检索证据后拼出带引用的回复；证据不足、意图敏感或置信度太低时，不硬答，直接把会话转给人工，并留下可机读的转人工原因。默认本地模式不发网络请求，不需要 API 密钥，也不会自己编一条退货政策。

## 3 步上手

第一步，克隆仓库：

```bash
git clone https://github.com/xx6708603-sys/ai-support-agent-kit.git
cd ai-support-agent-kit
```

第二步，直接运行自带示例。它内置了配送、退货、保修三份文档和一段 7 轮对话：

```bash
python3 examples/demo.py
```

第三步，看结果。笔者在本机实跑的开头输出如下，逐字摘录：

```text
Knowledge base: 3 documents, 3 chunks (incremental index, 72 terms)

Multi-turn conversation (session demo-1):

Q: How long does standard shipping take?
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days after your order ships. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
   confidence=0.261 intent=shipping intent_confidence=0.667 escalate=False category=shipping priority=normal

Q: What about express?
   resolved_query: long standard shipping take What about express?
```

注意两点：一是每条事实句后面都有 `[Source: shipping.md#0]` 这类出处标记，你能回溯到原文块；二是第二句“What about express?”单独看没头没尾，系统用上一轮的主题词把它展开成 `resolved_query` 再检索，这就是多轮记忆在做的事。

## 核心功能：带引用的回答、多轮记忆与转人工队列

把示例换成你自己的文档，核心代码只有几行。下面这段笔者也实跑过：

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

实跑输出：

```text
Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
confidence=0.255 intent=shipping escalate=False
resolved: long standard shipping take What about express?
```

检索层是双路融合：手写 TF-IDF 余弦相似度加哈希向量余弦相似度，每条结果都带 `score`、`tfidf_score`、`vector_score`，方便你排查为什么这条证据排在前面。草稿层默认用本地模板，只挑证据句拼答案，所以它结构上就编不出文档里没有的事实；如果你想接大模型改语气，可以实现 `LLMProvider` 协议替换草稿层，引用、披露和转人工这几层护栏仍然保留。

转人工是这个工具和普通问答 demo 拉开差距的地方。示例里，客户说“This is terrible, I want a refund of $80 right now!”时，系统没有继续硬答，而是升级并给出四个原因：

```text
Q: This is terrible, I want a refund of $80 right now!
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. I cannot confirm the answer to that from our help documents, so I am escalating this to a human agent who can help you directly.
   confidence=0.000 intent=refund intent_confidence=0.714 escalate=True category=refund priority=urgent
   reasons: refund_intent:refund, negative_sentiment:terrible, low_confidence:0.000, no_evidence
   handoff_ticket: 2
```

医疗问题“I have chest pain, what medication dosage should I take?”同样被立即升级，原因里明写 `medical_topic:chest pain`、`sensitive_intent:medical`。升级后的会话进入带 SLA 的人工队列：示例把时钟推进 400 秒后，紧急退款单已经 `sla=breached` 并排在最前，客服用 `claim()` 认领后别人就不会重复回复。队列还支持去重、解决、退回和 JSON 导出。

文档更新也不用全量重建。示例中把配送政策从“3 to 5”改成“4 to 6”后，输出是 `update touched 1 chunk(s); corpus still 3 chunks`，下一次回答立刻引用新政策 `[Source: shipping.md#3]`。增量索引只动被改文档的倒排表，并可用随机差分测试证明它和全量重建结果一致。另外，工单分类和分析也一并给出：`'Urgent: my package tracking shows lost, order is $650' -> category=shipping priority=urgent`；会话统计里 `total_interactions: 8`、`auto_resolution_rate: 0.5`、`escalation_rate: 0.5`，足够做周报的底数。

除了 Python 接口，它还带一套命令行：`ingest` 读文档、`index` 把知识库落成 JSON 索引、`ask` 单问单答、`chat` 走多轮会话、`stats` 读 JSONL 日志出统计。适合不想写集成代码、想先在终端验证效果的同学：先把现有帮助中心导出的文档丢进去，跑十来个真实高频问题，看引用是否对得上、转人工原因是否合理，再决定要不要接进自己的客服入口。对接单交付的自由职业者来说，这套东西的价值在于可复核：客户能逐句点开引用看原文，能看到每单为什么被转给人工，而不是只能听一句“模型觉得应该这样答”。会话槽位会记住订单号、金额、邮箱等已确认信息，示例结束时 `Session slots: {'order_id': 'ORD-12345', 'amount': 80.0}`，后续追问不用让客户重复报单号。会话带轮次上限、LRU 会话上限和空闲过期，时钟可注入，写测试时能把时间冻住复现 SLA 判定，不用靠真实等待。

## 基准数字（本机实测）

运行命令：`python3 benchmarks/bench.py`。环境为本机 Python 3.12.3、x86_64，共享机器，数字只作量级参考，换机器请自行复跑：

| 基准 | 本机实测结果 |
| --- | --- |
| 索引 5,000 篇文档 | 0.864s（0.173 ms/doc） |
| 1,000 次查询（top_k=3） | 20.679 ms/query |
| 增量更新 100 篇文档 | 0.059s（0.589 ms/doc） |
| 全量重建 5,000 篇（对照） | 2.153s，增量更新快 36.6 倍 |
| 人工队列入队加认领 1,000 单 | 2.454 ms/ticket |

合成语料词表很小，几乎每篇文档都是查询候选，属于查询延迟的悲观情形；真实帮助中心用词更分散，候选集通常更小。仓库自带 195 个自动化测试，覆盖记忆、意图、转人工队列、增量索引与端到端集成。

## 常见坑

1. 检索是词法路线，不是语义向量。同义改写如果和原文没有共同词，可能召回不到。补救办法是给文档加同义词行，或把高频问法写进 FAQ 原文；需要语义召回时，在 `Retriever` 接口后接自己的嵌入实现。
2. 意图置信度是关键词加权算出来的，默认转人工阈值 0.45 是按电商客服措辞校准的。换行业、换语言前，先用自己的真实日志调阈值和关键词包，别直接套默认值上线。
3. 本地模板草稿只会选证据句，不会改语气、不会翻译、不会跨文档推理。想要更自然的措辞就接 `LLMProvider`，但要约束模型只能用证据并保留引用。
4. 切块按段落和长度走，表格和复杂 Markdown 排版按纯文本处理。政策里如果有关键表格，先把表格拆成一句一句的说明再入库。
5. 记忆和人工队列默认在进程内，重启会丢。需要跨重启保留时，用队列的 `export()` 和记忆的 `to_dict()` 落盘；另外，每条回复开头的 AI 身份披露不要删，很多平台和地区都要求保留。

## 结尾

如果你手里已经有一文件夹帮助文档，又不想把客户对话发到第三方云上，这个仓库可以直接当交付底座用：入库、调阈值、抽查转人工原因、导出周统计，四件事都能在本机完成。仓库地址：https://github.com/xx6708603-sys/ai-support-agent-kit 。如果你想把这类带引用、可转人工的 AI 工作流按自己的文档和规则落地，或者正在找人帮忙做定制，也可以看看 Fiverr 主页 dishaodev 的服务页，里面有对应的 AI 客服工作流服务。

本文由 AI 辅助创作，代码与输出均经本机实跑核对。
