# User stories · AI Recruitment Screening Assistant

FPT TEAM 3 · Draft 0.1 · CP2 review · [BRD](BRD.md) · [SRS](SRS.md) · [Acceptance tests](../verification/verification.md)

**A recruiter should know what to ask two applicants who earned the same score.** The score measures how much of the rubric the CV supports. Missing evidence leaves a question for the recruiter, who decides whether the applicant advances.

These proposed acceptance criteria expand US1–US5 in the SRS. EX marks prototype extensions. US6 is a Stage 2 proposal. The T identifiers refer to related scenarios in the verification record.

## Stage 1 · Recruiter workflow

### US1.1 · Extract qualifications from the job description

As a recruiter, I want to check the AI's proposed required and preferred qualifications against the job description (JD) so that I only score qualifications the job calls for.

**Acceptance criteria** · BR1 · FR1, FR2, NFR2 · T1

- When I enter an English JD, the system preserves the text and shows each criterion's priority and source quotation. Whitespace alone produces no draft.
- When the JD accepts “English or Japanese”, the draft groups both alternatives into one criterion. A CV listing both earns credit once.

### US1.2 · Approve a common rubric

As a recruiter, I want to correct omissions and duplicates and check minimum experience and weights before approval so that every applicant faces the same criteria.

**Acceptance criteria** · BR1, BR3 · FR2, FR5, EX1 · T1, T4, T6

- An empty rubric, a duplicate criterion or a quotation absent from the JD blocks approval. I can correct the draft and try again.
- After approving 3 points per required criterion and 1 per preferred criterion, I can reopen the same version with its criterion order, minimum durations, weights and assessment method intact. No ranking appears before approval.

### US2.1 · Identify unreadable files in a batch

As a recruiter, I want a result for each English CV I upload so that I can request replacements only for files that could not be read.

**Acceptance criteria** · BR2 · FR3, NFR2 · T2

- When I submit valid PDFs and a blank PDF together, the valid files are processed. The failed row explains the problem and how to submit a PDF with extractable text.
- A readable CV with no supporting evidence receives zero and a rank. An extraction failure receives neither a score nor a rank.

### US2.2 · Understand each finding

As a recruiter, I want to see why each criterion earned or lost credit so that I can identify what to clarify with the applicant.

**Acceptance criteria** · BR2 · FR4, FR6 · T3, T4

- For each readable CV, local AI proposes one finding and reason per approved criterion. Missing or ambiguous evidence earns no automatic credit.
- Against a 24-month minimum, 18 months in the relevant role is flagged as short of the minimum. “JavaScript” alone earns no credit for Java.

### US2.3 · Compare applicants who share a rank

As a recruiter, I want to see missing required evidence alongside each rank so that I can prepare different follow-up questions for applicants with equal scores.

**Acceptance criteria** · BR2, BR3 · FR5, FR6, FR8 · T4

- Within a job and version, count each criterion once. Divide awarded points by the whole rubric total, multiply by 100 and display one decimal place. Rank by raw points.
- When I submit A–E in order using the [verification example](../verification/verification.md), B and C share second place. I can ask B about HTML and C about Django. Filtering to B alone still shows rank 2.

| CV | Supported | Missing required evidence | Points | Score | Rank |
|---|---|---|---:|---:|---:|
| A | Django, HTML | None | 6/7 | 85.7 | 1 |
| B | Django, Python | HTML | 4/7 | 57.1 | 2 |
| C | HTML, Python | Django | 4/7 | 57.1 | 2 |
| D | Django | HTML | 3/7 | 42.9 | 4 |
| E | Blank PDF, extraction failed | — | — | — | — |

This arithmetic example requires Django and HTML at 3 points each and prefers Python at 1 point. If the actual JD allows other web frameworks, accept those alternatives under the same criterion.

### US3.1 · Inspect the source behind a finding

As a recruiter, I want to inspect the evidence at any rank so that I can catch experience overlooked in a low-scoring CV.

**Acceptance criteria** · BR4 · FR7, NFR2, NFR4 · T3, T5

