# ポリシーを捏造しないサポートボットはどう作る？依存ゼロのPythonキットを3ステップで試す

小さなECショップを運営していると、問い合わせの流れはだいたい同じです。「標準配送は何日かかりますか？」「速達だとどうですか？」「未使用品の交換はできますか？」「注文 ORD-12345 の返金をお願いします」。質問自体は難しくありません。大変なのは繰り返しと、チャットボットが店舗の約束にない配送日数や返品ルールを勝手に作ってしまうリスクです。お客様がスクリーンショットを残せば、書いた覚えのないポリシーを抱えることになります。

ヘルプ文書を大規模モデルに渡すだけでは、この問題は自動的には解決しません。モデルは「3 to 5 business days」を別の表現に言い換えることがありますし、どの文を根拠にしたかも示してくれません。`ai-support-agent-kit` は、もっと狭くて監査しやすい道を取ります。Pythonの標準ライブラリだけでローカル実行し、自分の `.txt` / `.md` ヘルプ文書から根拠を検索して、事実文ごとに出典付きの返信案を作ります。根拠が足りない場合や、意図がセンシティブな場合、信頼度が低い場合は、無理に答えず、機械可読な理由を付けて人間に引き継ぎます。デフォルトのローカルモードではネットワーク通信を行わず、APIキーも不要で、ポリシーを捏造することもありません。

## 3ステップで動かす

ステップ1、リポジトリをクローンします。

```bash
git clone https://github.com/xx6708603-sys/ai-support-agent-kit.git
cd ai-support-agent-kit
```

ステップ2、同梱のデモを実行します。配送・返品・保証の3文書と7ターンの会話が入っています。

```bash
python3 examples/demo.py
```

ステップ3、結果を確認します。筆者がローカルで実行した冒頭の出力をそのまま引用します。

```text
Knowledge base: 3 documents, 3 chunks (incremental index, 72 terms)

Multi-turn conversation (session demo-1):

Q: How long does standard shipping take?
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days after your order ships. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
   confidence=0.261 intent=shipping intent_confidence=0.667 escalate=False category=shipping priority=normal

Q: What about express?
   resolved_query: long standard shipping take What about express?
```

注目点は2つあります。1つ目は、事実文の末尾に `[Source: shipping.md#0]` のような出典が付き、元のチャンクまで追跡できることです。2つ目は、2つ目の質問「What about express?」が単独では意味をなさないため、セッションメモリが前ターンのトピック語で展開してから検索していることです。展開後の `resolved_query` はすべての回答に付くので、挙動を監査できます。

## 中核機能：出典付きの下書き、複数ターン記憶、人間への引き継ぎキュー

自分の文書に向けるコードは数行です。以下のスニペットもローカルで実行済みです。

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

実際の出力です。

```text
Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. Standard shipping takes 3 to 5 business days. [Source: shipping.md#0] Express shipping takes 1 to 2 business days and costs $12. [Source: shipping.md#0]
confidence=0.255 intent=shipping escalate=False
resolved: long standard shipping take What about express?
```

検索は二系統の融合です。手書きのTF-IDFコサイン類似度とハッシュベクトルのコサイン類似度を組み合わせ、各結果に `score`、`tfidf_score`、`vector_score` が付きます。デフォルトの下書き生成はローカルテンプレートで、根拠文を選ぶだけなので、文書にない事実を構造的に書けません。ホスト型モデルで文体を整えたい場合は、自分のデプロイコードで `LLMProvider` プロトコルを実装してください。出典、AI開示、エスカレーションの層はそのまま働きます。

人間への引き継ぎキューが、このキットと単なるチャットデモの差です。デモのお客様が「This is terrible, I want a refund of $80 right now!」と書くと、エージェントは回答を止めて、4つの理由付きでエスカレーションします。

```text
Q: This is terrible, I want a refund of $80 right now!
A: Hello, I am an AI assistant. I can help with common questions, and I will connect you with a human agent when needed. I cannot confirm the answer to that from our help documents, so I am escalating this to a human agent who can help you directly.
   confidence=0.000 intent=refund intent_confidence=0.714 escalate=True category=refund priority=urgent
   reasons: refund_intent:refund, negative_sentiment:terrible, low_confidence:0.000, no_evidence
   handoff_ticket: 2
```

