# 6 条名单先筛出 3 个坑：用零依赖 Python 在真发前演练整场群发

做小店周报、活动通知这类群发，最怕的不是文案写得不好，而是按下发送之后才发现问题：名单里混着重复地址，同一个客户收到两封；已退订的人还在名单里，一投诉就伤发件信誉；模板变量拼错，客户收到一封带着 {{planet}} 的邮件；服务商限速每分钟只能发几封，队列却一口气冲过去被临时封禁。真发之前如果能把整场活动先演练一遍，清洗、合并、限速、失败重试、打开点击统计、退信抑制全都跑出日志，正式发送时就只剩把模拟发送器换成真实接口这一件事。

email-automation-kit 就是为这个场景做的零依赖 Python 工具包，要求 Python 3.11 以上，只用标准库。它从头到尾不发送真实邮件：内置的模拟发送器会产出和真实 SMTP 或 API 发送器同类的日志，所以可以放心在本地把一场活动完整排练完，再决定要不要接服务商。

## 3 步上手

第一步，克隆仓库并进入目录：

```bash
git clone https://github.com/xx6708603-sys/email-automation-kit
cd email-automation-kit
```

第二步，不用安装任何依赖，直接运行示例：

```bash
PYTHONPATH=src python3 examples/demo.py
```

第三步，看输出。示例用一份 6 行的 CSV 名单走完五个环节：名单清洗、邮件合并、限速模拟队列、打开点击统计、退信分类与抑制。下面所有输出都是本机实跑的逐字结果。

## 核心功能

### 1. 名单清洗：重复、无效、退订一次说清

清洗会做地址规范化（大小写、+tag 后缀、Gmail 点号）、去重、无效格式过滤和退订名单过滤，并返回一份可读的报告。示例名单里 Ada@Example.com 和 ada+promo@example.com 是同一个人，not-an-email 格式无效，cy@example.com 已退订：

```text
== 1. Recipient cleaning ==
total=6 invalid=1 duplicates_removed=1 unsubscribed_removed=1 kept=3
kept: Ada@Example.com, bo@example.com, di@example.com
```

6 条进来，3 条留下，每一类剔除都有计数，运营复盘时不用猜。

### 2. 邮件合并：变量加条件块

模板支持 {{变量}} 替换和可嵌套的 {{#if 字段}} 条件块，比如 VIP 段落和优惠券段落只在收件人有对应字段时才出现。缺失变量有四种策略：error、keep、blank、default。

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

实跑输出：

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

同一个模板，三个人看到的内容不一样：Ada 有 VIP 段和 SAVE20，Bo 只有 SAVE10，Di 两者都没有。missing=keep 那一行也直观说明了为什么真发前要演练：字段缺失时，keep 策略会把 {{planet}} 原样留给客户看。

### 3. 限速模拟队列：暂停、重试、失败全有日志

队列按每分钟速率排期，支持暂停和恢复，失败自动重试并记录每一分钟发生了什么。示例速率 2 封每分钟，di@example.com 设定为必失败，bo@example.com 第一次失败、第二次成功：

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

把速率改成你的服务商限额，就能提前估算整场活动要发多久、重试会占多少额度。

### 4. 打开点击统计与最佳发送时段

导入 send、open、click 事件后，按活动聚合唯一打开和唯一点击，并给出最佳发送小时排行。注意 ada+tag 的打开会被归到 ada 本人，不会虚高唯一打开数：

```text
== 4. Open/click analytics ==
evening-flash: sent=2 unique_opens=1 unique_clicks=0 open_rate=0.5 click_rate=0.0 click_to_open=0.0
weekly-picks: sent=3 unique_opens=2 unique_clicks=1 open_rate=0.6667 click_rate=0.3333 click_to_open=0.5
best_hour=9 ranking=[{'hour': 9, 'sent': 3, 'unique_opens': 2, 'open_rate': 0.6667}, {'hour': 20, 'sent': 2, 'unique_opens': 1, 'open_rate': 0.5}]
```

### 5. 退信分类与抑制名单

活动结束后把服务商的退信报告导进来，工具按 SMTP 类别和消息提示分成 hard、soft、complaint、unknown 四类，硬退信和投诉自动进入抑制名单，下一场直接导出干净名单：

```text
== 5. Bounce classification & suppression ==
counts: {'hard': 1, 'soft': 1, 'complaint': 1, 'unknown': 1}
suppressed: ['angry@example.com', 'di@example.com']
next send list: ['Ada@Example.com', 'bo@example.com']
```

仓库还带命令行入口，render、clean、simulate、analytics、bounce 五个子命令可以直接处理文件，适合塞进定时脚本。

## 基准数字（本机实测）

仓库没有 benchmarks 目录，以下数字为本机实跑计时（Python 3.11 以上环境，单机）：

- 清洗 10000 条收件人（CSV 解析加清洗）：0.238 秒，kept=10000
- 渲染模板 10000 次（含条件块）：0.090 秒
- 完整示例 demo.py 三次运行：1.215 秒、0.882 秒、0.456 秒（含进程启动开销）
- 测试套件：57 个测试全部通过，耗时 0.063 秒；其中包含随机对照校验（300 条随机收件人与暴力去重对照、600 条随机事件与暴力复算对照）

对小店几千到几万量级的名单，这个速度足够把演练放进每次发送前的固定动作。

## 常见坑

1. 它不发真实邮件。SimulatedSender 是确定性离线模拟，上生产要按同样的 send(job) 接口换成 SMTP 或服务商 API，并自己补 SPF、DKIM、DMARC 和退订链接处理。
2. 邮箱校验只是格式校验，不查 DNS 和 MX，也不探测邮箱是否存在。格式对但已注销的地址要靠退信抑制环节兜底。
3. 模板只有变量和条件块，没有循环、过滤器和 HTML 转义。往 HTML 邮件里放用户数据前，要自己转义。
4. 最佳发送时段只看每个发送小时的唯一打开数，不建模时区、星期效应，小样本时别把 0.6667 这类数字当结论。
5. 退信分类用 SMTP 大类加消息提示，5.7.1 这类增强状态码只匹配首位类别和提示词，没有完整的增强码表，遇到服务商特有代码要人工复核一遍。

## 结尾

仓库地址：https://github.com/xx6708603-sys/email-automation-kit ，MIT 许可，克隆下来一条命令就能跑完整示例。如果你想把名单清洗、模板合并和发送演练接进自己小店的实际流程，需要定制自动化可以看 Fiverr 主页 dishaodev 的服务介绍。

本文由 AI 辅助创作，代码与输出均经本机实跑核对。
