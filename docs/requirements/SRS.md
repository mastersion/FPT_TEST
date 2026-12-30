# Software Requirements Specification · CV evidence assessment

FPT TEAM 3 · Draft 0.1 · CP2 review · [BRD](BRD.md) · Original Notion requirements

The functional requirements (FR) and nonfunctional requirements (NFR) retain the team's identifiers. The acceptance criteria translate those requirements into proposed tests. EX identifies extensions from the local design and implementation. The implementation column reflects code inspection. See the [verification record](../verification/verification.md) for observed test results.

## 1. User stories

See the detailed [user stories and acceptance criteria](user-stories.md) for the US1–US5 scenarios and the proposed Stage 2 story US6.

| ID | User goal | Completion condition |
|---|---|---|
| US1 | As a recruiter, I want to check the rubric before scoring so only qualifications in the JD earn points. | I have checked source quotations, priority, minimum duration and weights, then approved one version. |
| US2 | As a recruiter, I want to compare several CVs and see which criteria each applicant supports. | I can distinguish extraction failure from a valid zero and identify different evidence gaps among tied applicants. |
| US3 | As a recruiter, I want to correct a finding and explain my decision. | I can compare the source, save my review and verify the change in the list and history. |
| US4 | As a recruiter, I want a revised criterion to apply to every CV for the job. | I can inspect the reassessed version and its predecessor separately. |
| US5 | As an evaluator, I want to measure the benefit of AI. | I have compared both methods' original results with human judgments on the same samples. |

## 2. Functional requirements and acceptance criteria

| ID · Business need | Expected behavior | Current implementation and gaps | Test |
|---|---|---|---|
| FR1 · BR1 | Preserve the English JD entered for a new job. Reject a draft request containing only whitespace. | Supported. Saving also requires a company and job title. | T1 |
| FR2 · BR1 | Extract required and preferred criteria with editable classifications and source quotations. Treat equivalent OR alternatives as one criterion. | The local model drafts the rubric. Reviewers must check compound conditions and subjective traits. | T1 |
| FR3 · BR2 | When a valid PDF and an empty PDF arrive for an approved job, assess the valid file and show the empty file's failure reason without ranking it. | Supported. DOCX and direct text entry are additional paths. | T2 |
| FR4 · BR2 | Local AI proposes one finding per CV and approved criterion. Missing or ambiguous evidence earns no automatic credit. | The server checks citations, negation and some numeric limits. Complex conditions still require review. | T3 |
| FR5 · BR3 | Award 3 points per required criterion and 1 per preferred criterion, once each. Normalize to 100 using the whole rubric. | Manual configuration is available. Drafts default to 2:1 and the server accepts other weights. | T4 |
| FR6 · BR2, BR3 | Show scores and missing required evidence in the comparison table. Distinguish credited criteria from reasons for withholding points in the detail view. | Status and individual findings are available. Grouped text summaries of strengths and gaps are proposed. | T4 |
| FR7 · BR4 | Let reviewers expand each supported finding to see the CV sentence and its location. Indicate when evidence is unavailable. | Extracted lines and excerpts are available. Reconstructing sentences across lines remains unverified. | T3 |
| FR8 · BR3 | Rank within one job and version. Equal raw points share a rank. The next rank equals one plus the number of higher-scoring applicants. | Supported. Filtering retains the overall rank. | T4 |
| FR9 · BR6 | Stage 2 proposal. Answer a question about a selected criterion with a citation and location from the selected version. Report missing evidence when appropriate. | Pending development. Question scope and submission requirements remain open. | T9 |

## 3. Constraints and quality requirements

| ID · Business need | Requirement | Verification |
|---|---|---|
| NFR1 · BR5 | After models and dependencies are installed, run without external APIs or a dedicated GPU server. | T7 blocks external network access and exercises local inference and retrieval. |
| NFR2 · BR1 | Use English JDs and CVs for acceptance. Preserve quotations when the interface language changes. | T1 and T2 compare English sources. The app does not enforce an input language. |
| NFR3 · BR5 | Use public JDs and public or team-created sample CVs only. | In T7, the operator checks sources and sample IDs. |
| NFR4 · BR4 | Keep every CV accessible. The system must never automatically make or transmit a hiring or rejection decision based on scores. | In T5, open and correct low-scoring CVs and those with missing required evidence. |
| NFR5 · BR5 | Compare keyword and AI scores against independent human scores. | T8 records samples, rubric, assessors, errors by method and agreed thresholds. Thresholds are pending. |

## 4. Extensions and invariants

- **EX1 · BR1 / US4.** Approval fixes criterion order, weights and evaluation method for the version. Adding a CV updates ranks while retaining existing scores. A revised rubric requires a new version and reassessment of all CVs for the job. Reject writes to older versions with HTTP 409. Test T6.
- **EX2 · BR4 / US3.** Retain automatic findings and human review history together. **Verified** requires a source line. A decision or line that differs from the automatic result requires a reason when the reviewer selects Verified or Follow up. Reverting to **Unreviewed** restores the automatic finding. Test T5.
- **EX3 · BR5.** A changed model identifier blocks new AI assessments under the existing version. Record extraction failures against the affected file. Roll back the current write on model failure. Tests T6 and T7.

## 5. Findings, scoring and ranking

Each criterion earns points once. An **Unreviewed** criterion earns provisional points only when the automatic finding passes validation. The latest human review takes precedence. **Verified** earns full points and **Follow up** earns zero. Both count toward review completion, so a **Reviewed** CV may still have unresolved required criteria.

**Team score** = 100 × credited points ÷ (3 × number of required criteria + number of preferred criteria).

The prototype uses the sum of the weights saved for the selected version. Every rubric contains at least one criterion. Display the score using Python's `round(value, 1)`. Rank by raw points, then use ascending submission number to order applicants within a tie.

For example, Django and HTML are required and Python is preferred. Evidence for Django and Python earns 4 of 7 points, or 57.1. The recruiter still needs to check HTML experience. A readable CV with no supported criteria receives zero. An extraction failure has a null score and no rank.

## 6. Acceptance boundaries

The [API specification](../design/api-data.md) defines file limits, model errors and review fields. At [CP2](../verification/checkpoint.md), agree on throughput, latency and acceptable score error against human judgments. Authentication and access controls between companies fall outside the single-user demo.