医療の質問「I have chest pain, what medication dosage should I take?」も、`medical_topic:chest pain` や `sensitive_intent:medical` といった理由で即座にエスカレーションされます。引き継がれた会話は、優先度ごとのSLA予算と待ち時間による加齢を持つキューに入ります。デモでは時計を400秒進めると、緊急の返金チケットが `sla=breached` になって先頭に来ます。担当者が `claim()` すれば二重回答は起きません。キューは重複排除、解決、差し戻し、JSONエクスポートにも対応しています。

文書の更新に全再インデックスは不要です。デモで配送ポリシーを「3 to 5」から「4 to 6」に変えると、出力は `update touched 1 chunk(s); corpus still 3 chunks` となり、次の回答は新しいポリシーを `[Source: shipping.md#3]` として引用します。増分インデックスは変更された文書のポスティングだけに触れ、JSONに永続化でき、ランダムな差分テストで全再構築と一致することが証明されています。チケット分類と分析も付いています。`'Urgent: my package tracking shows lost, order is $650' -> category=shipping priority=urgent` のような分類や、`total_interactions: 8`、`auto_resolution_rate: 0.5`、`escalation_rate: 0.5` というセッション統計が得られ、週次レポートの材料になります。

## ベンチマーク（ローカル実測）

実行コマンドは `python3 benchmarks/bench.py` です。環境は Python 3.12.3、x86_64 の共有マシンなので、数値は桁の目安として扱い、ご自分の環境で再実行してください。

| ベンチマーク | ローカル実測結果 |
| --- | --- |
| 5,000文書のインデックス | 0.864s（0.173 ms/doc） |
| 1,000クエリ（top_k=3） | 20.679 ms/query |
| 100文書の増分更新 | 0.059s（0.589 ms/doc） |
| 5,000文書の全再構築 | 2.153s（増分更新は36.6倍高速） |
| 引き継ぎキュー：1,000件の投入と取得 | 2.454 ms/ticket |

合成コーパスは語彙が小さく、ほぼ全文書がクエリ候補になるため、レイテンシにとっては最悪ケースです。実際のヘルプセンターは表現が分散するので候補集合は小さくなります。リポジトリには、メモリ、意図、引き継ぎキュー、増分インデックス、エンドツーエンド統合をカバーする195件の自動テストが含まれています。

## 導入前に知っておきたい落とし穴

1. 検索は語彙ベースで、意味ベースではありません。原文と共通の語彙がない言い換えは拾えないことがあります。文書に同義語の行を足す、よくある言い回しをFAQ本文に書く、あるいは `Retriever` インターフェースの後ろに埋め込み検索を差し込んでください。
2. 意図の信頼度はキーワードベースで、デフォルトの引き継ぎ閾値 0.45 はECサポートの言い回しに合わせて調整されています。業種や言語が変わる場合は、自分のログでキーワードと閾値を再調整してから本番に出してください。
3. ローカルテンプレートの下書きは根拠文をコピーするだけです。文体の書き換え、翻訳、文書をまたいだ推論はしません。表現を整えたい場合は `LLMProvider` を使い、根拠の範囲内に制約して出典を残してください。
4. チャンク分割は段落と長さベースで、表や複雑なMarkdownレイアウトはプレーンテキストとして扱われます。ポリシーの表は、取り込む前に平文の文に分解してください。
5. メモリと引き継ぎキューはプロセス内保持です。再起動をまたぐ永続化が必要なら `export()` / `to_dict()` で保存してください。また、各返信の冒頭にあるAIである旨の開示は削除しないでください。多くのプラットフォームや法域で必須です。

## まとめ

ヘルプ文書のフォルダがすでにあり、お客様との会話をベンダーのクラウドに送りたくないなら、このキットは納品の土台として使えます。取り込み、閾値調整、エスカレーション理由の確認、週次統計の出力まで、すべてローカルで完結します。リポジトリはこちらです：https://github.com/xx6708603-sys/ai-support-agent-kit 。出典付きで人間へ引き継げるAIワークフローを自分の文書とルールに合わせて整えたい場合は、Fiverrのプロフィール dishaodev に対応するAIカスタマーサポートのワークフローサービスがあります。
