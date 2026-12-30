# Review checkpoints · FPT TEAM 3

2026-12-30 · Draft 0.1

The proposed reviewers follow the roles on the Notion task board. Check an item when a reviewer has examined the evidence and approved the decision.

| Stage | Input → deliverable | Exit criteria | Proposed reviewers | Status |
|---|---|---|---|---|
| CP0 | Charter, requirements and code → [Project intent](../project-intent.md) | Confirm English public or fictional PDFs, local execution and human decisions. | Business analyst · Project manager | Sources compared |
| CP1 | Project intent → [BRD](../requirements/BRD.md) | Agree on demo scope, later work and measures of success. | Business analyst · Project manager | Awaiting approval |
| CP2 | BRD → [SRS](../requirements/SRS.md) + [User stories](../requirements/user-stories.md) | Review acceptance criteria and open issues for FR1–FR9 and NFR1–NFR5. | Business analyst · AI engineer · all QA reviewers | Awaiting approval |
| CP3 | SRS → [Design](../design/SAD.md) | Confirm that the API, data model, screens and recovery procedures describe consistent behavior. | Backend engineer · Frontend engineer · AI engineer · Business analyst | Awaiting approval |
| Plan | Design → [SDP](../plan/SDP.md), [WBS](../plan/WBS.md), [task cards](../plan/task-cards.md) | Review owners, dependencies, estimates and acceptance evidence for P01–P15. Track P16 separately for Stage 2. | Project manager · task owners | Draft for review |
| CP4 | Plan and implementation → [Verification record](verification.md) | Complete the English PDF acceptance test and independent human comparison. Retain enough evidence to reproduce the results. | Entire team · Project manager | Evidence pending |

## Decisions for the review meeting

- [ ] **CP1 · Weights.** The team specification uses 3:1. The app proposes 2:1, so reviewers edit the weights for the demo. The business analyst should decide whether a future team mode should enforce 3:1. Interpret historical scores using their original rubric version.
- [ ] **CP1 · Scope.** FR9 belongs to Stage 2. The project manager should decide whether the chatbot is a mandatory deliverable and which questions it may answer. One example is “Which sentence supports this finding?”
- [ ] **CP2 · Citations.** A quotation from one extracted line may cover only part of a PDF sentence. QA should review line breaks and decide when the app must reconstruct the full sentence.
- [ ] **CP2 · Evaluation.** Before seeing results, record the keyword baseline, independent assessors, acceptable error and time target. Keep the performance decision open until the team agrees on thresholds.
- [ ] **CP3 · Recovery.** Demonstrate reloading after a 409, checking saved records after a 503, avoiding duplicate submissions after a lost response and explaining how deletion affects earlier versions.
- [ ] **CP4 · Evidence.** Group the PDF list, approved rubric, model identifier, original results, independent reference labels, metrics and discrepancies by test run.

## Approval log

| Stage | Reviewer and date | Decision and evidence | When to reopen |
|---|---|---|---|
| CP1–CP4 | Pending | Add a separate row for each approved stage. | Resume at CP2 for changes to criteria or weights. Resume at CP3 for changes to inference, storage or screens. |

Use the daily 15-minute check-in to identify blockers and owners. At the Friday review, examine the evidence for completed items and record changes that affect later stages.
