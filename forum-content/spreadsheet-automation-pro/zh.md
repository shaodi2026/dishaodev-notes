# 每周手工对3张CSV要2小时？用0依赖Python把合并清洗公式重算压到3步

每周一处理销售导出，是很多运营和财务同学的固定苦活：系统 A 导出的表里金额是 `$1,200.50`，系统 B 里订单号列叫 `OID` 而不是 `order_id`，日期一会儿 `2026/01/02` 一会儿横杠格式，邮箱大小写混着空格，还有一两行重复数据和空金额。手工在 Excel 里复制粘贴、改格式、对公式，两个小时就没了。更怕的是改了某个源头数字，下游公式到底重算了哪几格、结果对不对，全靠肉眼检查；哪天两个表用重复键一拼，行数悄悄翻倍，报表就错得无声无息。

`spreadsheet-automation-pro` 把这套活做成一条零依赖的 Python 流水线：合并、清洗、校验、透视、出对比报告，再加上真正的单元格公式引擎——公式会被解析成依赖图，按拓扑顺序求值，改一格只重算下游受影响的格子，循环引用和除零这类错误以显式错误值呈现，不会让程序直接崩掉。只用 Python 3.11+ 标准库，不需要装 pandas，也不需要 openpyxl。

## 3 步上手

第一步，克隆仓库：

```bash
git clone https://github.com/xx6708603-sys/spreadsheet-automation-pro.git
cd spreadsheet-automation-pro
```

第二步，运行示例。它会自己生成两张脏销售表，跑完整条流水线，再演示公式、增量重算、循环检测和连接：

```bash
python3 examples/demo.py
```

第三步，看结果。笔者本机实跑的清洗段输出逐字如下。注意合并时第二张表的 `OID` 被映射成了 `order_id`，重复行被去重，空金额按策略填 0：

```text
=== Merge (left join, OID -> order_id) ===
Merged headers: ['order_id', 'region', 'amount', 'date', 'email', 'category', 'qty']
Merged rows: 3

=== Clean ===
Cleaned rows: 3
{'order_id': 1, 'region': 'North', 'amount': 1200.5, 'date': '2026-01-02', 'email': 'alice@example.com', 'category': 'Widgets', 'qty': 10}
{'order_id': 2, 'region': 'South', 'amount': 800.0, 'date': '2026-01-03', 'email': 'bob@example.com', 'category': 'Gadgets', 'qty': 5}
{'order_id': 3, 'region': 'North', 'amount': 0.0, 'date': '2026-01-04', 'email': 'carol@example.com', 'category': 'Widgets', 'qty': 2}

=== Validate ===
Violations: 0
Accepted: 3 Rejected: 0
```

`$1,200.50` 变成了浮点数 1200.5，`2026/01/02` 变成了 `2026-01-02`，` Alice@Example.COM ` 变成了小写的 `alice@example.com`。校验段用规则 DSL 查了非空、金额范围、邮箱格式和唯一性，0 违规；严格模式下违规行会被单独写进被拒文件并说明原因，而不是悄悄混进报表。

## 核心功能：公式依赖图、增量重算与防爆炸连接

清洗之后是公式引擎。示例把清洗出的金额和数量放进一张 `Sheet`，写上公式：

```text
=== Formulas: dependency graph + topological evaluation ===
C1 = '=A1*B1' -> 12005.0
C2 = '=A2*B2' -> 4000
C3 = '=A3*B3' -> 0
D1 = '=SUM(C1:C3)' -> 16005.0
D2 = '=IF(D1>10000,"big","small")' -> big
D3 = '=AVERAGE(A1:A3)' -> 666.8333333333334
dependencies of D1: ['C1', 'C2', 'C3']
dependents of A1: ['C1', 'D3']
```

支持的语法包括 `+ - * / % ^`、比较运算、单元格引用、区域 `A1:A5`，以及 `SUM`、`AVERAGE`、`MIN`、`MAX`、`COUNT`、`ROUND`、`IF`、`AND`、`OR` 等函数，`IF` 是惰性的，未走的分支不会被求值。求值是迭代式拓扑排序，一万格的依赖链也不会撞上递归上限。

增量重算是我最喜欢的一块。改一格，它只重算下游，并把重算名单交回来，你能审计它到底动了哪些格子：

```text
=== Incremental recalculation ===
set A3=250 -> recomputed ['C3', 'D1', 'D2', 'D3'] (count=4)
C3=500 D1=16505.0 D2=big D3=750.1666666666666
set B2=6 -> recomputed ['C2', 'D1', 'D2'] (count=3)
D1=17305.0 (full recalculation would recompute 6 cells)
```

自己写代码时同样简单，笔者实跑过这一段：

```python
from spreadsheet_automation_pro import Sheet

s = Sheet()
s.set_many({"A1": 1200.5, "A2": 800, "B1": "=SUM(A1:A2)", "B2": '=IF(B1>1000,"big","small")'})
print(s.get("B1"), s.get("B2"), sorted(s.dependencies("B1")))
r = s.set("A2", 900)
print(r.recomputed, r.changed, s.get("B1"))
```

输出是 `2000.5 big ['A1', 'A2']`，改完 A2 后是 `['B1', 'B2'] ['B1'] 2100.5`：B2 被重算了但值没变，所以 `changed` 里只有 B1，这个区分在做变更审计时很实用。

