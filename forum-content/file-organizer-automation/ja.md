# ダウンロードフォルダに 800 ファイル溜まって触れない？まず dry-run で計画を見て、移動後も一発でロールバック

よくある状況から始めます。共有ドライブやダウンロードフォルダに数百のファイルが溜まっています。四半期報告書、予算表、製品写真、zip アーカイブ、そして誰が保存したか分からない謎の .xyz ファイル。手作業の整理には 2 つの失敗パターンがあります。間違った場所へ移動して見つからなくなることと、同じ報告書のコピーが 3 つあってアーカイブしても混乱が残ることです。経理や総務では 3 つ目のパターンもあります。請求書や契約書を「日付_カテゴリ_連番_元名」の形式に毎月手作業でリネームして半日潰れることです。

file-organizer-automation は、この問題のために作った依存ゼロの Python 3.11+ ツールです。再帰スキャン、ルールベース分類、テンプレート一括リネーム、重複検出、年月／カテゴリ・年でのアーカイブを扱います。すべての移動は JSON ジャーナルに記録され、1 回の呼び出しでロールバックできます。デフォルトは dry-run です。計画だけ出して何も触らず、確認してから実行します。このデフォルトが安全性の要です。

## 3 ステップで動かす

ステップ 1：クローンしてデモを実行します。デモは一時ディレクトリに固定の更新時刻を持つ実ファイル 6 個を作り、dry-run 計画 → 重複検出 → ジャーナル付き実行 → ロールバックの全工程を回します。

```bash
git clone https://github.com/xx6708603-sys/file-organizer-automation
cd file-organizer-automation
PYTHONPATH=src python3 examples/demo.py
```

ステップ 2：出力を見ます。実際に実行した出力そのままです。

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

大事なのは 2 行です。dry-run の後に「inbox files still present: 6」で何も動いていないこと、ロールバックの後に 6 ファイル全てが戻り「archive files remaining: 0」であることです。（ファイル名とカテゴリ名が中国語なのはデモデータのためです。API 自体は言語に依存せず、图片／文档／表格 は画像／ドキュメント／表計算を意味します。）

ステップ 3：自分のフォルダに向けます。

```python
from pathlib import Path
from file_organizer import organize_directory, rollback

# 1) まず dry-run で計画を見る（デフォルトは何も移動しません）
plan = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",          # カテゴリ/年。他に year_month など
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    dry_run=True,
)
for action in plan.plan:
    print(action.src, "->", action.dst)
for group in plan.duplicates:
    print("重複グループ:", group.sha256[:12], group.paths)

# 2) 計画を確認したら実行し、JSON ジャーナルを書く
result = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    journal_path=Path("~/Archive/journal.json").expanduser(),
    dry_run=False,
)

# 3) 必要ならジャーナルでロールバック
rollback(Path("~/Archive/journal.json").expanduser())
```

## 核心機能の解説

分類ルールは拡張子、ファイル名キーワード、サイズ範囲、更新時刻範囲でマッチします。複数条件は AND で、順序の最初にマッチしたルールが有効です。組み込みカテゴリはドキュメント、表計算、プレゼン、画像、アーカイブ、音声、動画、コード、その他です。デモでは謎の .xyz ファイルが「その他」に入ります。未知のファイルは捨てられたり、間違ったカテゴリに押し込まれたりしません。カスタムルールでは請求書を一般ドキュメントより優先できます。

```python
from file_organizer import ClassificationRule, Classifier

rules = [
    ClassificationRule(category="請求書", keywords=("invoice",)),
    ClassificationRule(category="大ファイル", min_size=10 * 1024 * 1024),
    ClassificationRule(category="ドキュメント", extensions=frozenset({"pdf", "docx"})),
]
classifier = Classifier(rules=rules)
```

リネームテンプレートは {date}、{seq}（ゼロ埋め）、{name}/{stem}、{ext}、{category}、{size} をサポートします。計画内や既存ファイルとの衝突には自動で _1、_2 が付き、上書きは決してしません。アーカイブ構造は year_month、category_year、category、year_month_category の 4 種です。デモは category_year なので、四半期報告書は archive/文档/2026/ に入ります。

重複検出はまずファイルサイズで事前選別し、SHA-256 で確定します。デモの同一内容 21 バイトの PDF 2 個が 1 グループになります（ハッシュ接頭辞 dcf81a5a7e4a）。ツールは重複と無駄なバイト数を報告するだけで、削除はしません。どれを残すかは利用者が決めます。

実行層には 3 つの硬い保証があります。既存ファイルの上書きを拒否すること、途中で失敗しても完了分はジャーナルに書かれてロールバックできること、rollback(journal) が全ファイルを元のパスに戻すことです。

## ベンチマーク（本機実測）

リポジトリに benchmarks ディレクトリはないため、以下は本機での実測値です。6 ファイルのデモ（ロールバック含む全工程）は実時間 0.472s、5 種の拡張子で作った 1000 ファイルの dry-run 全工程（スキャン、分類、SHA-256 重複検出、計画生成）は 1.0834s で、計画アクション 1000 件と重複グループ 50 件を生成しました。全テスト 53 件は 0.693s で全て通過します。テストは実際の tempfile ファイルシステムを使い、ランダムなファイルツリーを独立した総当たり参照実装と照合するランダムテストも含みます。

## よくある落とし穴

1. dry-run を飛ばして直接実行する。分類ミスやテンプレートのタイプミスは計画出力でしか事前に見えません。デフォルトが dry-run なので、計画を読むまでそのままにしてください。
2. 日付は更新時刻の UTC 値です。タイムゾーンを跨ぐと年の境界が現地時間と 1 日ずれることがあります。年始のアーカイブでは注意してください。
3. 隠しファイルはデフォルトでスキップされます。パスのいずれかの要素がドットで始まると除外されます。必要なら include_hidden=True を明示してください。
4. 同じディレクトリで整理ジョブを 2 つ並行実行しないでください。ジャーナルはロックなしのローカル JSON なので、並行実行は競合します。
5. 分類は内容を読みません（重複検出のハッシュを除く）。OCR や意味分類はないので、スキャンした請求書 PDF は拡張子だけでドキュメントに入ります。分けたい場合はファイル名キーワードのルールを追加してください。

## まとめ

コードはこちらです：https://github.com/xx6708603-sys/file-organizer-automation （MIT、依存ゼロ、クローンしてすぐ実行可能）。共有ドライブの大整理や請求書・契約書の一括アーカイブを自社の命名規則に合わせたカスタム自動化にしたい場合は、Fiverr の dishaodev からお声がけください。フォルダ規則を教えていただければ、組み立て方をご相談できます。
