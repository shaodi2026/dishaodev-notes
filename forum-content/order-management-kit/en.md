# 7 orders, 3 hidden problems: how do small shops catch order errors before the warehouse does?

For a small e-commerce shop, selling is rarely the hard part. Order wrangling is. Taobao, JD, Pinduoduo, and Douyin each export their own file with their own status vocabulary. The warehouse needs picking lists grouped by carrier and warehouse. Operations needs to catch unpaid orders aging past a threshold and addresses missing a phone number. Finance needs to know whether each order total actually matches its line items. Doing this by hand in spreadsheets means a missed row becomes a missed shipment, and one wrong status edit can ship an unpaid order or count a refunded order as revenue.

order-management-kit is a zero-dependency Python 3.11+ toolkit that turns order handling into five deterministic jobs: CSV/JSON import, a status state machine, shipping list generation, anomaly detection, and statistics reporting. Amounts are stored as integer cents to avoid float errors. Every status transition writes an audit log entry. An illegal transition raises an error and leaves the order untouched. It fits multi-channel order consolidation, the middle layer before warehouse picking, and a daily operations sweep.

## Get running in 3 steps

Step 1: clone the repository.

```bash
git clone https://github.com/xx6708603-sys/order-management-kit
cd order-management-kit
```

Step 2: run the demo. There is nothing to install; only the standard library is used.

```bash
PYTHONPATH=src python3 examples/demo.py
```

Step 3: read the output. The demo imports 7 orders, runs status transitions, generates shipping lists, flags anomalies, and prints a statistics report. Every output block below is copied verbatim from a local run.

## What it does

### 1. A state machine that refuses illegal moves

The transition rules are fixed: pending payment to pending shipment, pending payment to cancelled, pending shipment to shipped, pending shipment / shipped / completed to refunding, and refunding to refunded. Refunded and cancelled are terminal states. In the demo, trying to ship an unpaid order is rejected on the spot, while legal transitions each write an audit entry with time, actor, and reason:

```text
导入订单: 7 单

== 状态流转 ==
非法流转被拒绝: order 202612090004: illegal transition 待付款 -> 已发货; allowed: 已取消, 待发货
审计: 2026-12-09T18:00:00+00:00 202612090001 待付款->待发货 by payment-gateway (买家付款)
审计: 2026-12-09T18:00:00+00:00 202612090005 已发货->已完成 by buyer (确认收货)
审计: 2026-12-09T18:00:00+00:00 202612090006 已完成->退款中 by buyer (七天无理由)
审计: 2026-12-09T18:00:00+00:00 202612090006 退款中->已退款 by finance (退款到账)
```

The API names transitions by action, so callers never assemble status strings by hand:

```python
from order_management import (
    OrderManager, OrderStatus, load_orders,
    generate_picking_lists, detect_anomalies, summarize, format_report,
)

manager = OrderManager(load_orders("orders.csv"))
manager.pay("202612090001", actor="payment-gateway", reason="买家付款")
manager.ship("202612090001", actor="warehouse")
for entry in manager.audit_log:
    print(entry)
```

### 2. Shipping lists grouped by warehouse and carrier

Only orders in pending-shipment status enter the shipping lists. Lists are grouped by (warehouse, carrier), each group carries an SKU pick summary, and every order gets label data with recipient, full address, and total quantity, ready to feed a label-printing tool or a carrier API:

```text
== 发货清单 ==
拣货单 仓库=WH-A 快递=SF 订单数=3 总件数=8
  SKU汇总: SKU001x3, SKU002x5
  订单: 202612090001, 202612090003, 202612090007
  面单 202612090001 -> 张三 浙江省杭州市西湖区文三路100号2幢 共3件
  面单 202612090003 -> 王五 浙江省宁波市鄞州区钱湖北路66号 共1件
  面单 202612090007 -> 周九 浙江省温州市鹿城区人民路12号 共4件
拣货单 仓库=WH-B 快递=YTO 订单数=1 总件数=1
  SKU汇总: SKU003x1
  订单: 202612090002
  面单 202612090002 -> 李四 广东省深圳市南山区科技园路8号3栋 共1件
```

The warehouse picks by the SKU summary and splits parcels by the label rows. No manual per-carrier spreadsheet surgery.

### 3. Anomaly detection: 7 rules in one sweep

