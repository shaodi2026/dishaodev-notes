# Can you validate 50,000 dirty rows in 0.38 seconds — and point at the exact broken row?

Every data pipeline has this moment: an upstream CSV lands, and buried inside are empty emails, an age of 150, a duplicated primary key, a city written as ` HangZhou ` with spaces and capitals, and one row where start is greater than end. Once that file reaches the warehouse, reports stop adding up, and finding the offending row takes an afternoon.

data-quality-checker is a zero-dependency Python library I built for exactly that gate. Declare rules in code or YAML, get a 0–100 quality score with every problem located by row, field, rule, and actual value. It can re-validate only the rows that changed, and diff quality between two runs as a Markdown trend report. All output below is verbatim from `PYTHONPATH=src python3 examples/demo.py` on my machine.

## 3 steps to your first score

```bash
git clone https://github.com/xx6708603-sys/data-quality-checker.git
cd data-quality-checker
PYTHONPATH=src python3 examples/demo.py
```

The demo ships 5 deliberately dirty customer rows. Real output:

```text
=== Single dataset check ===
Source: customers
Rows: 5
Quality score: 79.64 (grade C)
Dimension scores:
  completeness: 80.00 (1 issues / 5 checks)
  consistency: 80.00 (2 issues / 10 checks)
  uniqueness: 80.00 (1 issues / 5 checks)
  validity: 78.57 (3 issues / 14 checks)
Issues: 7
  row 2 | city | format:city | consistency | actual=' HangZhou ' | city=' HangZhou ' should be 'hangzhou' (trimmed lowercase city)
  row 2 | email | not_null:email | completeness | actual='' | email is missing
  row 3 | age | range:age | validity | actual='150' | age=150.0 is above maximum 120
  row 3 | id | unique:id | uniqueness | actual='2' | duplicate key ('2',), first seen at row 2
  row 3 | start+end | le:start<=end | consistency | actual=('9', '5') | start must be <= end
  row 4 | email | regex:email | validity | actual='not-an-email' | email='not-an-email' does not match [^@\s]+@[^@\s]+\.[^@\s]+
  row 4 | status | enum:status | validity | actual='unknown' | status='unknown' not in ['active', 'closed', 'pending']
```

Five rows, seven problems, each pinned to a row. Scoring covers four dimensions — completeness, uniqueness, consistency, validity — each `100 * (1 - issues / checks)`, combined with weights (defaults 0.30 / 0.25 / 0.20 / 0.25) into grades A ≥ 95, B ≥ 85, C ≥ 70, D ≥ 50, F below 50.

## Core features

### Rules in code or YAML — identical results

In code, the demo builds its checker like this:

```python
def build_checker() -> QualityChecker:
    return QualityChecker([
        NotNullRule("email"),
        UniqueRule("id"),
        RangeRule("age", 0, 120),
        EnumRule("status", ["active", "pending", "closed"]),
        RegexRule("email", r"[^@\s]+@[^@\s]+\.[^@\s]+"),
        FormatRule("city", strip_lower, "trimmed lowercase city"),
        numeric_le("start", "end"),
    ])
```

The same rule set as a YAML-style file (`examples/rules.yaml`), parsed by a hand-written standard-library parser — no PyYAML needed:

```yaml
rules:
  - type: not_null        # completeness
    field: email
  - type: unique          # uniqueness
    field: id
  - type: range           # validity
    field: age
    min: 0
    max: 120
  - type: enum            # validity
    field: status
    allowed: [active, pending, closed]
  - type: regex           # validity
    field: email
    pattern: "[^@\\s]+@[^@\\s]+\\.[^@\\s]+"
  - type: format          # consistency
    field: city
    normalizer: strip_lower
    description: trimmed lowercase city
  - type: cross_field     # consistency
    relation: le
    left: start
    right: end
```

The demo proves both forms agree:

```text
=== Declarative rules from examples/rules.yaml ===
Rules loaded from DSL: 7
Code-built score: 79.64 | DSL score: 79.64
Identical issue lists: True
```

Anything outside the supported YAML subset (flow mappings, block scalars, tab indentation, duplicate keys) raises `DSLError` with the exact line number instead of being silently misread.

### Fix suggestions you can actually run

Every rule maps to a repair strategy, and deterministic helpers (`dedupe`, `fill_missing`, `normalize_field`, `clamp_range`) apply them:

```text
=== Fix suggestions ===
[map_to_allowed] enum:status on status (1 issues): Map near-miss status values to the allowed set via a lookup table; send unmapped values back to the source system.
[normalize_format] format:city on city (1 issues): Rewrite city to its canonical form (trim, case-fold, ISO dates) before loading downstream.
[fill_missing] not_null:email on email (1 issues): Fill missing email with the column mode (categorical) or median (numeric), or a documented default; flag imputed rows.
[clamp_or_quarantine] range:age on age (1 issues): Quarantine out-of-range age rows for source review; clamp only when the business rule allows it, never silently.
[dedupe_keep_first] unique:id on id (1 issues): Drop later duplicates of id, keep the first occurrence; log dropped row numbers for audit.
```

Apply and re-check:

```text
=== Apply fixes and re-check ===
Rows after dedupe: 4
Score before fixes: 79.64 (grade C)
Score after fixes: 93.33 (grade B)
Remaining issues: 3
```

79.64 (C) becomes 93.33 (B), with 3 issues honestly remaining. Helpers never guess business meaning — clamping and filling are strategies you opt into.

### Incremental re-validation

