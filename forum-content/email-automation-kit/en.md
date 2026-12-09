# How do you rehearse a bulk email campaign before sending a single real message?

Every small newsletter send has the same failure modes. The CSV list contains the same person twice, once as Ada@Example.com and once as ada+promo@example.com. Someone who unsubscribed last month is still on the list, and one spam complaint hurts your sender reputation. A template variable is misspelled, so a customer receives an email that literally says {{planet}}. Your provider allows a few messages per minute, but your script fires everything at once and gets throttled. None of these problems require a real send to discover. They only require a rehearsal.

email-automation-kit is a zero-dependency Python 3.11+ toolkit for exactly that rehearsal. It cleans recipient lists, merges per-recipient templates, runs a rate-limited simulated send queue, aggregates open and click events, and classifies bounces into a suppression list. It never sends real email. The simulated sender produces the same kind of log a real SMTP or API sender would, so you can run a whole campaign offline, read the log, fix the list and the template, and only then wire in a provider.

## Get running in 3 steps

Step 1: clone the repository.

```bash
git clone https://github.com/xx6708603-sys/email-automation-kit
cd email-automation-kit
```

Step 2: run the demo. There is nothing to install; the package uses only the standard library.

```bash
PYTHONPATH=src python3 examples/demo.py
```

Step 3: read the output. The demo walks a 6-row CSV list through five stages: recipient cleaning, mail merge, a rate-limited simulated queue, open/click analytics, and bounce suppression. Every output block below is copied verbatim from a local run.

## What it does

### 1. Recipient cleaning with an honest report

Cleaning normalizes addresses (case, +tag suffixes, Gmail dots), deduplicates, drops invalid formats, and filters unsubscribed addresses. The demo list contains a duplicate (ada+promo), one invalid address (not-an-email), and one unsubscribed address (cy@example.com):

```text
== 1. Recipient cleaning ==
total=6 invalid=1 duplicates_removed=1 unsubscribed_removed=1 kept=3
kept: Ada@Example.com, bo@example.com, di@example.com
```

Six rows in, three kept, and every removal is counted by reason. When someone asks why the list shrank, the report answers instead of you guessing.

### 2. Mail merge with conditional blocks

Templates support {{variable}} substitution and nested {{#if field}} blocks, so a VIP paragraph or a coupon block appears only for recipients who have that field. Missing variables follow one of four policies: error, keep, blank, or default.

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

The demo output shows one template producing three different emails:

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

Ada sees the VIP line and SAVE20, Bo sees only SAVE10, Di sees neither. The missing=keep line is the rehearsal doing its job: with the keep policy, a missing field would reach the customer as a raw {{planet}} placeholder. Catching that offline is the entire point.

### 3. A rate-limited simulated send queue

The queue schedules sends at a per-minute rate, supports pause and resume, retries failures, and logs every attempt with its simulated minute. The demo runs at 2 messages per minute, with di@example.com set to always fail and bo@example.com failing once before succeeding:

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

Set the rate to your provider limit and you can estimate how long a campaign takes and how much quota retries consume, before spending any real quota.

### 4. Open/click analytics and best send hour

Import send, open, and click events and the kit aggregates unique opens and clicks per campaign, then ranks send hours. Note that an open from ada+tag@example.com is credited to Ada, so unique opens are not inflated:

```text
== 4. Open/click analytics ==
evening-flash: sent=2 unique_opens=1 unique_clicks=0 open_rate=0.5 click_rate=0.0 click_to_open=0.0
weekly-picks: sent=3 unique_opens=2 unique_clicks=1 open_rate=0.6667 click_rate=0.3333 click_to_open=0.5
best_hour=9 ranking=[{'hour': 9, 'sent': 3, 'unique_opens': 2, 'open_rate': 0.6667}, {'hour': 20, 'sent': 2, 'unique_opens': 1, 'open_rate': 0.5}]
```

### 5. Bounce classification and suppression

After a real campaign, feed the provider bounce report back in. Bounces are classified as hard, soft, complaint, or unknown from the SMTP class and message hints. Hard bounces and complaints land on the suppression list automatically, and you export a clean next-send list:

```text
== 5. Bounce classification & suppression ==
counts: {'hard': 1, 'soft': 1, 'complaint': 1, 'unknown': 1}
suppressed: ['angry@example.com', 'di@example.com']
next send list: ['Ada@Example.com', 'bo@example.com']
```

There is also a CLI with render, clean, simulate, analytics, and bounce subcommands, which makes the kit easy to drop into a cron job or a small admin script.

## Benchmarks (measured locally)

The repository has no benchmarks directory, so these numbers come from local timing runs on one machine:

- Cleaning 10,000 recipients (CSV parse plus cleaning): 0.238s, kept=10000
- Rendering a template with a conditional block 10,000 times: 0.090s
- Full demo (examples/demo.py), three runs: 1.215s, 0.882s, 0.456s including interpreter startup
- Test suite: 57 tests, all passing in 0.063s, including seeded random cross-checks (300 random recipients against a brute-force dedup, 600 random events against a brute-force recount)

For lists in the thousands to tens of thousands, the rehearsal is fast enough to run before every send.

## Common pitfalls

1. It does not send real email. SimulatedSender is deterministic and offline. For production, implement the same send(job) interface with SMTP or a provider API, and add SPF, DKIM, DMARC, and unsubscribe-link handling yourself.
2. Email validation is format-only. There is no DNS or MX lookup and no mailbox probing, so a well-formed but dead address is only caught later by the bounce step.
3. Templates support variables and if-blocks only: no loops, no filters, no HTML escaping. Escape user data before putting it into HTML mail.
4. Best-send-hour analysis uses unique opens per send hour. It does not model time zones, weekday effects, or significance, so treat a 0.6667 open rate on three sends as a hint, not a conclusion.
5. Bounce classification uses the SMTP class plus message hints. Enhanced status codes such as 5.7.1 are matched on their leading class and hints, not a full enhanced-code table, so review provider-specific codes manually.

## Wrap-up

The code is at https://github.com/xx6708603-sys/email-automation-kit under the MIT license, and one command runs the full demo. If you would like list cleaning, merge templates, and send rehearsals wired into your own shop workflow, you can find custom automation services on the Fiverr profile dishaodev.