Detection covers unpaid timeout, missing address, incomplete address, negative amount, zero amount, order total not matching line items, and duplicate order numbers. The 7 demo orders produce 3 findings:

```text
== 异常订单 ==
202612090004 [ADDRESS_MISSING] 地址缺失：recipient_phone, address_detail
202612090004 [OVERDUE_UNPAID] 超时未付款：已等待 70.0 小时（阈值 24 小时）
202612090007 [AMOUNT_MISMATCH] 金额异常：订单金额 12000 分与明细合计 4200 分不符
异常合计: 3 条
```

Each finding carries the order id, a rule code, and a readable message. Run it once a day and operations gets a ready-made exception list.

### 4. Statistics with the definitions written down

The report aggregates order counts and amounts by status, date, and channel, plus refund rate, average order value, and overdue warnings. The definitions are fixed in code: net amount and average order value exclude cancelled and refunded orders; refund rate is (refunding + refunded) / total orders; grouped amounts are gross. The demo result:

```text
== 统计报表 ==
订单总数: 7
订单总金额(分): 93940
净金额(分): 88040
有效订单数: 6
平均客单价(分): 14673.33
退款订单数: 1
退款率: 0.1429
按状态:
  待付款(PENDING_PAYMENT): 1 单, 8800 分
  待发货(PENDING_SHIPMENT): 4 单, 59340 分
  已发货(SHIPPED): 0 单, 0 分
  已完成(COMPLETED): 1 单, 19900 分
  退款中(REFUND_PENDING): 0 单, 0 分
  已退款(REFUNDED): 1 单, 5900 分
  已取消(CANCELLED): 0 单, 0 分
按日期:
  2026-12-05: 1 单, 5900 分
  2026-12-06: 1 单, 8800 分
  2026-12-07: 1 单, 29900 分
  2026-12-08: 1 单, 19900 分
  2026-12-09: 3 单, 29440 分
按渠道:
  douyin: 1 单, 19900 分
  jd: 2 单, 35800 分
  pdd: 2 单, 16590 分
  taobao: 2 单, 21650 分
超时未发货预警: 202612090002
超时未付款预警: 202612090004
```

The import format matches how shops actually export: one order per CSV row, status accepted as either the enum name PENDING_SHIPMENT or the Chinese label, amounts given in yuan and converted to cents internally, and items written like SKU001:2:59.00:保温杯. A malformed row raises an error naming the line number instead of silently dropping the order. JSON import and export mirror the Order.to_dict() structure for exchange with other systems.

## Benchmarks (measured locally)

The repository has no benchmarks directory, so these numbers come from local timing runs with 10,000 synthetic orders on one machine:

- Parsing a 10,000-order CSV: 0.895s
- Anomaly detection over 10,000 orders: 0.105s
- Statistics summary over 10,000 orders: 0.036s
- Shipping list generation over 10,000 orders: 0.167s
- Full demo (examples/demo.py), three runs: 0.498s, 0.501s, 0.691s including interpreter startup
- Test suite: 52 tests, all passing in 0.310s, including randomized cross-checks where random order sets are compared item by item against an independent brute-force reference for statistics and anomaly results

For a shop handling up to tens of thousands of orders a day, the sweep and the report fit comfortably into a daily scheduled job.

## Common pitfalls

1. In-memory model. OrderManager keeps orders in process memory with no database persistence. At larger volumes, shard or persist orders yourself, then call the stateless shipping, anomaly, and stats modules.
2. Address checks are rule-based only: required fields, detail length, phone digit count. There is no real address database or carrier reachability check, so a wrong-but-complete address passes the rules layer.
3. Amount comparison checks the declared order total against the line-item sum. It does not split discounts, shipping fees, or taxes. If a shop export includes shipping, fold it into the line items before import or adjust the comparison, otherwise AMOUNT_MISMATCH will fire falsely.
4. Label data is structured fields only. There is no carrier label template rendering and no electronic waybill API call; the printing step is yours to connect.
5. Time comparisons expect timezone-aware datetimes used consistently. Imported ISO strings should carry a timezone offset, or overdue judgments will drift.

## Wrap-up

The code is at https://github.com/xx6708603-sys/order-management-kit under the MIT license, and one command runs the full import-to-report flow. If you want shop order pulling, automatic transitions, picking lists, and daily exception sweeps connected into one automation pipeline, you can find custom automation services on the Fiverr profile dishaodev.
