# Why Does Your Weekly CSV Cleanup Take 2 Hours? Merge, Clean, and Recalculate Formulas in 3 Steps with Zero Dependencies

Monday-morning sales exports have a special talent for wasting your time. System A writes amounts as `$1,200.50`. System B calls the order key `OID` instead of `order_id`. Dates arrive as `2026/01/02`, emails mix cases and stray spaces, and somewhere in the middle there is a duplicated row and a missing amount. You copy, paste, reformat, and eyeball formulas for two hours. Worse, when you fix one source number, you have no auditable answer to "which downstream cells changed, and are they right?" And if two tables share duplicate keys, a careless join quietly multiplies rows until the report is wrong without any error message.

`spreadsheet-automation-pro` turns that chore into a zero-dependency Python pipeline: merge, clean, validate, pivot, and emit a before/after comparison report — plus a real cell-formula engine. Formulas are parsed into a dependency graph and evaluated in topological order. Editing one cell recomputes only its downstream dependents, and cycles or division by zero become explicit error values instead of crashes. It runs on the Python 3.11+ standard library only: no pandas, no openpyxl, nothing to install.

## 3 steps to run it

Step 1, clone the repo:

```bash
git clone https://github.com/xx6708603-sys/spreadsheet-automation-pro.git
cd spreadsheet-automation-pro
```

Step 2, run the demo. It generates two dirty sales CSVs, runs the full pipeline, then demonstrates formulas, incremental recalculation, cycle detection, joins, and the explosion guard:

```bash
python3 examples/demo.py
```

Step 3, read the output. Here is the cleaning section from my local run, verbatim. Note how `OID` is mapped to `order_id`, the duplicate row disappears, and the missing amount is filled with 0 under the configured strategy:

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

`$1,200.50` became the float 1200.5, `2026/01/02` became `2026-01-02`, and ` Alice@Example.COM ` became `alice@example.com`. Validation checks non-empty keys, amount ranges, email shape, and uniqueness through a small rule DSL. In strict mode, violating rows go to a rejected-rows file with reasons instead of silently reaching your report.

## Core features: a formula dependency graph, incremental recalculation, and a join that refuses to explode

After cleaning, the demo loads the amounts and quantities into a `Sheet` and writes formulas:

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

Supported syntax includes `+ - * / % ^`, comparisons, cell references, ranges like `A1:A5`, and functions such as `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `ROUND`, `IF`, `AND`, and `OR`. `IF` is lazy: the untaken branch is never evaluated. Evaluation is iterative and topological, so a 10,000-cell dependency chain evaluates without recursion limits.

Incremental recalculation is the feature I would steal first. Edit a cell and the engine recomputes only the affected downstream cells, then hands you the list so the work is auditable:

```text
=== Incremental recalculation ===
set A3=250 -> recomputed ['C3', 'D1', 'D2', 'D3'] (count=4)
C3=500 D1=16505.0 D2=big D3=750.1666666666666
set B2=6 -> recomputed ['C2', 'D1', 'D2'] (count=3)
D1=17305.0 (full recalculation would recompute 6 cells)
```

The API is equally direct. I ran this snippet locally:

```python
from spreadsheet_automation_pro import Sheet

s = Sheet()
s.set_many({"A1": 1200.5, "A2": 800, "B1": "=SUM(A1:A2)", "B2": '=IF(B1>1000,"big","small")'})
print(s.get("B1"), s.get("B2"), sorted(s.dependencies("B1")))
r = s.set("A2", 900)
print(r.recomputed, r.changed, s.get("B1"))
```

Output: `2000.5 big ['A1', 'A2']`, then after the edit `['B1', 'B2'] ['B1'] 2100.5`. B2 was recomputed but stayed "big", so only B1 appears in `changed` — a small distinction that matters when you audit what an edit actually altered.

Errors are values, not exceptions:

```text
=== Cycle detection + error values ===
cycles: [['E1', 'F1', 'E1']]
E1 -> #CYCLE! (E1 -> F1 -> E1)
G1 (=1/0) -> #DIV/0!
G2 (=Z9+1) -> #REF!
```

A cycle reports its full path, `E1 -> F1 -> E1`, and fixing the cause recalculates downstream cells back to normal values. On the join side, `join_tables` supports inner, left, right, and full joins, multi-column keys, different key names per side, key normalization (strip, case-fold, numeric), and conflict suffixes. The demo's full join ends with `stats: matched=2 left_only=1 right_only=1 output=4`. The guard I care about most fires before any rows are built: `blocked: key ('1',) would expand to 400 rows (20 left x 20 right), limit is 100`. A pandas `merge` would happily produce those 400 rows; this join names the offending key and both group sizes instead.

The rest of the pipeline is complete too: pivot tables (the demo prints `{'region': 'North', 'amount_sum': 1200.5}`), a before/after comparison report with per-step impact, type changes, and null rates, the validation DSL, scheduling helpers (cron expressions, Windows Task Scheduler XML, JSON task files), and a full CLI. Formulas inside a CSV grid can be computed directly with `python3 -m spreadsheet_automation_pro.cli sheet grid.csv -o computed.csv`, which exits non-zero when it finds cycles or errors, so it can gate a pipeline.

## Benchmarks (measured locally)

Command: `python3 benchmarks/bench.py`. Environment: Python 3.12.3 on x86_64, median of repeated runs, on a shared machine — rerun it on your hardware for your numbers:

| Benchmark | Local result |
| --- | --- |
| Formula chain, 10,000 cells (build + evaluate) | 608.72 ms |
| Join 5,000 x 5,000 rows (inner, unique keys) | 83.70 ms |
| Full recalculation, 10,000-cell chain | 91.84 ms (9,999 cells) |
| Incremental edit at A9999 (tail) | 0.01 ms (1 cell) — 7745.3x faster than full |
| Incremental edit at A1 (head) | 91.60 ms (9,997 cells) |

The repo ships 149 passing tests, including randomized oracle tests: formula evaluation against Python `eval` on generated expressions, joins against a naive nested-loop reference, incremental versus full recalculation on random DAGs, and cycle detection against naive DFS. "Incremental equals full" is tested, not asserted.

## Pitfalls to know before you rely on it

1. It is CSV-first by design. Native `.xlsx` reading is out of scope for the core; use Save As → CSV in Excel or Google Sheets first. The payoff is a core that runs anywhere Python 3.11+ runs.
2. Processing is in-memory. Exports with millions of rows should be split before processing; this targets recurring weekly and monthly business exports, not streaming big data.
3. Formula coverage is a deliberate subset of Excel: no array formulas, no external workbook references, text handling limited to literals and comparisons, ranges capped at 200,000 cells. Rewrite out-of-subset formulas into equivalent simple ones at the source.
4. `merge` and `join` are different tools. `merge` is the v1 key-aligned combiner (one output row per key, first occurrence wins). `join` is a true relational join where duplicate keys expand. Use `join` when you want the explosion guard.
5. Mind the semantics: referencing an unset cell yields `#REF!` unless you opt into `Sheet(empty_as_zero=True)`; `None` keys never match, SQL-style; date parsing covers common formats, and exotic ones need pre-normalization.

## Wrapping up

If your recurring work is "join a few exports, clean them, compute a few formula columns, summarize," you can configure this pipeline once and rerun it deterministically every period, with the comparison report as proof of work. The repo is at https://github.com/xx6708603-sys/spreadsheet-automation-pro . If you would like spreadsheet automation shaped around your own file layouts and validation rules, the Fiverr profile dishaodev lists a matching data-cleaning service.
