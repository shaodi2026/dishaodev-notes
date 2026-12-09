# Command your AI assistant from WeChat: 169,543 msg/s long-polling and 413 passing tests in a zero-dependency Python bridge

Your assistant lives on your desktop. You are on a train. You want it to clean a CSV, check a balance, set a reminder — and the only way in is to sit down at a terminal. WeChat is already in your hand, opened dozens of times a day, but your assistant cannot hear you there. The gap is not intelligence. It is reach.

wechat-muse-bridge puts your Muse personal assistant inside WeChat. It speaks Tencent's official ClawBot / iLink Bot protocol: scan a QR code to authorize, then message the bot in WeChat and it works — sending and receiving messages, proactive pushes, office automation, content generation, everyday helper tasks, all in one zero-dependency pure-Python tool. The core bridge is MIT-licensed and free forever; Pro features come with a 60-day free trial. All 413 tests pass, including randomized differential tests. Every number below was measured on my machine against the mock server bundled in the repo; anything marked mock does not reflect real WeChat gateway latency.

## 3 steps to your first run

Step 1 — scan to log in (the terminal shows a QR code; confirm with WeChat):

```bash
wechat-muse-bridge login
```

Step 2 — bind the owner, then send the bot its first message in WeChat to complete binding:

```bash
wechat-muse-bridge bind
```

Step 3 — start the daemon (all command routes on by default; `--echo` is demo mode, `--llm` uses an OpenAI-compatible endpoint):

```bash
wechat-muse-bridge poll
```

You can see it work without touching real WeChat first. This local mock demo output is verbatim from an actual run:

```bash
PYTHONPATH=src python3 -m wechat_muse_bridge.cli --data-dir /tmp/wmb-demo demo
```

```text
[demo] qrcode_id: qr-mock-1
[demo] 登录成功 account_id=mock-bot-1
[demo] 机器人回复 -> owner-wx: 绑定成功！我是你的 Muse 助理，在微信里直接发消息就能指挥我干活。
[demo] 机器人回复 -> owner-wx: 收到：你好
帮我记一下
明天下午三点开会
[demo] owner=owner-wx pending=['stranger-wx']
[demo] stats={'received': 4, 'replied': 2, 'denied': 1, 'errors': 0}
State: trial
Tier: personal
Scenario: personal
Pro enabled: True
trial: 59 days left
个人版: CNY 10/月 或 CNY 99 买断
商家版: CNY 299 买断（商用授权+客服模板）
企业版: USD 999 买断（多实例+部署支持）
```

Note `stranger-wx`: an unknown sender lands in the pending list and gets no reply. That is the default-deny whitelist doing its job.

## Core features

### The bridge itself: QR login, messaging, whitelist, durable queue

QR-code login, long-poll message intake, text send/receive, media upload (AES-128-ECB end to end), proactive push via cached context tokens, a disk-backed queue, burst merging, and health checks — all in the free tier. The whitelist denies by default: with `allow_from` empty, only the first sender inside the binding window becomes Owner; unknown senders are recorded as pending and never answered, and approval can only be issued from the main chat side (`approve <user>`). The queue delivers at-least-once with deduplication, so a crashed process restarts without losing or double-processing messages. Burst merging folds rapid-fire messages into one before the assistant sees them, instead of replying "got it" five times. The `bot_token` lives in a local `session.json` with 0600 permissions, and the audit log records metadata only — never tokens, never message plaintext.

### Office automation: send a file in WeChat, get the result back

CSV/Excel cleaning and dedup, invoice reconciliation (mixed Chinese/English layouts, duplicate flagging), meeting notes turned into action items, salary estimation, data pivoting, PDF text summaries — these are the Pro features. The interaction is deliberately plain: send the bot a file in WeChat, or send one instruction, and the finished result is pushed back to you. The cleaning throughput is measured below. Generative features (image generation and editing, AI summaries, speech) run through pluggable providers — a Muse hook or any OpenAI-compatible endpoint. With no provider configured, the tool says so plainly and degrades; it never fakes a generation.

### Creation and daily life: pure-Python GIFs, copywriting, bookkeeping, call cards

Animated GIFs are encoded in pure Python (animated text, countdowns, Ken Burns) with no imaging library involved. There are four copywriting styles, three tiers of romantic lines, and multi-turn chat memory. The daily helper covers bookkeeping with monthly summaries, memos and reminders, translation, a calculator, exchange rates, weather, birthday reminders, and a daily briefing. The phone call card is a `tel:` link you tap to dial — WeChat does not expose automatic voice/video calling, and the tool does not claim otherwise; that boundary is stated, not hidden. Bookkeeping, memos, translation, calculator, and call cards are free; proactive briefing pushes are Pro.

### Privacy guard and the enterprise tier

The privacy guard (Pro, from the personal tier up) automatically masks amounts, ID numbers, phone numbers, and bank card numbers in briefings and logs (full display can be switched on), offers an anti-peek mode where briefings show summaries instead of raw text, and alerts you when a message is recalled. The enterprise tier adds an encrypted data vault (passphrase-derived key via PBKDF2, AES-encrypted at rest), an account balance dashboard, money-opportunity briefings, keyword-based lead alerts, website-build and promotion tickets, site data briefings, and weekly reports. The privacy lines are hard-coded: only data you voluntarily import is processed, nobody else's data is scraped, no bank passwords are stored, no auto-login scraping happens, and opportunity briefings never promise returns.

