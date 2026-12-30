# FPT AI · Job-based CV assessment across industries

**A recruiter enters a job description (JD). AI applies one rubric to all CVs for that job and shows the evidence for each criterion and each CV’s rank.** The recruiter checks the original documents and makes the hiring decision.

This original MVP brief records the initial requirements, features and acceptance criteria. Its logistics example uses 2:1 weights. See the [current SRS](../requirements/SRS.md) for the team’s 3:1 acceptance criteria and the [README](prototype-setup.md) for setup.

## 1. Users and goals

Recruiters at companies of any size or industry need consistent criteria and a way to find experience described in a few words. The review screen should show which criteria applied to all applicants, where each point came from and what needs clarification.

Compare applications only within one company, job and rubric version. Assess a CV submitted to several jobs independently for each JD. Keep scores and review history separate.

Distinguish industry from role. Accounting and production at a manufacturer require different rubrics. If the accounting JD requires monthly close experience, count equivalent retail work unless the JD specifies an industry.

## 2. Workflow and core features

Enter JD → review and approve the draft rubric → upload CVs → assess criteria → compare ranks → inspect sources and save findings.

| ID | MVP feature | Acceptance criterion |
|---|---|---|
| F01 | JD analysis and approval | Propose criteria with JD quotations. Let the recruiter fix omissions and duplicates, approve the conditions and reopen the same version. |
| F02 | Batch intake | Assign each text PDF or DOCX a submission number. Distinguish waiting, processing, complete and failed states. Continue after a file fails. |
| F03 | Extraction | Keep single words, bullets, lists and table cells. Record PDF pages and item order or DOCX paragraphs, rows and columns. Explain how to resubmit scanned, encrypted or unsupported files. |
| F04 | Assessment | Return one finding per approved criterion for each completed CV. Trace the JD quote, CV evidence and location, weight, points and rationale. |
| F05 | Comparison | Use one row per CV and one column per common criterion. Show rank, score, missing required evidence, processing state, review progress and links to originals. |
| F06 | Review records | Store Unreviewed, Verified or Follow up and notes by criterion. Distinguish AI findings, correction reasons, times and versions. Keep prior records accessible after reassessment. |
| F07 | Deletion | Confirm scope and remove the CV original, extracted text, search vectors, results and notes. Preserve other CVs and the common rubric. |
| F08 | Ranking | Rank only completed assessments in the same version. Apply the rules below to ties, later submissions, corrections and criteria changes. |

## 3. Build a shared rubric from the JD

### 3.1 Entry and approval

1. Enter company, job title and JD. Industry is optional. Allow new industries and roles without a dedicated dictionary or model.
2. Extract responsibilities, qualifications and preferences. Exclude company descriptions, benefits and hiring steps from scoring. A responsibility alone does not establish a mandatory experience requirement.
3. Link each criterion to its source and location. Merge duplicates and separate independent conditions. Keep alternatives such as English or Japanese in a single criterion.
4. Leave ambiguous priority or duration for the recruiter to clarify or retain as a note. Avoid inferring traits such as willingness to collaborate from writing style.
5. Lock the rubric after approval of at least one positively weighted criterion. Withhold rankings until approval. Revise the JD before introducing a new condition.

### 3.2 Rubric fields

| Field | Example |
|---|---|
| Job, JD version, rubric version, criterion ID | Warehouse inventory control, JD v1, rubric v1, R02 |
| JD source and location | Qualifications, line 2, “At least one year of receiving and dispatch experience required” |
| Type, priority, weight | Experience, required, 2 points |
| Acceptable evidence | Receiving and dispatch work and its associated duration |
| Comparison and unit | At least 12 months |
| Aliases and exceptions | Accept equivalent wording for inbound and outbound operations. Exclude general warehouse tenure. |

Types include duties, tools, skills, equipment, experience, credentials, licenses, education, languages and outcomes. Review new types by entering the JD text and conditions directly. Use industry and role to interpret terms.

### 3.3 Additional CVs, corrections and full reassessment

- **Additional CVs.** Apply the existing rubric and judgment rules regardless of order, other applicants’ wording or score distribution. Fix retrieval settings and reference data so that new submissions cannot change existing findings.
- **Individual corrections.** Correct overlooked or misinterpreted evidence under existing criteria. Record the source location and reason. Recalculate that CV’s score and overall ranks. Keep weights common to all CVs.
- **Shared changes.** A change to the JD, weights, conditions, aliases or decision logic requires a new version and full reassessment. Mark previous ranks as historical. Publish new ranks and a failure count once every application has completed or failed. Retain previous reviews without applying them automatically to changed criteria.

## 4. Find evidence in short CVs