- Expanding a criterion shows the JD quotation and supporting CV sentence with its page and line. Quotations retain their original language when I switch interface languages. If no supporting passage is available, the view says so.
- I can open CVs with zero points or missing required evidence. The system never makes or communicates an automatic hiring or rejection decision.

### US3.2 · Correct a finding and trace the change

As a recruiter, I want to record my correction, evidence and reason so that I can explain a score change later.

**Acceptance criteria** · BR4 · EX2, NFR4 · T5

- **Verified** requires a source line. When I choose **Verified** or **Follow up** and change the automatic decision or evidence location, I must provide a reason. Missing required input leaves the saved score unchanged.
- For B in US2.3, saving **Follow up** for Django with a reason leaves 1/7 points, a score of 14.3 and rank 4. Other scores stay the same and D moves to rank 3.
- Under the same submission number, I can see the automatic finding, correction, reason and timestamp. Reverting to **Unreviewed** restores B's original 57.1 and retains the history.

### US4.1 · Add a later submission

As a recruiter, I want to compare a later submission with earlier CVs under the same conditions so that arrival order does not affect credit.

**Acceptance criteria** · BR1, BR3, BR5 · FR8, EX1, EX3 · T4, T6

- Starting with A–D from US2.3 in the latest version, adding F with all three qualifications places F first at 100 and A second at 85.7. Existing scores and review histories stay intact.
- If the approved AI model identifier changes, the system blocks new AI assessments in that version. Earlier results remain readable.

### US4.2 · Reassess the job after a shared change

As a recruiter, I want to reassess the entire job and inspect the previous version so that I can see how revised criteria affect each applicant.

**Acceptance criteria** · BR1, BR5 · EX1, EX3 · T6

- Approving v2 after changing a shared criterion or weight reprocesses all CVs for that job. Reviews remain available in v1 and do not carry over automatically to v2.
- An attempt to edit v1 is rejected and directs me to the latest version. If the model fails during reassessment, the system publishes no partial version.

## Stage 1 · Team evaluation

### US5.1 · Reproduce the local demonstration

As an evaluator, I want to repeat the assessment under the same conditions without sending CVs to an external service.

**Acceptance criteria** · BR5 · NFR1, NFR3, EX3 · T7

- After installing models and dependencies, I can assess public or fictional English CVs against a public English JD and retrieve evidence with external network access blocked and no dedicated GPU server. I record sample sources and the model identifier.
- If the local model stops, the current assessment fails visibly without saving a partial result. Previously saved results remain readable.

### US5.2 · Compare both methods with independent human judgments

As an evaluator, I want to compare keyword and AI results with independent human judgments so that I can identify which criteria AI assesses more accurately.

**Acceptance criteria** · BR5 · NFR5 · T8

- Reviewers record findings and sources before seeing automated results. Both methods use the same JD, rubric, PDFs and submission order. I retain the original outputs before corrections.
- For each role and method, I report mean absolute score error, false positives, false negatives and exact rank agreement including ties. I report extraction failures and reasons for exclusions separately.

## Stage 2 proposal · US6 · Ask about a selected criterion

As a recruiter, I want to ask about a specific finding on the open CV so that I can check the source of the answer immediately.

**Proposed acceptance criteria** · BR6 · FR9 · T9

- For B in US2.3, asking “Which sentence supports Django experience?” returns “Used Django and Python.” and its location in the selected job, version and CV.
- Asking about HTML on the same CV returns a missing-evidence response. The answer cites no other CV and leaves the score and review history unchanged.

## Decisions for team review

- **Weights** — Team acceptance uses 3 points for required and 1 for preferred. Change the current 2:1 draft defaults before the demo. Enforcing 3:1 remains open.
- **Citations** — Decide when to reconstruct a sentence split across PDF lines.
- **Evaluation** — Before viewing results, agree on whether the rule matcher qualifies as the keyword baseline and set error and review-time targets.
- **Chatbot** — Decide whether delivery is mandatory and which questions are in scope. Track decisions in the [review checkpoints](../verification/checkpoint.md).
