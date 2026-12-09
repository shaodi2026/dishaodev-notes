# 6件の宛先リストから3つの落とし穴を先に見つける：依存ゼロのPythonでメール配信を本番前にリハーサルする

小さなお店の週次ニュースレターやキャンペーン告知で一番怖いのは、文面の出来ではなく、送信ボタンを押した後に問題が見つかることです。同じお客様が Ada@Example.com と ada+promo@example.com の2件で重複していたり、配信停止したはずの方がリストに残っていて苦情が来たり、テンプレートの変数名を間違えて {{planet}} のまま届いたり、配信事業者の分間上限を超えて一時的に止められたりします。こうした問題は、実際に送らなくても見つけられます。本番前に一度リハーサルすれば十分です。

email-automation-kit は、そのリハーサルのための依存ゼロの Python 3.11+ ツールキットです。宛先リストのクリーニング、宛先ごとの差し込み、レート制限付きの送信シミュレーション、開封・クリック集計、バウンスの分類と抑制リスト作成までをカバーします。実際のメールは一切送信しません。シミュレーション送信器が本物の SMTP や API 送信器と同じ形式のログを出すので、オフラインでキャンペーン全体を通し、ログを見てリストとテンプレートを直してから、配信事業者につなぐかどうかを決められます。

## 3ステップで動かす

ステップ1：リポジトリをクローンします。

```bash
git clone https://github.com/xx6708603-sys/email-automation-kit
cd email-automation-kit
```

ステップ2：デモを実行します。標準ライブラリのみを使うため、インストールは不要です。

```bash
PYTHONPATH=src python3 examples/demo.py
```

ステップ3：出力を見ます。デモでは6行のCSVリストを、宛先クリーニング、差し込み、レート制限付きシミュレーション、開封・クリック集計、バウンス抑制の5段階に通します。以下の出力はすべて手元の環境で実行した結果をそのまま載せています。

## 核心機能

### 1. 宛先クリーニング：重複・無効・配信停止を数で出す

クリーニングではアドレスの正規化（大文字小文字、+tag サフィックス、Gmail のドット）、重複排除、形式が無効なアドレスの除外、配信停止リストのフィルタを行い、理由ごとの件数をレポートします。デモのリストには重複（ada+promo）、無効な形式（not-an-email）、配信停止済み（cy@example.com）が含まれています。

```text
== 1. Recipient cleaning ==
total=6 invalid=1 duplicates_removed=1 unsubscribed_removed=1 kept=3
kept: Ada@Example.com, bo@example.com, di@example.com
```

6件入って3件残り、除外の理由がすべて数で分かります。後から「なぜ減ったのか」と聞かれても、推測ではなくレポートで答えられます。

### 2. 差し込み：変数と条件ブロック

