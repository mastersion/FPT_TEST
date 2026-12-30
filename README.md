# FPT_TEST · AI Recruitment Screening Assistant

FPT Team 3가 채용 공고별 평가 기준을 정하고, 이력서에서 각 점수의 근거를 확인하는 과정을 설계하고 검증하는 공개 저장소입니다. 같은 점수를 받은 두 지원자에게 어떤 질문을 각각 해야 하는지 설명하는 것이 첫 번째 시연 목표입니다. 최종 채용 판단은 사람이 합니다.

**Start here** · [Project intent](docs/project-intent.md) · [How to contribute](CONTRIBUTING.md) · [Review decisions](docs/verification/checkpoint.md)

This repository collects the project documentation and experiment reports from [FPT_AI_Project](https://github.com/mastersion/FPT_AI_Project). The initial import contains documentation only. Running the prototype requires a separate implementation checkout and local test fixtures.

## 팀 작업 순서

1. [작업 카드](docs/plan/task-cards.md)에서 작업을 정하고 최신 `main`에서 개인 작업 브랜치를 만듭니다.
2. 각자 구현한 버전이나 문서 변경 사항을 해당 브랜치에 올립니다. [PR 양식](.github/pull_request_template.md)에 검증 결과를 적고 `main`으로 PR을 엽니다.
3. 작성자 외 1명 이상이 검토하고 승인한 변경 중 팀이 채택한 것만 병합합니다. 미채택 결과는 이유를 PR에 남기고 닫습니다.

명령어와 부분 채택 방법은 [협업 가이드](CONTRIBUTING.md)를 참고하세요. 공개 브랜치와 PR에는 실제 지원자 정보, 인증키, 비공개 자료를 올리지 않습니다.

## 문서 안내 · Documentation

| 단계 | 문서 | 확인할 내용 |
|---|---|---|
| 목표와 요구사항 | [프로젝트 목표](docs/project-intent.md) · [BRD](docs/requirements/BRD.md) · [SRS](docs/requirements/SRS.md) · [사용자 스토리](docs/requirements/user-stories.md) | 시연 범위와 인수 기준 |
| 설계 | [아키텍처](docs/design/SAD.md) · [흐름도](docs/design/diagrams.md) · [API와 데이터](docs/design/api-data.md) · [화면](docs/design/ui-ux.md) | 평가표 승인, 근거 확인, 점수 수정과 이력 관리 |
| 개발 계획 | [계획서](docs/plan/SDP.md) · [WBS](docs/plan/WBS.md) · [P01–P16](docs/plan/task-cards.md) | 역할별 작업 순서와 완료 조건 |
| 검증과 승인 | [검증 기록](docs/verification/verification.md) · [의사결정 목록](docs/verification/checkpoint.md) | 관찰 결과, 남은 테스트와 승인 여부 |
| 이전 자료 | [최초 기획안](docs/archive/mvp-brief.md) · [기존 구현 실행 방법](docs/archive/prototype-setup.md) | 당시의 배점과 실행 환경 |

## 실험 결과를 읽는 방법

[공고 예시](docs/experiments/FPT-samples.md)와 [초기 30건 평가](docs/experiments/fulljd-report.md)는 서로 다른 실험입니다. [엔진 개선](docs/experiments/engine-v2-report.md) 이후 [추가 직무 30건](docs/experiments/holdout-report.md)과 [세부 근거](docs/experiments/holdout-appendix.md)를 기록했습니다.

[60건 RAG 비교](docs/experiments/rag-report.md)에서 기준별 판정 일치는 356/400에서 372/400으로 늘었고, 정확한 순위 일치는 44/60에서 37/60으로 줄었습니다. [사례별 부록](docs/experiments/rag-appendix.md)에서 점수와 순위를 따로 확인할 수 있습니다.

기존 실험은 가상 이력서로 진행했습니다. **필수 3점·우대 1점**을 적용한 영문 PDF 인수 시험과 독립 평가자 비교는 아직 남아 있습니다. 원본 실행 데이터, 내부 링크와 개인별 담당 정보는 공개본에서 제외했습니다.
