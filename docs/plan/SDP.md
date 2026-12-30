# AI Recruitment Screening Assistant · Software Development Plan

FPT TEAM 3 · 2026-12-30 · v0.1 · Draft for review

[Work breakdown](WBS.md) · [Task cards](task-cards.md) · [Checkpoints](../verification/checkpoint.md)

## 1. Stage 1 demonstration

**A recruiter should be able to explain why two applicants tied for second place need different follow-up questions.** The score measures how much of the job description (JD) the CV supports. The recruiter decides who advances.

### Acceptance scenario

Upload English PDFs A through E in order. This example assigns three points each to Django and HTML and one to Python. The full JD2 test also accepts alternative web frameworks.

| CV | Evidence found | Follow-up | Points | Score | Rank |
|---|---|---|---|---|---|
| A | Django, HTML | None | 6/7 | 85.7 | 1 |
| B | Django, Python | Ask about HTML | 4/7 | 57.1 | 2 |
| C | HTML, Python | Ask about Django | 4/7 | 57.1 | 2 |
| D | Django | Ask about HTML | 3/7 | 42.9 | 4 |
| E | Blank PDF | Request a text PDF | None | None | None |

Mark Django for B as **Follow up** and save a reason. B drops to fourth with 14.3 points. D moves to third with 42.9. Restore **Unreviewed** to return B to joint second. Both changes must remain in the review history.

### Scope and deliverables

- **Stage 1** covers English JD entry, rubric approval, sequential PDF uploads, local AI assessment, comparison, corrections, late submissions and reassessment. Compare keyword and AI results with the same independent human judgments.
- **Acceptance package** includes a local build, five rubrics, fictional PDFs, screen and API evidence, independent assessments, comparison results and the review decision, grouped by run ID.
- **Stage 2** covers questions about evidence. The team still needs to decide which questions to support and whether delivery is mandatory. Keep the Korean logistics demo, DOCX and direct entry for regression tests. Exclude OCR, cover letters, real applicants and recruitment system integrations.

> Proposed schedule · 10 working days for 15 Stage 1 tasks, totaling 110 person-hours. Adjust the dates after checking team availability and timing the first sample.

## 2. Implementation baseline and remaining work

### What the team can reuse

| Area | Current behavior | Planned work |
|---|---|---|
| Rubric | Both draft methods and new required rows default to 2 points. Users can edit weights. | P03 verifies the 3:1 rubric, alternatives and minimum experience. Keep historical weights. |
| Results | The server calculates points and ranks. The UI shows individual findings. | P06–P08 show raw points, strengths and gaps together. Keep the selected CV after a correction. |
| Evidence | Citation and duration checks exist. A single line may omit context. | P05 checks sentences across lines. P08 compares page and line references with the original. |
| Recovery | Each file saves separately. A lost response can lead to duplicate uploads. | P04, P09 and P10 test retries, historical versions, reassessment and offline recovery. |
| Tests | 24 passed and 4 live tests were skipped. The earlier study used 30 text CVs at 2:1. | P11–P15 collect new human judgments and 3:1 English PDF results in a separate run. |

### Runtime and data flow

React and TypeScript use FastAPI at 127.0.0.1:8123. Qwen3 4B on Ollama at 127.0.0.1:11434 proposes criteria and quotes. The server validates evidence and calculates scores and ranks. SQLite stores jobs, versions, originals, assessments and review history.

Approval fixes criterion order, weights and method. Compare CVs within one job and version. A change to shared criteria triggers a new version and full reassessment. TF-IDF and optional E5 search suggest evidence without changing scores.

### Responsibilities and reviews

- The project manager coordinates schedules and reviews. The business analyst owns requirements, scoring and screen acceptance. The frontend engineer builds the screens. The backend engineer handles files, scoring and storage. The AI engineer develops JD analysis and AI assessment.
- Everyone prepares samples and tests the product. Assign blockers at a daily 15-minute check-in and review evidence on Fridays. The two P11 assessors must finish their independent judgments before seeing automated results.

### Regression tests and build

Run these commands from the project root. The first skips live inference. Record live and offline results under P05 and P10.

```sh
FPT_LIVE=0 HF_HUB_OFFLINE=1 .venv/bin/python -m pytest -q tests/test_prototype.py tests/test_local_ai.py
npm run build --prefix frontend
```

## 3. Decisions, acceptance and risk

### Decisions to record on Day 1

| Checkpoint | Proposed reviewers | Decision and fallback |
|---|---|---|
| CP1 · Scope | Business analyst, Project manager | Use 3:1 for the demo. Verify weights manually until the team decides on enforcement. Estimate the chatbot separately. |
| CP2 · Evidence | Business analyst, AI engineer, QA | Define multiline quotations and OR conditions. Flag unresolved cases in T1 and T3. |
| CP2 · Metrics | Business analyst, QA | Agree on the keyword baseline, score error, time, throughput, latency and two assessors before the formal comparison. |
| CP3 · Design | Backend engineer, Frontend engineer, AI engineer, Business analyst | Confirm raw points, stale versions, model errors and deletion scope. Update designs and tests together when an interface changes. |

### Acceptance and change control

1. **Plan review.** Project manager and task owners check scope, dependencies and availability in P01. Record CP1–CP3 approval dates and evidence separately. This plan is a draft.
2. **Functional tests.** Compare expected and actual results for T1–T7. Proposed targets are 100% traceability for credited criteria and 100% agreement on recalculated scores and ranks. Report an empty denominator as unavailable.
3. **Performance.** Compare the same samples by role in T8. Classify errors and reopen the relevant task if an agreed limit is missed. Recruiters retain all hiring decisions.
4. **CP4 review.** The team reviews the results. Project manager records the decision, reviewers, date and evidence location. Defer approval if required tests are missing, thresholds remain open or results cannot be reproduced.

### Risks and responses

- **Write delays.** SQLite waits 60 seconds for a write lock. Model calls can take up to 180 seconds. Backend engineer runs one batch at a time and checks saved submission numbers after a timeout.
- **Missed evidence.** Long CVs may receive partial review. AI engineer separates missed evidence from false positives and keeps the source accessible. Reopen CP2 when samples or weights change.
- **Data exposure.** The local demo lacks authentication. Use only public or fictional data. Review changes to inference, storage or screens at CP3 and repeat affected tests with a new run ID.

### References

Team charter · Requirements · Five sample JDs · [Project intent](../project-intent.md) · [BRD](../requirements/BRD.md) · [SRS](../requirements/SRS.md) · [User stories](../requirements/user-stories.md)

[Architecture](../design/SAD.md) · [Diagrams](../design/diagrams.md) · [API and data](../design/api-data.md) · [UI/UX](../design/ui-ux.md) · [Verification](../verification/verification.md) · [Earlier study](../experiments/fulljd-report.md) · [Setup](../archive/prototype-setup.md)
