# 팀 협업 가이드 · Contributing

One task per branch. Start from the latest `main`, publish your version, and open a pull request. Merge only the selected changes after at least one independent approval. Keep real CVs, credentials and private documents off all branches.

## 처음 참여할 때

같은 저장소에 브랜치를 올리려면 저장소 쓰기 권한이 필요합니다. 권한이 없는 경우 본인 포크에서 PR을 보낼 수 있습니다. 아래 예시는 같은 저장소에서 P05의 인용 검증 방법을 비교하는 작업입니다. `your-id`를 본인의 GitHub 아이디로 바꾸세요.

```sh
git clone https://github.com/mastersion/FPT_TEST.git
cd FPT_TEST
git fetch origin
git switch -c experiment/your-id-p05-citations origin/main
```

| 종류 | 이름 예시 | 용도 |
|---|---|---|
| experiment | `experiment/your-id-p05-citations` | 같은 문제의 여러 해법 비교 |
| feature | `feature/your-id-p04-upload` | 기능 추가 |
| fix | `fix/your-id-p06-ties` | 오류 수정 |
| docs | `docs/your-id-p01-criteria` | 문서 보완 |

## 변경 사항 올리기

아래는 실험 기록을 `docs/experiments/p05-citations.md`에 작성한 경우입니다. 실제로 수정한 파일만 지정하고, 커밋 전 공개해도 되는 내용인지 확인합니다.

```sh
git status --short
git add docs/experiments/p05-citations.md
git diff --cached
git commit -m "docs: compare citation checks for P05"
git push -u origin HEAD
```

[새 PR](https://github.com/mastersion/FPT_TEST/compare)에서 base를 `main`, compare를 방금 올린 브랜치로 지정합니다. 보완할 때는 같은 브랜치에서 커밋하고 `git push`를 실행합니다.

## 검토와 채택

- **작성자**는 [작업 카드](docs/plan/task-cards.md)와 [검증 항목](docs/verification/verification.md)을 연결합니다. 비교 실험은 같은 기준 커밋, 같은 가상 입력과 같은 배점을 사용합니다. 사람이 수정하기 전의 자동 결과를 남기고 오판 사례를 설명합니다.
- **검토자**는 재현 절차와 변경 범위를 살펴봅니다. 문서는 링크와 수치 출처를 확인합니다. 실험은 판정, 점수, 순위, 처리 시간의 변화를 따로 평가합니다. 새 커밋이 추가되면 최종 변경분을 다시 확인합니다.
- **채택** 시 작성자 외 쓰기 권한이 있는 팀원 1명 이상의 승인과 논의 해결을 확인합니다. 결정 이유를 PR에 남기고 병합합니다. 문서의 초안 상태와 단계별 승인은 [체크포인트](docs/verification/checkpoint.md)에서 따로 관리합니다.
- **부분 채택** 시 최신 `origin/main`에서 새 브랜치를 만들어 필요한 커밋만 `git cherry-pick <SHA>`로 가져옵니다. 원본 PR을 연결하고 통합 결과를 다시 검증한 뒤 별도 PR로 검토합니다.
- **미채택** 시 근거를 남기고 병합 없이 PR을 닫습니다. 다음 작업은 `git fetch origin` 후 새 이름으로 `git switch -c <branch> origin/main`을 실행해 시작합니다.