- A single word is valid input. Split lists into items while preserving links among department, role, duties, duration, numbers and units. Keep table headers, sections and project context.
- Match names and approved aliases first. Normalize case and spacing while preserving grades, numbers and meaningful symbols. Use TF-IDF and multilingual-e5-base to retrieve short phrases. Similarity orders suggestions only.
- Compare duration and results only for the relevant duty. Normalize units and count overlapping periods once. Flag ambiguous negation, subjects, table order or links between duties and time for follow-up.
- Give provisional credit when the source supports every condition of a criterion. Distinguish absent information, explicit shortfalls and uncertainty. Track extraction failures as processing errors.

### 4.1 Examples by role

| Role | JD requirement | Short CV entry | Expected judgment |
|---|---|---|---|
| Accounting | Monthly close | Retail company, monthly close owner | Count for a manufacturer unless the JD limits industry. |
| Accounting | Monthly close | Month-end closing, vouchers | Check context and approved synonyms. |
| Retail operations | One year of ordering | Three years in store, six months ordering | Count six months. |
| Warehouse | Forklift operation | Forklift listed under skills | Verify operation and licensing separately. |
| Production | Two years of equipment inspection | Four years in production, six months inspecting | Report six months and the shortfall. |
| Logistics | One year of receiving and dispatch | Inbound and outbound operations, 12 months | Accept the approved alias at the threshold. |
| Sales | Individual annual sales of KRW 100 million | Team sales of KRW 200 million | Ask about individual results. |
| Customer service | English or Japanese support | Both languages | Award once. |
| Education | Curriculum design | Three years of teaching | Teaching alone does not establish design work. |
| Cooking | Specified culinary certificate | Preparing for the exam | Distinguish preparation, training and certification. Flag missing proof of award. |
| Software | Three years of Python API development | Four years of Java, one year of Python APIs | Count one relevant year and report the shortfall. |

## 5. Scores and ranks

**Evidence score = 100 × credited points ÷ total approved rubric points.**

- The initial proposal assigned 2 points to required criteria and 1 to preferred criteria. Apply approved weights to the whole job. Include unsupported criteria in the denominator.
- Unreviewed criteria receive provisional credit only for explicit evidence. Verified earns full weight and Follow up earns zero. Distinguish provisional results from completed reviews.
- Award each criterion once. Give no bonus for length, formatting or unrelated experience. Show missing required evidence separately.
- Sort by descending unrounded score. Equal scores share rank, ordered by submission number. Show waiting, processing and failed submissions separately with reasons.
- Keep every CV accessible. Scores describe evidence coverage. The system neither predicts acceptance probability nor makes hiring decisions.

### 5.1 Warehouse inventory example

The JD requires inventory counts and at least one year of receiving and dispatch. Returns processing is preferred. All CVs share a five-point denominator.

| Rank | CV summary | Inventory (2) | Receiving and dispatch, 1 year (2) | Returns (1) | Score |
|---|---|---:|---:|---:|---:|
| 1 | A · Inventory counts, 18 months of receiving and dispatch | 2 | 2 | 0 | 80 |
| 2 | B · Inventory counts, returns | 2 | 0 | 1 | 60 |
| 2 | C · Two years of receiving and dispatch, returns | 0 | 2 | 1 | 60 |

Ask B about receiving and dispatch experience and duration. Ask C about inventory counts. Zero means the CV lacks verified evidence for that criterion. Extraction failures receive a reason and no score.

## 6. Data and operating conditions

- Separate jobs, rubrics, terms, CVs and reviews by company. Record JD, rubric, rule and model versions, criterion IDs, source text and locations, normalized values and units, decision source and points.
- Exclude names, contact information, photos, age and gender from search and scoring. Use fictional data locally for the first demo. Keep original and extracted text out of external services and logs.
- Before processing real applications, verify authentication, permissions by company and job, retention periods and backup deletion.

## 7. Integration tests and follow-up work

| Test | Expected result |
|---|---|
| JD analysis | Extract two required and one preferred criterion from section 5.1. Cite each one and introduce no additional tools or credentials. |
| Consistency | Submit A, B and C individually in a different order. Expect 80, 60 and 60 with the same criterion IDs and five-point denominator. Later CVs preserve existing scores. |
| Full reassessment | Raise returns from 1 to 2 points. All three tie at 4/6 in a separate version. |
| Correction | Assume B’s CV also states 18 months of receiving and dispatch that AI missed. With the original weights, correction raises only B to 100. |
| Industry and role | Separate accounting and production at one company. Accept equivalent work across industries. Support new jobs through approval and ranking without code changes or retraining. |
| Input form | Keep scores stable across lists, tables and prose. Assess valid PDFs and English DOCX files. Request replacement scans with extractable text. |
| Data isolation | Keep another company’s aliases and CVs out of findings and queries. Verify notes after reload and other records after deleting one CV. |

Compare reviewer labels by role and language, including Korean, English and mixed text. Measure omitted JD criteria, correct evidence in the top three suggestions, incorrect evidence, time and omissions relative to manual review. Set supported formats, languages, throughput, quality and latency targets after reviewing samples and expected volume.

Leave OCR, results export and recruitment system integration for later work.