Feeds arrive daily; re-checking everything is wasteful. `snapshot()` records a SHA-256 fingerprint per row. `check_incremental()` re-evaluates only new or changed rows (uniqueness, the one global rule, is rescanned) and classifies issues as new, fixed, or unchanged. The merged report is identical to a full check — randomized oracle tests prove it on mutated datasets:

```text
=== Incremental check ===
Incremental check: customers-v2 (base: customers-v1)
Rows: 4 unchanged, 1 changed, 1 new, 0 removed
Rows rechecked: 2 (uniqueness scanned 6 rows)
Issues: 4 new, 2 fixed, 5 unchanged
Quality score: 84.17 (grade C)
New issues:
  row 6 | age | range:age | actual='999' | age=999.0 is above maximum 120
  row 6 | city | format:city | actual='BJ' | city='BJ' should be 'bj' (trimmed lowercase city)
  row 6 | email | regex:email | actual='bad-email' | email='bad-email' does not match [^@\s]+@[^@\s]+\.[^@\s]+
  row 6 | status | enum:status | actual='new' | status='new' not in ['active', 'closed', 'pending']
Fixed issues:
  row 2 | city | format:city | was actual=' HangZhou ' | city=' HangZhou ' should be 'hangzhou' (trimmed lowercase city)
  row 2 | email | not_null:email | was actual='' | email is missing
```

If the rule set changed since the snapshot, the incremental check refuses and asks for a fresh full snapshot rather than guessing.

### Trend reports and batch checks

`compare_reports(before, after)` renders a Markdown trend — the before/after proof clients actually read:

```text
# Data quality trend: customers -> customers-fixed

Score: 79.64 (grade C) -> 93.33 (grade B) (+13.69)
Rows: 5 -> 4 | Issues: 7 -> 3 (-4)

## Dimension scores

| Dimension | Score before | Score after | Delta | Issues before | Issues after |
|---|---|---|---|---|---|
| completeness | 80.00 | 100.00 | +20.00 | 1 | 0 |
| consistency | 80.00 | 87.50 | +7.50 | 2 | 1 |
| uniqueness | 80.00 | 100.00 | +20.00 | 1 | 0 |
| validity | 78.57 | 83.33 | +4.76 | 3 | 2 |
```

And `check_directory()` ranks a whole folder of vendor CSVs by score:

```text
=== Batch CSV check ===
Batch: 2 files, 5 rows, 7 issues
Average quality score: 79.80 (grade C)
  customers_a.csv: score 71.88 (grade C), 5 issues / 3 rows
  customers_b.csv: score 91.67 (grade B), 2 issues / 2 rows
```

## Benchmarks (measured locally)

`PYTHONPATH=src python3 benchmarks/bench.py` uses 50,000 seeded dirty rows. Fresh numbers from my machine (Python 3.12.3):

```text
Dataset: 50000 dirty rows (generated in 0.52s)
Full check:        0.384s  (130,335 rows/s, 7961 issues, score 97.63)
Snapshot (full + fingerprints): 1.696s
Incremental check: 0.355s  (600 of 50100 rows rechecked, 16 new issues, 35 fixed)
Incremental speedup vs full check of updated data: 1.6x
Incremental result verified identical to full check: yes

Heavy rule set (16 rules):
Full check:        0.510s  (98,318 rows/s)
Incremental check: 0.292s  (600 of 50100 rows rechecked)
Incremental speedup: 1.7x
Incremental result verified identical to full check: yes
```

Full checks run around 130k rows/s. The incremental floor is the fingerprint pass plus the uniqueness rescan, so the advantage grows with rule cost and shrinks toward 1× for trivial rules — stated plainly rather than hidden. The suite has 163 tests, including four randomized oracle families (engine vs brute force, DSL vs hand-written rules, incremental vs full, trend deltas vs naive recomputation).

## Where this fits

Great Expectations, Soda, and pandera are excellent full-featured frameworks with expectation suites, SQL pushdown, and connector ecosystems. This library deliberately takes the opposite niche: one small standard-library package that drops into a script, a cron job, an agent tool, or a client deliverable without a dependency tree. The output is score-first and fix-oriented, which suits before/after cleaning audits and regression gates like "fail the load below grade B". Typical uses: pre-load validation before a CSV enters a warehouse or CRM, auditing a client's spreadsheet export before quoting a cleaning job (the scored report makes the problem concrete), ranking vendor deliveries at intake, and nightly incremental checks on recurring feeds where only new and fixed issues get reported. There is no SQL pushdown, no connectors, and no statistical profiling — if you need warehouse-scale expectation management, use the big frameworks; if you need a dependable checker inside a Python process, this is the smaller tool.

## Common pitfalls

1. CSV values are strings — quote enum values in YAML. Scalars keep their types, so write `allowed: ["1", "2"]` when your data arrives as strings, or `"1"` will never match `1`.
2. Incremental identity is positional. Inserting a row mid-file marks every following row as changed: conservative and always correct, but append-mostly feeds get the full benefit.
3. Normalize number formats first. Range and numeric cross-field checks parse with `float()`; thousands separators must be stripped beforehand. Unparseable values become issues, never crashes.
4. Chunk very large files. Processing is in-memory; multi-GB inputs should be chunked by the caller. Non-CSV data works too — convert to `list[dict]` rows.
5. Do not apply fixes blindly. Clamping and filling change data meaning; apply them only where the business rule allows, and flag imputed rows for audit.

## Get it

Source: https://github.com/xx6708603-sys/data-quality-checker — MIT, pure standard-library Python 3.11+, no pandas and no YAML library required. Gating a load on "grade B or better" is the workflow I use in client data-cleaning work; if you have messy CSVs that need to become analysis-ready, or want a quality gate in your pipeline, my Fiverr profile is dishaodev.