テンプレートは {{変数}} の置換と、入れ子可能な {{#if フィールド}} 条件ブロックに対応しています。VIP向けの段落やクーポンの段落は、そのフィールドを持つ宛先にだけ表示されます。変数が欠けた場合のポリシーは error、keep、blank、default の4種類から選べます。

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

実行結果では、1つのテンプレートから3通りのメールが生まれます。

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

Ada には VIP の文と SAVE20、Bo には SAVE10 のみ、Di にはどちらも表示されません。missing=keep の行はリハーサルの価値そのものです。keep ポリシーでは欠けたフィールドが {{planet}} のままお客様に届いてしまいます。それをオフラインで見つけられることが大事です。

### 3. レート制限付き送信シミュレーション

キューは分間レートで送信をスケジュールし、一時停止と再開、失敗時のリトライ、各試行の分単位ログ記録に対応します。デモは毎分2通で、di@example.com は常に失敗、bo@example.com は1回失敗して2回目で成功する設定です。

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

レートを配信事業者の上限に合わせれば、キャンペーン全体にかかる時間とリトライが消費する枠を、本番の枠を使う前に見積もれます。

### 4. 開封・クリック集計と最適な送信時間

send、open、click イベントを取り込むと、キャンペーンごとのユニーク開封・ユニーククリックを集計し、送信時間帯のランキングを出します。ada+tag@example.com の開封は Ada 本人に寄せられるため、ユニーク開封数が水増しされません。

```text
== 4. Open/click analytics ==
evening-flash: sent=2 unique_opens=1 unique_clicks=0 open_rate=0.5 click_rate=0.0 click_to_open=0.0
weekly-picks: sent=3 unique_opens=2 unique_clicks=1 open_rate=0.6667 click_rate=0.3333 click_to_open=0.5
best_hour=9 ranking=[{'hour': 9, 'sent': 3, 'unique_opens': 2, 'open_rate': 0.6667}, {'hour': 20, 'sent': 2, 'unique_opens': 1, 'open_rate': 0.5}]
```

### 5. バウンス分類と抑制リスト

実際のキャンペーンの後は、配信事業者のバウンスレポートを取り込みます。SMTP のクラスとメッセージの手がかりから hard、soft、complaint、unknown に分類し、ハードバウンスと苦情は自動で抑制リストに入ります。次回送信用のきれいなリストもそのまま出せます。

```text
== 5. Bounce classification & suppression ==
counts: {'hard': 1, 'soft': 1, 'complaint': 1, 'unknown': 1}
suppressed: ['angry@example.com', 'di@example.com']
next send list: ['Ada@Example.com', 'bo@example.com']
```

CLI も用意されていて、render、clean、simulate、analytics、bounce のサブコマンドでファイルを直接処理できます。cron や小さな管理スクリプトに組み込みやすい形です。

## ベンチマーク（手元で実測）

リポジトリに benchmarks ディレクトリはないため、以下は手元の1台で計測した実測値です。

- 宛先10000件のクリーニング（CSV解析込み）：0.238秒、kept=10000
- 条件ブロック付きテンプレートの描画10000回：0.090秒
- デモ全体（examples/demo.py）3回実行：1.215秒、0.882秒、0.456秒（インタプリタ起動込み）
- テストスイート：57件すべて合格、0.063秒。ランダム照合（宛先300件を総当たりの重複排除と比較、イベント600件を総当たりの再集計と比較）も含まれます

数千から数万件規模のリストであれば、送信前に毎回リハーサルを回しても十分速いです。

## よくある落とし穴

1. 実際のメールは送りません。SimulatedSender は決定的でオフラインです。本番では同じ send(job) インターフェースで SMTP や配信事業者の API に差し替え、SPF、DKIM、DMARC、配信停止リンクの処理を自前で足す必要があります。
2. アドレス検証は形式のみです。DNS や MX の確認、メールボックスの存在確認はしません。形式は正しいが使われていないアドレスは、バウンスの段階で初めて分かります。
3. テンプレートは変数と if ブロックのみで、ループ、フィルタ、HTML エスケープはありません。HTML メールにユーザーデータを入れる前に自分でエスケープしてください。
4. 最適送信時間の分析は送信時間帯ごとのユニーク開封数だけを見ます。タイムゾーンや曜日の効果、有意性はモデル化していないので、3通中 0.6667 のような数字は結論ではなくヒントとして扱ってください。
5. バウンス分類は SMTP のクラスとメッセージの手がかりを使います。5.7.1 のような拡張ステータスコードは先頭のクラスと手がかりで判定し、拡張コード表は持っていないため、事業者固有のコードは目視確認をおすすめします。

## まとめ

コードは https://github.com/xx6708603-sys/email-automation-kit にあり、MIT ライセンスです。コマンド1つでデモ全体が動きます。リストのクリーニング、差し込みテンプレート、送信リハーサルを自店舗の運用に組み込みたい場合は、Fiverr のプロフィール dishaodev にカスタム自動化サービスの案内がありますので、そちらもご覧ください。
