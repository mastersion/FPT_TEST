# Business Requirements Document · CV screening support

FPT TEAM 3 · Draft 0.1 · CP1 review · [Project intent and sources](../project-intent.md)

## 1. Business problem and objective

As recruiters read applications in sequence, they may interpret the same qualification differently or miss experience described in a short phrase. A score alone gives the next reviewer little information about how to reproduce the assessment. The team aims to reduce time spent searching documents by defining criteria once per job, linking findings to CV evidence and turning unresolved requirements into follow-up questions.

Consider a web developer role. One applicant lists Django and another lists HTML. Both list Python. Under the example rubric, the applicants tie, yet each needs a different follow-up question. The comparison table should make that difference visible and lead directly to the relevant evidence.

## 2. Workflow and responsibilities

| Stage | Recruiter action | System output |
|---|---|---|
| Before intake | Check which required and preferred qualifications the CV can demonstrate. Review acceptable alternatives. | A common rubric, quotations from the JD and an approved version. |
| During intake | Add English PDFs and replace files that could not be read. | Provisional findings, evidence, scores and ranks within the job. |
| Comparison | Inspect missing required evidence, ties and unusually high scores. | The JD and CV locations for each criterion, with reasons for insufficient or ambiguous evidence. |
| After review | Verify evidence or flag it for follow-up. Decide the next step for the applicant. | Updated scores, reasons and review history. Changes to shared criteria trigger reassessment under a new version. |

The recruiter owns the hiring decision. Business analyst leads requirements, scoring rules and screen design. Backend engineer handles file processing, scoring and storage. AI engineer develops extraction and assessment. Frontend engineer builds the input and results screens. Project manager coordinates schedules and reviews. Everyone contributes sample data and checks automated results against human judgments.

## 3. Business requirements

| ID | Business need | Evidence for acceptance |
|---|---|---|
| BR1 | Recruiters can inspect the criteria for any new role. | Each criterion cites the English JD. All applications for that job use the same approved version. |
| BR2 | Recruiters can quickly identify strengths and questions across multiple CVs. | Readable files have findings by criterion. Failed files show a reason and a recovery action. |
| BR3 | Recruiters can explain the order of review and any ties. | Reviewers can reproduce scores with 3 points for required criteria and 1 for preferred criteria. Every CV remains accessible. |
| BR4 | People can check and correct automated findings. | Evidence, reasons and changes remain visible in the review history. The recruiter makes the final decision. |
| BR5 | The team can reproduce the demo and evaluate both methods. | Use public or fictional data locally without external APIs. Compare keyword and AI results separately with human judgments. |
| BR6 | Recruiters can ask follow-up questions about results. | Agree on permitted questions and how the Stage 2 chatbot cites evidence before acceptance. |

## 4. Scope and decisions

- **Stage 1.** Paste an English JD, extract and review criteria, process multiple text-based PDFs, assess them with local AI and display evidence, scores and ranks. The prototype also supports version comparison and review history.
- **Stage 2.** The team plans a chatbot. Its submission status and permitted questions remain open.
- **Exclusions.** Cover letters, OCR, automatic hiring or rejection, live applicant processing and recruitment system integrations are outside scope. Personal characteristics and experience unrelated to the JD carry no points.
- **Effect of changing weights.** An applicant who meets both required criteria and misses one preferred criterion scores 80.0 under 2:1 and 85.7 under 3:1. Comparing those scores across reports would mix a weighting change with any change in method. Apply a revised rubric to the entire job under a new version.

## 5. Measures of success

| Question | Measurement | Decision status |
|---|---|---|
| Does review take less time? | Alternate manual and assisted review across different CV sets of similar difficulty. Record elapsed time from JD preparation to final review and median time per CV. | Time target pending. Also count overlooked gaps in required evidence. |
| Can reviewers explain scores? | Divide credited criteria with traceable source locations by all credited criteria. Recalculate points and ranks independently. | Proposed target of 100% for both traceability and arithmetic. Report traceability as unavailable if no criterion earns points. |
| How closely do results match human judgments? | By role and method, compare mean absolute score error, false positives, false negatives and exact rank agreement including ties. | Set NFR5 thresholds before viewing results under the [verification procedure](../verification/verification.md). |
| Do presentation changes affect results? | Compare equivalent CVs written as paragraphs and lists. Also compare pairs in which only the display name changes. | Investigate each changed finding. These checks alone cannot establish fairness in real hiring. |

The earlier experiment matched 153 of 170 expected criterion decisions and 12 of 30 expected ranks. Recruiters therefore need access to lower-ranked CVs when using rank to organize their reading. [Earlier validation report](../experiments/fulljd-report.md)

Continue to the [SRS](SRS.md) and the [CP1 decisions](../verification/checkpoint.md).
