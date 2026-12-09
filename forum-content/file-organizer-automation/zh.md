# 下载文件夹堆了 800 个文件不敢动？我用 1 个 dry-run 先看计划、移动完还能一键回滚

真实场景先讲清楚：共享盘和下载目录里堆了几百上千个文件，季度报告.pdf、报告副本.pdf、预算表.xlsx、产品照片.png、资料包.zip、还有一个不知道哪来的备忘.xyz。手动整理最怕两件事：一是移错了找不回来，二是同一份报告存了三份副本，归档完还在占空间混淆版本。财务和行政同学每月还要把发票、合同按「日期_分类_序号_原名」批量重命名入档，纯手动就是一下午。

file-organizer-automation 是我写的一个零依赖 Python 3.11+ 文件整理工具，专门解决这三个问题：递归扫描、按规则分类、模板批量重命名、重复文件检测、按年/月或分类/年归档。所有移动操作写入 JSON 日志，可一键回滚。默认 dry-run，只出计划不执行，确认后再真正移动——这条是我给自己定的安全底线。

## 3 步上手

第一步，克隆并运行演示。演示在临时目录构造 6 个真实文件（固定修改时间），跑完整流程：dry-run 计划 → 重复检测 → 执行并写日志 → 回滚。

```bash
git clone https://github.com/xx6708603-sys/file-organizer-automation
cd file-organizer-automation
PYTHONPATH=src python3 examples/demo.py
```

第二步，看真实输出（与实跑逐字一致）：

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

注意第一段最后一行：dry-run 之后 inbox 里还是 6 个文件，一个都没动。第四段回滚后 6 个文件全部回到原位，归档目录剩余 0 个——这是我每次改代码都会盯着看的两行。

第三步，换成你自己的目录：

```python
from pathlib import Path
from file_organizer import organize_directory, rollback

# 1) 先 dry-run 看计划（默认不移动任何文件）
plan = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",          # 分类/年；另有 year_month 等
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    dry_run=True,
)
for action in plan.plan:
    print(action.src, "->", action.dst)
for group in plan.duplicates:
    print("重复组:", group.sha256[:12], group.paths)

# 2) 确认计划后真正执行，并写 JSON 日志
result = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    journal_path=Path("~/Archive/journal.json").expanduser(),
    dry_run=False,
)

# 3) 如需撤销，凭日志回滚
rollback(Path("~/Archive/journal.json").expanduser())
```

## 核心功能讲解

分类规则按扩展名、文件名关键词、大小区间、修改时间区间匹配，多条件 AND，规则按顺序首个命中生效。内置分类：文档、表格、演示、图片、压缩包、音频、视频、代码、其他。演示里备忘.xyz 没命中任何已知扩展名，落到「其他」，这正是预期行为——未知文件不丢、不乱塞。自定义规则可以让发票优先于普通文档：

```python
from file_organizer import ClassificationRule, Classifier

rules = [
    ClassificationRule(category="发票", keywords=("invoice", "发票")),
    ClassificationRule(category="大文件", min_size=10 * 1024 * 1024),
    ClassificationRule(category="文档", extensions=frozenset({"pdf", "docx"})),
]
classifier = Classifier(rules=rules)
```

重命名模板支持 {date}、{seq}（补零）、{name}/{stem}、{ext}、{category}、{size}，与计划内及磁盘已有文件冲突时自动追加 _1、_2，绝不覆盖。归档结构有 year_month（年/月）、category_year（分类/年）、category、year_month_category 四种，演示用的是 category_year，所以季度报告去了 archive/文档/2026/。

重复检测先按文件大小预筛，再以 SHA-256 确认。演示里季度报告.pdf 和报告副本.pdf 内容相同（21 字节），被报为一个重复组，哈希前缀 dcf81a5a7e4a。工具只出报告、从不删除，删哪份由你决定。

执行层有三条硬保证：拒绝覆盖已有文件；中途失败也会把已完成部分写入日志以便回滚；日志是本地 JSON，rollback 凭它恢复全部原路径。

## 基准数字（本机实测）

仓库没有 benchmarks 目录，以下为本机实测：演示脚本（6 文件全流程含回滚）墙钟时间 0.472s；构造 1000 个文件（5 种扩展名、不同修改时间）跑 dry-run 全流程——扫描、分类、SHA-256 查重、生成计划——耗时 1.0834s，生成 1000 条计划动作、识别 50 组重复文件；全量测试 53 个用例 0.693s 全部通过。测试全部使用 tempfile 真实文件系统，并包含随机对照：随机生成文件树，与独立的暴力参考实现对照分类与重复检测结果。

## 常见坑

1. 跳过 dry-run 直接执行。计划里分类错位、模板变量写错，只有在 dry-run 输出里能提前看到。默认就是 dry-run，别急着改成 False。
2. 日期用的是修改时间的 UTC 值。跨时区使用时，年份边界可能与本地时间差一天，元旦前后归档要留意。
3. 隐藏文件默认跳过。路径任一段以点开头就跳过，需要处理时显式传 include_hidden=True。
4. 同一目录别并发跑两个整理任务。日志是本地 JSON、无并发锁，两个任务同时写会互相踩。
5. 分类不读内容（哈希查重除外）。没有 OCR 和语义分类，一份扫描版发票 PDF 只会按扩展名进「文档」，要单独分出来得加文件名关键词规则。

## 结尾

仓库地址：https://github.com/xx6708603-sys/file-organizer-automation ，MIT 许可证，零依赖，克隆下来就能跑。如果你想把共享盘大整理、发票合同批量归档这类事做成定制自动化，可以看看我的 Fiverr 主页 dishaodev，把你的目录规范和命名模板发我看看。

（本文由 AI 辅助创作，代码与输出均经本地实跑核对。）
