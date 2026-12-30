# Verification record and acceptance tests · CP4

2026-12-30 · FPT TEAM 3 · [Requirements](../requirements/SRS.md) → [Design](../design/SAD.md) → [Review decisions](checkpoint.md)

## 1. Requirements traceability

The evidence column distinguishes observed results from checks still planned for team acceptance.

| Test | Requirements | Design location | Procedure and expected result | Evidence |
|---|---|---|---|---|
| T1 | BR1, FR1, FR2, NFR2 | Editor, draft, versions | Paste an English JD and check required and preferred criteria against it. Reject whitespace-only input, mismatched quotations and duplicate criteria. | Code inspected. Five-JD evaluation planned. |
| T2 | BR2, FR3, NFR2 | UploadPanel, segments | Submit A through E in order. Extract four valid PDFs. Give the empty file a failure reason without a score or rank. | Rule-based API verified. Boundary tests planned. |
| T3 | BR2, BR4, FR4, FR7 | local_ai.check, ReviewForm | Withhold credit for 18 months against a 24-month minimum and for a Java quotation drawn from JavaScript. Check the PDF line and sentence. | Citation unit tests passed. Live AI and multiline PDF tests planned. |
| T4 | BR2, BR3, FR5, FR6, FR8 | dashboard, Applicant | Recalculate the 3:1 scores and ranks 1, 2, 2, 4. Separate failed rows. Distinguish the required evidence missing from B and C on screen. | API verified. Screen acceptance planned. |
| T5 | BR4, NFR4, EX2 | ReviewForm, history | Withdraw automatic credit for B. Expect 422 for a blank reason. Save a reason and check history and ranking. | API verified. Human decision workflow pending. |
| T6 | BR1, BR5, EX1, EX3 | save_job, latest | Reassess in v2, reject edits to v1 with 409 and keep versions separate. Roll back the current write on invalid model output. | Version and simulated model tests passed. |
| T7 | BR5, NFR1, NFR3, EX3 | Local deployment, policies | Verify sample sources and run with external network access blocked. Stop the model and check that inference returns 503 while existing results remain readable. | Full offline demonstration planned. |
| T8 | BR5, NFR5 | Evaluation methods and comparison protocol | Compare keyword, AI and human findings and scores using one rubric. | Independent assessments and thresholds pending. |
| T9 | BR6, FR9 | SAD Stage 2 proposal | Ask about one criterion on the current CV. Return a citation or a missing-evidence response and preserve the score. | Stage 2 proposal. |

## 2. Observed results

The prototype tests (`tests/test_prototype.py`) and AI tests (`tests/test_local_ai.py`) used temporary databases.

```sh
FPT_LIVE=0 HF_HUB_OFFLINE=1 .venv/bin/python -m pytest -q tests/test_prototype.py tests/test_local_ai.py
```

**24 passed, 4 skipped.** The four skipped tests require live Ollama inference. The suite includes the existing Korean logistics example with its 2:1 weights.

### Additional English PDF check using rule matching

The check used FastAPI TestClient and a temporary SQLite database. After approving the rubric in the [API example](../design/api-data.md), the tester used the existing `pdf_bytes` helper to create one page per file and uploaded the files in order. This arithmetic example simplifies JD2 by treating Django as mandatory. The full JD2 acceptance test must allow other web frameworks.

| File | Source text | Django (3) | HTML (3) | Python (1) | Observed score | Rank |
|---|---|---:|---:|---:|---:|---:|
| A.pdf | Used Django and HTML. | 3 | 3 | 0 | 85.7 | 1 |
| B.pdf | Used Django and Python. | 3 | 0 | 1 | 57.1 | 2 |
| C.pdf | Used HTML and Python. | 0 | 3 | 1 | 57.1 | 2 |
| D.pdf | Used Django. | 3 | 0 | 0 | 42.9 | 4 |
| E.pdf | Blank page | — | — | — | No score | Unranked |

Marking Django for B as **Follow up** with an empty note returned HTTP 422. Adding a reason moved B to fourth place with 14.3 points. Creating v2 with the same criteria restored B's automatic score of 57.1. A subsequent attempt to edit v1 returned HTTP 409.

### Scope of the earlier AI experiment

The earlier experiment used full postings for Java Developer, Senior External Auditor and Project Manager, plus 30 fictional text CVs. It used 2:1 weights. Of 170 criterion decisions, 153 matched the scenario expectations, with six false positives and eleven false negatives. Exact scores matched for 17 of 30 CVs and exact ranks for 12 of 30. All 72 credited quotations matched the source text, yet some failed to establish the claimed qualification. The 3:1 English PDF acceptance test and independent human comparison still need separate runs. [Earlier report](../experiments/fulljd-report.md) · Result data (`docs/fulljd-results.json`)

## 3. Test plan for the five Notion samples

Use the English summaries of closed postings in Sample JDs. Keep each source summary with its reviewer-approved rubric.

| ID and role | Variation in the fictional CV | Expected check |
|---|---|---|
| JD1 · AI/Data Engineer | Add prior consulting employment to an example of client collaboration. | Distinguish client-facing skills from preferred consulting experience. Record how to interpret the upper end of the 1–3 year range before approval. |
| JD2 · Python Developer | Replace Django with another web framework and omit Python. | Credit an alternative framework. Assess preferred Python experience separately. |
| JD3 · Business Analyst | Compare 35 and 36 months of software business analysis experience. | Only the three-year criterion should change. A mention of Jira alone cannot establish duration. |
| JD4 · Full Stack Developer | Substitute equivalent experience for a degree. Separately add performance testing experience. | Avoid counting a degree and its alternative twice. Flag ambiguous equivalence for review. |
| JD5 · Senior Java Developer | Compare 59 and 60 months of Java experience with Spring Boot listed alone. | Check the five-year minimum independently of missing Hibernate evidence. Treat printer software experience as preferred. |

## 4. Human comparison protocol · NFR5

1. **Freeze the rubric.** Agree on each English JD summary, required and preferred criteria, how compound conditions are split, aliases, minimum durations, weights and files. Splitting a criterion changes the denominator. Preserve identical criterion order for both methods.
2. **Choose samples.** For each JD, include at least one clear match, explicit shortfall, boundary case, equivalent expression and ambiguous case. Track extraction failures separately and report the count and reasons for exclusions.
3. **Collect independent judgments.** Two proposed reviewers record credit, quotation and location for each criterion before seeing model output. Resolve disagreements against the source and flag unresolved items. Keep reference labels independent of model results.
4. **Run both methods.** Copy the same rules into two test jobs and submit the same files in the same order. The rule matcher handles aliases, durations and negation. Decide at CP2 whether it qualifies as the keyword baseline. Fix the AI model identifier. Record both outputs before any corrections.
5. **Compare results.** For each method, divide the sum of absolute differences from human scores by the number of comparable CVs. Use unrounded scores. A false positive awards credit where a person gave none. A false negative misses credit a person awarded. For exact rank agreement, divide matching ranks within a JD, including ties, by the number compared. Mark a metric unavailable when the denominator is zero.
6. **Report findings.** Include results by role, total counts, the difference in error between methods, extraction failures, changes for name-only or format-only variations and review time. Agree on error and time targets before running the test.

| Run ID | JD / CV / criterion | Rubric version and weights | Human finding and location | Rule finding | AI finding and model | Discrepancy and action |
|---|---|---|---|---|---|---|
| Template | — | — | — | — | — | — |

Link the final approval evidence to [CP4](checkpoint.md).
