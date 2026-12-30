# Work breakdown structure and schedule

FPT TEAM 3 · Draft 0.1 · [Development plan](SDP.md) · [Task cards](task-cards.md)

## 1. Task owners and dependencies

**D1 is the first working day of the plan review.** Assignments and dates are proposals. Hours cover all participants and exclude unattended model runtime. The last column lists prerequisite card numbers.

| WBS | Card | Deliverable | Lead | Days | Hours | Requires |
|---|---|---|---|---|---:|---|
| 1.1 | [P01](task-cards.md#p01) | Acceptance criteria | Business analyst | D1 | 4 | None |
| 1.2 | [P02](task-cards.md#p02) | Five JDs and test PDFs | Team | D2–3 | 12 | 01 |
| 2.1 | [P03](task-cards.md#p03) | Approved 3:1 rubric | Frontend engineer | D2–3 | 8 | 01 |
| 2.2 | [P04](task-cards.md#p04) | PDF upload and recovery | Backend engineer | D2–3 | 6 | 01 |
| 2.3 | [P05](task-cards.md#p05) | AI and citation checks | AI engineer | D2–4 | 10 | 01 |
| 2.4 | [P06](task-cards.md#p06) | Score and rank tests | Backend engineer | D4 | 6 | 03, 04 |
| 3.1 | [P07](task-cards.md#p07) | Tie comparison screen | Frontend engineer | D5–6 | 8 | 06 |
| 3.2 | [P08](task-cards.md#p08) | Review history checks | AI engineer | D5 | 4 | 05, 06 |
| 3.3 | [P09](task-cards.md#p09) | Late CVs and version tests | Backend engineer | D6 | 6 | 08 |
| 3.4 | [P10](task-cards.md#p10) | Offline demo results | Backend engineer | D7 | 6 | 02, 09 |
| 4.1 | [P11](task-cards.md#p11) | Human reference labels | QA pair | D4–6 | 16 | 02, 03 |
| 4.2 | [P12](task-cards.md#p12) | UI acceptance results | Frontend engineer | D7 | 6 | 07, 09 |
| 4.3 | [P13](task-cards.md#p13) | Original method outputs | AI engineer | D8 | 8 | 10, 11, 12 |
| 4.4 | [P14](task-cards.md#p14) | Accuracy and timing report | Business analyst | D9 | 6 | 13 |
| 4.5 | [P15](task-cards.md#p15) | CP4 decision record | Project manager | D10 | 4 | 14 |
| 5.1 | [P16](task-cards.md#p16) | Evidence chatbot proposal | Business analyst | Stage 2 | TBD | Scope agreed |

**Stage 1 totals 110 person-hours.** Preparation takes 16 hours, assessment 30, review and recovery 24, and acceptance and comparison 40. Project manager coordinates P02. P16 has a separate estimate pending.

### Parallel work and delays

On D2–4, test features with development examples while preparing separate evaluation samples. Two reviewers assess independently on D4–6. On D7, use separate temporary databases for the P12 rule-based UI test and P10 live demo. Serialize writes on shared hardware.

Start D8 only after P10, P11 and P12 finish. Check sample readiness on D3 and inference time on D7. If delayed, Project manager revises D8–10 based on the remaining volume. Agree on any sample reduction at CP2 first.

## 2. User stories and acceptance tests

Trace each user goal to its implementation, task cards and acceptance tests. The [verification record](../verification/verification.md) separates observed results from expected outcomes. Each card specifies the evidence still needed.

| Story | Requirements | Design or component | Cards | Tests |
|---|---|---|---|---|
| US1.1 | BR1 · FR1, FR2, NFR2 | Editor, AI draft | P02, P03, P12 | T1 |
| US1.2 | BR1, BR3 · FR2, FR5, EX1 | Editor, jobs, versions | P03, P06, P09 | T1, T4, T6 |
| US2.1 | BR2 · FR3, NFR2 | UploadPanel, file API | P04, P12 | T2 |
| US2.2 | BR2 · FR4, FR6 | assess, check, Detail | P05, P07, P08 | T3, T4 |
| US2.3 | BR2, BR3 · FR5, FR6, FR8 | App, Applicant, scores | P06, P07, P12 | T4 |
| US3.1 | BR4 · FR7, NFR2, NFR4 | Detail, source location | P05, P08, P12 | T3, T5 |
| US3.2 | BR4 · EX2, NFR4 | ReviewForm, history | P08, P12 | T5 |
| US4.1 | BR1, BR3, BR5 · FR8, EX1, EX3 | register, policies | P06, P09, P10 | T4, T6 |
| US4.2 | BR1, BR5 · EX1, EX3 | save_job, latest | P09, P12 | T6 |
| US5.1 | BR5 · NFR1, NFR3, EX3 | Ollama, SQLite, search | P02, P10 | T7 |
| US5.2 | BR5 · NFR5 | Independent comparison | P01, P02, P11, P13–15 | T8 |
| US6 | BR6 · FR9 | SAD §5, read-only Q&A | P16 | T9 |

### Review milestones

| Day | Proposed reviewers | Evidence to hand over |
|---|---|---|
| D1 | Business analyst, Project manager | Weights, citation rules, methods, thresholds and owners for open decisions |
| D3 | Business analyst, QA | Sources, rubrics, PDF order and evaluation samples separate from development examples |
| D6 | Backend engineer, Frontend engineer, AI engineer, QA | Comparison, correction and version results, plus independent labels stored separately |
| D7 | Backend engineer, Frontend engineer | T1–T6 functional checks, T7 offline evidence and unresolved defects |
| D10 | Team, Project manager | T8 report, T1–T7 results, reproduction steps and reasons for the CP4 decision |

At completion, record the card ID, changed files, test and run IDs, expected and actual results, and evidence location. If a reviewer cannot reproduce a result, recheck the task and all dependent results.
