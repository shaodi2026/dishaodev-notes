# 800 files in Downloads and afraid to touch them? Plan first with dry-run, roll back if anything looks wrong

Here is the situation I keep running into: a shared drive or Downloads folder with hundreds of files — quarterly reports, budget sheets, product photos, zip archives, and one mystery .xyz file nobody remembers saving. Manual cleanup has two failure modes. You move something to the wrong place and cannot find it again, or the same report exists in three copies and archiving just preserves the confusion. Finance and admin teams hit a third version monthly: rename invoices and contracts to a standard pattern like date_category_seq_originalname, by hand, all afternoon.

file-organizer-automation is a zero-dependency Python 3.11+ tool I built for exactly this: recursive scanning, rule-based classification, template batch renaming, duplicate detection, and archiving by year/month or category/year. Every move is written to a JSON journal and can be rolled back in one call. The default is dry-run — plan only, touch nothing — and you execute only after reviewing the plan. That default is the whole safety story.

## Get running in 3 steps

Step 1 — clone and run the demo. It builds 6 real files with fixed modification times in a temp directory and runs the full pipeline: dry-run plan, duplicate detection, execute with journal, rollback.

```bash
git clone https://github.com/xx6708603-sys/file-organizer-automation
cd file-organizer-automation
PYTHONPATH=src python3 examples/demo.py
```

Step 2 — read the output. This is the verbatim output from my run:

```text
== 1. dry-run plan (nothing moves) ==
classify: 产品照片.png -> 图片
classify: 备忘.xyz -> 其他
classify: 季度报告.pdf -> 文档
classify: 报告副本.pdf -> 文档
classify: 资料包.zip -> 压缩包
classify: 预算表.xlsx -> 表格
plan: inbox/产品照片.png -> archive/图片/2025/20251201_图片_001_产品照片.png
plan: inbox/备忘.xyz -> archive/其他/2024/20240615_其他_002_备忘.xyz
plan: inbox/季度报告.pdf -> archive/文档/2026/20260309_文档_003_季度报告.pdf
plan: inbox/报告副本.pdf -> archive/文档/2026/20260311_文档_004_报告副本.pdf
plan: inbox/资料包.zip -> archive/压缩包/2025/20251202_压缩包_005_资料包.zip
plan: inbox/预算表.xlsx -> archive/表格/2026/20260310_表格_006_预算表.xlsx
inbox files still present: 6

== 2. duplicate detection ==
duplicate group sha256=dcf81a5a7e4a... size=21 files=[季度报告.pdf, 报告副本.pdf]

== 3. execute with journal ==
executed moves: 6
archived: archive/其他/2024/20240615_其他_002_备忘.xyz
archived: archive/压缩包/2025/20251202_压缩包_005_资料包.zip
archived: archive/图片/2025/20251201_图片_001_产品照片.png
archived: archive/文档/2026/20260309_文档_003_季度报告.pdf
archived: archive/文档/2026/20260311_文档_004_报告副本.pdf
archived: archive/表格/2026/20260310_表格_006_预算表.xlsx
journal written: True

== 4. rollback ==
restored files: 6
back in inbox: 产品照片.png (18 bytes)
back in inbox: 备忘.xyz (9 bytes)
back in inbox: 季度报告.pdf (21 bytes)
back in inbox: 报告副本.pdf (21 bytes)
back in inbox: 资料包.zip (12 bytes)
back in inbox: 预算表.xlsx (17 bytes)
archive files remaining: 0
```

Two lines matter most: after the dry-run, "inbox files still present: 6" — nothing moved. After rollback, all 6 files are back and "archive files remaining: 0". (File and category names are Chinese in the demo data; the API is language-agnostic, and categories like 图片/文档/表格 mean images/documents/spreadsheets.)

Step 3 — point it at your own folders:

