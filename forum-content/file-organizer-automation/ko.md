# 다운로드 폴더에 파일 800개가 쌓여 손대기 겁나세요? dry-run으로 계획 먼저 보고, 이동 후에도 한 번에 롤백해요

자주 마주치는 상황부터 말씀드릴게요. 공유 드라이브나 다운로드 폴더에 수백 개 파일이 쌓여 있어요. 분기 보고서, 예산표, 제품 사진, zip 압축 파일, 그리고 누가 저장했는지 모르는 의문의 .xyz 파일까지요. 수작업 정리에는 두 가지 실패 패턴이 있어요. 잘못된 곳으로 옮겨서 다시 못 찾거나, 같은 보고서 사본이 세 개라 아카이브해도 혼란이 그대로 남는 경우예요. 재무·총무 팀은 세 번째 패턴도 매달 겪어요. 청구서와 계약서를 "날짜_분류_연번_원본명" 형식으로 손으로 바꾸느라 오후를 통째로 쓰는 일이죠.

file-organizer-automation은 이 문제를 위해 만든 의존성 없는 Python 3.11+ 도구예요. 재귀 스캔, 규칙 기반 분류, 템플릿 일괄 이름 변경, 중복 탐지, 연/월 또는 분류/연 아카이브를 다뤄요. 모든 이동은 JSON 저널에 기록되고 한 번의 호출로 롤백할 수 있어요. 기본값은 dry-run이에요. 계획만 보여주고 아무것도 건드리지 않으며, 확인한 뒤에야 실행해요. 이 기본값이 안전의 핵심이에요.

## 3단계로 실행하기

1단계: 클론해서 데모를 실행해요. 데모는 임시 디렉터리에 고정된 수정 시간을 가진 실제 파일 6개를 만들고, dry-run 계획 → 중복 탐지 → 저널 기록 실행 → 롤백까지 전체 과정을 돌려요.

```bash
git clone https://github.com/xx6708603-sys/file-organizer-automation
cd file-organizer-automation
PYTHONPATH=src python3 examples/demo.py
```

2단계: 출력을 확인해요. 실제로 실행한 출력 그대로예요.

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

중요한 건 두 줄이에요. dry-run 뒤에 "inbox files still present: 6"으로 아무것도 움직이지 않았다는 점, 롤백 뒤에 파일 6개가 전부 돌아오고 "archive files remaining: 0"이라는 점이에요. (파일명과 분류명이 중국어인 이유는 데모 데이터 때문이에요. API 자체는 언어와 무관하고, 图片/文档/表格는 이미지/문서/스프레드시트를 뜻해요.)

3단계: 내 폴더에 적용해요.

```python
from pathlib import Path
from file_organizer import organize_directory, rollback

# 1) 먼저 dry-run으로 계획을 봐요 (기본값은 아무것도 이동하지 않아요)
plan = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",          # 분류/연. year_month 등도 있어요
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    dry_run=True,
)
for action in plan.plan:
    print(action.src, "->", action.dst)
for group in plan.duplicates:
    print("중복 그룹:", group.sha256[:12], group.paths)

# 2) 계획을 확인했으면 실행하고 JSON 저널을 써요
result = organize_directory(
    source=Path("~/Downloads").expanduser(),
    target=Path("~/Archive").expanduser(),
    structure="category_year",
    rename_template="{date}_{category}_{seq}_{name}.{ext}",
    journal_path=Path("~/Archive/journal.json").expanduser(),
    dry_run=False,
)

# 3) 필요하면 저널로 롤백해요
rollback(Path("~/Archive/journal.json").expanduser())
```

## 핵심 기능 설명

분류 규칙은 확장자, 파일명 키워드, 크기 범위, 수정 시간 범위로 매칭해요. 여러 조건은 AND로 결합되고, 순서상 처음 매칭된 규칙이 적용돼요. 내장 분류는 문서, 스프레드시트, 프레젠테이션, 이미지, 압축, 오디오, 비디오, 코드, 기타예요. 데모에서 의문의 .xyz 파일은 "기타"로 들어가요. 모르는 파일은 버려지거나 잘못된 분류에 억지로 들어가지 않아요. 커스텀 규칙으로는 청구서를 일반 문서보다 우선할 수 있어요.