错误处理走 Excel 式的错误值路线，不抛异常中断：

```text
=== Cycle detection + error values ===
cycles: [['E1', 'F1', 'E1']]
E1 -> #CYCLE! (E1 -> F1 -> E1)
G1 (=1/0) -> #DIV/0!
G2 (=Z9+1) -> #REF!
```

循环引用会给出完整环路 `E1 -> F1 -> E1`，修好源头后下游格子会自动算回来。连接方面，v2 的 `join_tables` 支持 inner、left、right、full 四种连接、多列键、两侧键名不同、键归一化（去空格、大小写折叠、数值比较），同名列自动加后缀。示例里全连接的结果带统计：`stats: matched=2 left_only=1 right_only=1 output=4`。最关键的是防爆炸护栏：重复键可能把行数乘爆时，它在建行之前就拦下并报出出事的键——`blocked: key ('1',) would expand to 400 rows (20 left x 20 right), limit is 100`。pandas 的 `merge` 在这种场景通常是默默把行数乘出来，这里则把事故挡在发生之前。

流水线其余部分也都齐了：透视表（示例里 `{'region': 'North', 'amount_sum': 1200.5}`）、清洗前后对比报告（每步影响行数、类型变化、空值率、样本差异）、校验规则 DSL、定时任务生成（cron 表达式、Windows 任务计划 XML、JSON 任务文件）和一整套 CLI。CSV 里的公式也能直接算：`python3 -m spreadsheet_automation_pro.cli sheet grid.csv -o computed.csv`，发现循环或错误时退出码非零，可以卡在流水线门口。

落地时建议先从一条最痛的周度流水线开始，不要一上来把所有报表都迁过来。具体做法是：把现有手工步骤拆成合并、清洗、校验、透视四段，每段先用示例里的配置跑通，再逐段换成自己的列名和规则；校验规则先写三条最值钱的，例如订单号非空、金额不为负、邮箱带 @，跑一周看被拒行里有没有误杀，再往上加跨字段规则。对比报告要留着，它记录每步影响了几行、哪列类型变了、空值率怎么动的，交付给同事或客户时这就是可核对的凭证，比口头说“洗干净了”可信得多。定时方面，`schedule` 能生成 cron 表达式和 JSON 任务文件，`run-task` 按任务文件执行，配上系统自带的定时器就能每周自动跑，跑完看一眼被拒行数和透视汇总对不对即可。公式列则建议先在 `Sheet` 里用小样本验算，确认依赖关系和错误值符合预期，再把整列公式写进 CSV 网格批量计算。

## 基准数字（本机实测）

运行命令：`python3 benchmarks/bench.py`。环境为本机 Python 3.12.3、x86_64，多次运行取中位数；共享机器有波动，请以自己机器复跑为准：

| 基准 | 本机实测结果 |
| --- | --- |
| 公式链 10,000 格（构建加求值） | 608.72 ms |
| 连接 5,000 × 5,000 行（inner，唯一键） | 83.70 ms |
| 全量重算 10,000 格链 | 91.84 ms（9,999 格） |
| 尾部增量编辑 A9999 | 0.01 ms（只重算 1 格），比全量快 7745.3 倍 |
| 头部增量编辑 A1 | 91.60 ms（重算 9,997 格） |

仓库有 149 个测试全部通过，包括把公式求值和 Python `eval` 随机对照、连接和朴素嵌套循环参照实现对照、增量重算和全量重算在随机图上对照这类随机预言机测试，增量结果等于全量结果不是口号，是被测出来的。

## 常见坑

1. 这是 CSV 优先的工具，不直接读 `.xlsx`。Excel 或 Google Sheets 里先另存为 CSV 再跑流水线；好处是核心永远零依赖，任何能跑 Python 3.11+ 的机器都能直接用。
2. 数据全在内存里处理，百万行级别的大导出要先切分。它定位是周度、月度业务导出，不是流式大数据引擎。
3. 公式覆盖是 Excel 的一个子集：没有数组公式、没有外部工作簿引用、文本函数只到字面量和比较，区域上限 200,000 格。超出子集的公式先在源头改写成等价的简单式。
4. `merge` 和 `join` 不是一回事。`merge` 是 v1 的键对齐合并，每个键只出一行、表内先到先得；`join` 是真关系连接，重复键会展开成多行。需要防行数爆炸时用 `join`，它的护栏会提前报错。
5. 细节口径要注意：未设置单元格被公式引用默认给 `#REF!`，想要 Excel 式的按 0 处理就用 `Sheet(empty_as_zero=True)`；`None` 键永远不匹配（SQL 式语义）；日期解析覆盖常见格式，冷门格式要先预归一化。

## 结尾

如果你的每周例行工作就是把几张导出表拼起来、洗干净、算几列公式再出汇总，这套流水线配好一次就能每周确定性重跑，还附带清洗前后对比报告当交付凭证。仓库地址：https://github.com/xx6708603-sys/spreadsheet-automation-pro 。如果你想把表格自动化按自己的文件形状和校验规则定制成一条长期流水线，或者正在找人帮忙做这类表格自动化，也可以看看 Fiverr 主页 dishaodev 的服务页，里面有对应的数据清洗服务。

本文由 AI 辅助创作，代码与输出均经本机实跑核对。