```python
from pathlib import Path
from file_organizer import organize_directory, rollback

# 1) Dry-run first: full plan, nothing moves (this is the default)
plan = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",          # category/year; also year_month etc.
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    dry_run=True,
)
for action in plan.plan:
    print(action.src, "->", action.dst)
for group in plan.duplicates:
    print("duplicate group:", group.sha256[:12], group.paths)

# 2) Happy with the plan? Execute and write the JSON journal
result = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    journal_path=Path("~/Archive/journal.json").expanduser(),
    dry_run=False,
)

# 3) Changed your mind? Roll back from the journal
rollback(Path("~/Archive/journal.json").expanduser())
```

## Core features

Classification rules match on extension, filename keywords, size range, and modification-time range, combined with AND; the first matching rule wins. Built-in categories cover documents, spreadsheets, presentations, images, archives, audio, video, code, and other. In the demo, the mystery .xyz file lands in "other" — unknown files are never dropped or forced into a wrong bucket. Custom rules let invoices beat generic documents:

```python
from file_organizer import ClassificationRule, Classifier

rules = [
    ClassificationRule(category="invoices", keywords=("invoice",)),
    ClassificationRule(category="large", min_size=10 * 1024 * 1024),
    ClassificationRule(category="documents", extensions=frozenset({"pdf", "docx"})),
]
classifier = Classifier(rules=rules)
```

Rename templates support {date}, {seq} (zero-padded), {name}/{stem}, {ext}, {category}, and {size}. Name collisions — against the plan or existing files on disk — get _1, _2 suffixes automatically; nothing is ever overwritten. Archive structures: year_month, category_year, category, and year_month_category. The demo uses category_year, which is why the quarterly report lands in archive/文档/2026/ (documents/2026).

Duplicate detection pre-filters by file size, then confirms with SHA-256. The demo's two identical 21-byte PDFs form one group (hash prefix dcf81a5a7e4a). The tool reports duplicates and wasted bytes but never deletes; which copy to keep is your call.

Execution has three hard guarantees: it refuses to overwrite existing files; if something fails mid-run, completed moves are still journaled so you can roll back; and rollback(journal) restores every file to its original path.

## Benchmarks (measured locally)

The repo has no benchmarks directory, so these are local measurements: the 6-file demo (full pipeline including rollback) runs in 0.472s wall time; a synthetic set of 1000 files across 5 extensions goes through the complete dry-run pipeline — scan, classify, SHA-256 dedup, plan generation — in 1.0834s, producing 1000 planned actions and 50 duplicate groups; the full test suite (53 tests) passes in 0.693s. Tests run against real temp filesystems and include randomized cross-checks: random file trees compared against an independent brute-force reference for classification and duplicate detection.

## Common pitfalls

1. Skipping the dry-run. Misclassifications and template typos are only visible in the plan output. Dry-run is the default; keep it that way until you have read the plan.
2. Dates come from modification time in UTC. Around New Year, the archive year can differ from local time by a day. Check January boundaries if that matters to you.
3. Hidden files are skipped by default. Any path segment starting with a dot is excluded; pass include_hidden=True explicitly if you really want them.
4. Do not run two organize jobs on the same directory concurrently. The journal is a local JSON file without locking; concurrent runs will step on each other.
5. Classification does not read content (except hashing for dedup). There is no OCR or semantic classification: a scanned invoice PDF is just a document by extension unless you add a filename keyword rule.

One workflow worth stealing: run the dry-run and save the plan plus duplicate report as your "diagnosis" artifact before touching anything. Show it to whoever owns the shared drive, get a yes on the category rules and naming template, then execute once and hand over the journal as the undo receipt. That sequence turns a scary bulk move into a reviewed, reversible operation — and it is exactly how I would run it for a client, because the plan is the contract and the journal is the proof.

## Wrap-up

Code: https://github.com/xx6708603-sys/file-organizer-automation — MIT, zero dependencies, runs straight from a clone. If you want a shared-drive cleanup or invoice/contract archiving flow built around your naming standard as a custom automation, you can find me on Fiverr as dishaodev; send me your folder rules and I will tell you how I would wire it up.