```python
from file_organizer import ClassificationRule, Classifier

rules = [
    ClassificationRule(category="청구서", keywords=("invoice",)),
    ClassificationRule(category="대용량", min_size=10 * 1024 * 1024),
    ClassificationRule(category="문서", extensions=frozenset({"pdf", "docx"})),
]
classifier = Classifier(rules=rules)
```

이름 변경 템플릿은 {date}, {seq}(0 패딩), {name}/{stem}, {ext}, {category}, {size}를 지원해요. 계획 내 파일이나 디스크의 기존 파일과 충돌하면 자동으로 _1, _2가 붙고 절대 덮어쓰지 않아요. 아카이브 구조는 year_month, category_year, category, year_month_category 네 가지예요. 데모는 category_year라 분기 보고서가 archive/文档/2026/으로 들어가요.

중복 탐지는 먼저 파일 크기로 사전 선별하고 SHA-256으로 확정해요. 데모의 동일한 21바이트 PDF 두 개가 한 그룹이 돼요(해시 접두사 dcf81a5a7e4a). 도구는 중복과 낭비 바이트를 보고만 하고 삭제하지 않아요. 어느 사본을 남길지는 사용자가 정해요.

실행 계층에는 세 가지 강한 보장이 있어요. 기존 파일 덮어쓰기를 거부하고, 중간에 실패해도 완료된 이동은 저널에 기록돼 롤백할 수 있으며, rollback(journal)이 모든 파일을 원래 경로로 되돌려요.

## 벤치마크 (로컬 실측)

저장소에 benchmarks 디렉터리가 없어서 아래 수치는 로컬 실측이에요. 파일 6개 데모(롤백 포함 전체 과정)는 실제 시간 0.472s, 확장자 5종으로 만든 파일 1000개의 dry-run 전체 과정(스캔, 분류, SHA-256 중복 탐지, 계획 생성)은 1.0834s에 계획 액션 1000개와 중복 그룹 50개를 만들었어요. 전체 테스트 53개는 0.693s에 모두 통과해요. 테스트는 실제 tempfile 파일시스템을 쓰고, 무작위 파일 트리를 독립적인 완전탐색 참조 구현과 대조하는 무작위 테스트도 포함해요.

## 자주 빠지는 함정

1. dry-run을 건너뛰고 바로 실행하기. 분류 오류와 템플릿 오타는 계획 출력에서만 미리 볼 수 있어요. 기본값이 dry-run이니 계획을 읽기 전까지 그대로 두세요.
2. 날짜는 수정 시간의 UTC 값이에요. 시간대를 넘으면 연도 경계가 현지 시간과 하루 차이 날 수 있어요. 연초 아카이브에서는 주의하세요.
3. 숨김 파일은 기본적으로 건너뛰어요. 경로 요소 중 하나라도 점으로 시작하면 제외돼요. 필요하면 include_hidden=True를 명시하세요.
4. 같은 디렉터리에서 정리 작업을 두 개 동시에 돌리지 마세요. 저널은 잠금 없는 로컬 JSON이라 동시 실행하면 서로 충돌해요.
5. 분류는 내용을 읽지 않아요(중복 탐지 해시 제외). OCR이나 의미 분류가 없어서 스캔한 청구서 PDF는 확장자만으로 문서에 들어가요. 분리하려면 파일명 키워드 규칙을 추가하세요.

## 마무리

코드는 여기 있어요: https://github.com/xx6708603-sys/file-organizer-automation (MIT, 의존성 없음, 클론해서 바로 실행 가능). 공유 드라이브 대정리나 청구서·계약서 일괄 아카이브를 회사 명명 규칙에 맞춘 맞춤 자동화로 만들고 싶으시면 Fiverr의 dishaodev로 연락 주세요. 폴더 규칙을 알려 주시면 구성 방법을 상의할 수 있어요.