## Benchmarks (local mock measurements)

Measured on my machine against the bundled mock iLink server; these numbers do not represent real WeChat gateway latency. Reproduce with `PYTHONPATH=src python3 benchmarks/bench.py`:

```text
wechat-muse-bridge benchmarks (local mock measurements / 本地 mock 实测)
- mock long-poll throughput: 169,543 msg/s
- burst merge 1000 msgs: 1.5 ms
- queue crash recovery (5000 msgs): 40.0 ms
- AES-128-ECB encrypt throughput: 162 KiB/s
- text GIF encode: 12.4 ms (2669 bytes)
- CSV clean throughput: 507,440 rows/s (dupes removed: 5000)
- router dispatch latency: 0.02 ms/msg
- watermark inpaint 320x240 (70x32 region): 83.7 ms
```

How to read these: 169,543 msg/s is a ceiling-style figure against the mock — on the real gateway, pacing is set by the server's long-poll hold (up to about 35 seconds), so what this number proves is that local processing is never the bottleneck. Merging a 1,000-message burst takes 1.5 ms. Recovering a queue with 5,000 pending messages after a crash takes 40.0 ms. AES at 162 KiB/s is the honest speed of a pure-Python implementation, and media uploads ride that path, so large files will be slow — that is the stated price of zero dependencies. A text GIF encodes in 12.4 ms (2,669 bytes). CSV cleaning runs at 507,440 rows/s (5,000 duplicates removed in that batch). Router dispatch is 0.02 ms per message, effectively free. The flip side of zero dependencies is that AES, GIF encoding, PNG decoding, and RSA verification are all hand-written here — which is exactly what the 413 tests, randomized differential tests included, are for.

## Free vs Pro: three tiers

The core bridge — QR login, text messaging, whitelist, basic daemon, basic chat, blocking, bookkeeping and memos, translation and calculator, call cards — is MIT-licensed, free forever, never locked, and data export is never locked either. Pro features trial free for 60 days from first binding: reminders at days 50, 55, and 59, then a 7-day grace period (Pro still works, daily reminders), after which only Pro locks and core chat keeps running.

| Tier | Price | Includes |
|---|---|---|
| Personal | ¥10/month or ¥99 one-time | Single bot, personal use, all Pro features including privacy guard |
| Business | ¥299 one-time | Commercial license, expanded multi-sender whitelist, customer-service templates, priority updates |
| Enterprise | $999 one-time | Multiple bot instances, encrypted vault, account manager, opportunity intel, website/promotion tickets, deployment help, priority response |

The logic of the split: the personal core stays free, and the business and enterprise tiers pay for commercial licensing and support. You pick your scenario at install (personal/business/enterprise, defaulting to personal, never forced). Usage prompts are disclosed up front: over 500 messages in a day, over 20 senders, or enabling multiple bots triggers a suggestion to upgrade — within the personal tier, basic features are prompted, never blocked. Activation is offline: `wechat-muse-bridge license activate <key>` verifies an RSA-signed license with no network call, and `license status` shows trial time and subscription state. The trial clock carries an HMAC integrity check and behaves conservatively if the system clock moves backwards; reinstalling resets the trial — a known boundary, stated rather than hidden.

## Prerequisites and boundaries (read before you start)

1. Prerequisites: WeChat 8.0.70+ and an account with ClawBot rolled out to it. Accounts without the rollout will fail the QR scan — that is a platform-side limit, not a tool bug. If a QR code expires, just run `login` again.
2. Real-gateway verification is still pending. This version is fully tested against the local mock server. The points a real QR-login session still needs to verify are built as configurable endpoints with explicit errors: the QR endpoint path and field names, the getupdates cursor field, the sendmessage media item structure, and the CDN upload method returned by getuploadurl. Verification only needs you to scan and send the first binding message; the tool does the rest — but until you have run that yourself, do not read "all mock tests pass" as "verified on the real gateway."
3. Private chats are the focus; group capability is limited by the iLink platform. The tool only handles friend requests initiated by the other side — no bulk friend-adding, no marketing blasts.
4. It cannot place WeChat voice calls automatically; the platform does not allow it. You get `tel:` call cards and scheduled call reminders instead. Salary figures are estimates, not tax filings. Chinese text in GIFs degrades to outlined blocks (the dot-matrix font covers ASCII, digits, punctuation, and a heart).
5. No public IP needed: getupdates is long-polling, so it runs fine locally. A forgotten vault passphrase cannot be recovered (it only derives the local key); vault data can be wiped and rebuilt without affecting anything else. All data stays in the local data directory — nothing is uploaded to third parties.

## Get it

Source: https://github.com/xx6708603-sys/wechat-muse-bridge — core under MIT, Python 3.11+, zero dependencies (standard library only). Run the tests with `PYTHONPATH=src python3 -m unittest discover -s tests` (413 tests). If you want an office-automation pipeline reachable from WeChat, or this bridge adapted to your own command set, my Fiverr profile is dishaodev.

This article was written with AI assistance; the code and outputs were verified by running them locally (real WeChat gateway verification points are marked in the text).
