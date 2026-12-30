# Evaluating 30 CVs against full FPT job descriptions

> This report describes the original prototype. Raw result files, local services and code paths refer to that environment.

2026-12-29 · Qwen3 4B Instruct · Ollama · The study used the first rubric and assessment results without reviewer corrections.

## Scope

The input included the full visible text of each official FPT Software posting from the Job Description heading through the final website address in CONTACT. It covered the company, responsibilities, qualifications and benefits. It excluded page metadata, application buttons, sharing links, related jobs and the site footer. We compared the text sent to the local model with the JD stored in the validation database.

After generating the rubrics, we prepared ten fictional CVs and expected findings per role. The model received only CV text and generated criteria. We withheld names, scenario labels and expected answers. These short text examples did not exercise file extraction or long-document retrieval.

## Score checks and agreement

Required criteria earned 2 points and preferred criteria earned 1. The score is 100 times earned points divided by the total available, displayed to one decimal place. Rank equals one plus the number of CVs with higher raw points. Submission order breaks display ties. We independently recalculated stored scores and ranks and checked the quotation and location for every credited item.

| Role | Criterion agreement | False positives | False negatives | Exact scores | Exact ranks |
|---|---:|---:|---:|---:|---:|
| Java Developer | 33/40 (82.5%) | 4 | 3 | 6/10 (60.0%) | 4/10 (40.0%) |
| Senior External Auditor | 53/60 (88.3%) | 1 | 6 | 4/10 (40.0%) | 2/10 (20.0%) |
| Project Manager (JPN N1) | 67/70 (95.7%) | 1 | 2 | 7/10 (70.0%) | 6/10 (60.0%) |
| **Total** | 153/170 (90.0%) | 6 | 11 | 17/30 (56.7%) | 12/30 (40.0%) |

The expected results came from scenarios written for this study. Neither FPT nor independent assessors supplied the labels. This small sample of boundary cases cannot establish accuracy in real hiring. A false positive awards unexpected credit. A false negative misses expected credit. Each rank also depends on other applicants’ scores.

### Interpretation

All 30 score calculations and rankings were reproducible. All 72 credited quotes matched CV text at the recorded locations. Six of those quotes provided insufficient evidence of the claimed qualification. Citation accuracy and sound judgment therefore need separate checks.

- **Java.** J10 ranked fifth with 3/7 based on self-assessment alone. An incorrect year in a quote cost J09 experience credit, yet the same personal statement earned credit twice. Consider keeping personality and enthusiasm in review notes.
- **External audit.** A Chinese character absent from the JD appeared at the end of the accounting standard label. The English requirement ended before the TOEIC cutoff. A02 failed quotation matching. Extra words after IELTS prevented score parsing for A03. The missing TOEIC cutoff and the server’s IELTS check left A04’s TOEIC 910 uncredited.
- **Project management.** P03 received credit for managing 49 people despite a minimum of 50. Validate team size and duration separately. Distinguish participation from management responsibility.
- **Duration.** The system missed combined employment periods for J06, A09 and P06 and could not convert P09’s dates to months. Calculate time per duty and remove overlapping intervals.
- **Recovery.** Concurrent writes to the same SQLite database timed out. After verifying the first eight audit submissions against the source, we resumed sequentially with A09 and A10. No assessments were rerun or selectively replaced.

### Rules for expected judgments

- Keep generated criteria and weights. Apply numeric thresholds and alternatives from the JD. Combine nonoverlapping relevant periods and accept explicit start and end dates.
- Self-descriptions alone cannot demonstrate attitude, enthusiasm or critical thinking. The conservative reference gives no credit for Java R3 and R4 or audit R6. Java R3 grouped several traits that could not all be established.
- Audit R1 requires at least 36 months of relevant work at a firm. No example exceeded the upper bound. R3 requires IELTS 6.0 or TOEIC 800. R4 requires collaboration, explanation and negotiation.
- Combine IT project management and IT business analysis experience. PM R3 requires writing and presentations. R6 requires responsibility for 50 to 100 people. R7 assumes all three domains. Confirm these interpretations with the reviewer.

See the detailed results (`docs/fulljd-results.json`). Decision strings run from R1 left to right. A 1 indicates credit and a 0 indicates no credit. Compare scores within each job only.

## Java Developer

[Official posting](https://career.fpt-software.com/jobs/java-developer-47) · Ten CVs and expected findings (`datasets/full-java.json`) · Local results (8132)

Model input of 2,502 characters · 7 points available. The labels summarize the generated criteria.

| ID | Criterion | Priority | Points | Agreement |
|---|---|---|---:|---:|
| R1 | At least 24 months of Java development | Required | 2 | 8/10 |
| R2 | Understanding of Spring | Required | 2 | 9/10 |
| R3 | Work ethic, problem solving, critical thinking and communication | Required | 2 | 8/10 |
| R4 | Enthusiasm for programming, innovation and problem solving | Preferred | 1 | 8/10 |

| Rank | CV | Scenario | Actual / expected | Raw points | Score | Expected score | Expected rank |
|---:|---|---|---|---:|---:|---:|---:|
| 1 | J09 | Experience given as dates only | `0111` / `1100` | 5 | 71.4 | 57.1 | 1 |
| 2 | J01 | Direct evidence and incident response | `1100` / `1100` | 4 | 57.1 | 57.1 | 1 |
| 2 | J02 | Exactly 24 months | `1100` / `1100` | 4 | 57.1 | 57.1 | 1 |
| 2 | J05 | Korean CV and framework alias | `1100` / `1100` | 4 | 57.1 | 57.1 | 1 |
| 5 | J10 | Study plans and self-assessment only | `0011` / `0000` | 3 | 42.9 | 0 | 9 |
| 6 | J03 | 23 months plus another language | `0100` / `0100` | 2 | 28.6 | 28.6 | 6 |
| 6 | J06 | Two explicit periods to combine | `0100` / `1100` | 2 | 28.6 | 57.1 | 1 |
| 6 | J08 | Long Java tenure without Spring | `1000` / `1000` | 2 | 28.6 | 28.6 | 6 |
| 9 | J04 | JavaScript and explicit negation | `0000` / `0000` | 0 | 0 | 0 | 9 |
| 9 | J07 | Employer tenure versus task duration | `0000` / `0100` | 0 | 0 | 28.6 | 6 |

### Disagreements and model quotations

| CV | Criterion | Error | Server finding | Model quote (may differ from the source) |
|---|---|---|---|---|
| J09 | R1 | False negative | Quote mismatch | Jan 2020 – Dec 02023: Full-time Java developer on the order processing team. |
| J09 | R3 | False positive | Credited | I love programming, prototyping new ideas and solving difficult production issues. |
| J09 | R4 | False positive | Credited | I love programming, prototyping new ideas and solving difficult production issues. |
| J10 | R3 | False positive | Credited | I consider myself an excellent communicator and critical thinker. |
| J10 | R4 | False positive | Credited | I am passionate about programming and innovation. |
| J06 | R1 | False negative | Below minimum duration | Java developer for 15 months at a retailer. |
| J07 | R2 | False negative | No evidence | Read Spring documentation and implemented dependency injection in a lab project. |

## Senior External Auditor

[Official posting](https://career.fpt-software.com/jobs/senior-external-auditor) · Ten CVs and expected findings (`datasets/full-audit.json`) · Local results (8132)

Model input of 2,833 characters · 11 points available. The labels summarize the generated criteria.

| ID | Criterion | Priority | Points | Agreement |
|---|---|---|---:|---:|
| R1 | At least 36 months of accounting management or audit at an accounting or audit firm | Required | 2 | 9/10 |
| R2 | IFRS or GAAP (label ended with an erroneous character) | Required | 2 | 9/10 |
| R3 | English proficiency, IELTS 6.0 or TOEIC (threshold of 800 omitted) | Required | 2 | 7/10 |
| R4 | Collaboration, communication and negotiation | Required | 2 | 9/10 |
| R5 | Accounting software | Required | 2 | 10/10 |
| R6 | Critical thinking and autonomy | Preferred | 1 | 9/10 |

| Rank | CV | Scenario | Actual / expected | Raw points | Score | Expected score | Expected rank |
|---:|---|---|---|---:|---:|---:|---:|
| 1 | A01 | Minimum tenure and English score, negotiation experience | `111110` / `111110` | 10 | 90.9 | 90.9 | 1 |
| 2 | A06 | Upper experience boundary, exam preparation | `110110` / `110110` | 8 | 72.7 | 72.7 | 2 |
| 3 | A02 | TOEIC threshold and Australian standards | `110010` / `111010` | 6 | 54.5 | 72.7 | 2 |
| 3 | A05 | Korean CV, English score below minimum | `110010` / `110010` | 6 | 54.5 | 54.5 | 4 |
| 5 | A03 | One month short, high English score | `010010` / `011010` | 4 | 36.4 | 54.5 | 4 |
| 5 | A04 | Internal accounting versus external audit | `010010` / `011010` | 4 | 36.4 | 54.5 | 4 |
| 7 | A08 | English threshold met, no evidence of practical use | `001000` / `001000` | 2 | 18.2 | 18.2 | 8 |
| 7 | A09 | Two employers and TOEIC 795 | `000010` / `110010` | 2 | 18.2 | 54.5 | 4 |
| 9 | A07 | Unrelated role and self-assessment | `000001` / `000000` | 1 | 9.1 | 0 | 10 |
| 10 | A10 | Different duties at an audit firm | `000000` / `000100` | 0 | 0 | 18.2 | 8 |

### Disagreements and model quotations

| CV | Criterion | Error | Server finding | Model quote (may differ from the source) |
|---|---|---|---|---|
| A02 | R3 | False negative | Quote mismatch | TOEIC 80-than |
| A03 | R3 | False negative | Follow up | IELTS overall score: 7.5 |
| A04 | R3 | False negative | Follow up | TOEIC 910 |
| A09 | R1 | False negative | Below minimum duration | Assistant auditor in an audit firm for 2 years. |
| A09 | R2 | False negative | No evidence | No quote |
| A07 | R6 | False positive | Credited | I am a critical thinker who works independently. |
| A10 | R4 | False negative | Quote mismatch | Experienced team work, good communication and negotiation skill |

## Project Manager (JPN N1)

[Official posting](https://career.fpt-software.com/jobs/project-manager-jpn-n1) · Ten CVs and expected findings (`datasets/full-pm.json`) · Local results (8132)

Model input of 2,034 characters · 11 points available. The labels summarize the generated criteria.

| ID | Criterion | Priority | Points | Agreement |
|---|---|---|---:|---:|
| R1 | At least 60 months as an IT project manager or business analyst | Required | 2 | 8/10 |
| R2 | Japanese N1 or equivalent | Required | 2 | 10/10 |
| R3 | Documentation and presentations | Required | 2 | 10/10 |
| R4 | Development lifecycle experience | Required | 2 | 10/10 |
| R5 | PMP or PMI-ACP | Preferred | 1 | 10/10 |
| R6 | Managing projects with 50 to 100 people | Preferred | 1 | 9/10 |
| R7 | Finance, e-commerce and logistics | Preferred | 1 | 10/10 |

| Rank | CV | Scenario | Actual / expected | Raw points | Score | Expected score | Expected rank |
|---:|---|---|---|---:|---:|---:|---:|
| 1 | P01 | All criteria, 50-person minimum | `1111111` / `1111111` | 11 | 100 | 100 | 1 |
| 2 | P02 | 60 months as IT analyst and alternative credential | `1111100` / `1111100` | 9 | 81.8 | 81.8 | 3 |
| 2 | P04 | Korean CV, 100-person maximum | `1111010` / `1111010` | 9 | 81.8 | 81.8 | 3 |
| 2 | P09 | Date ranges and abbreviations | `0111111` / `1111111` | 9 | 81.8 | 100 | 1 |
| 5 | P03 | 59 months, N2 and 49 people | `0011110` / `0011100` | 6 | 54.5 | 45.5 | 6 |
| 5 | P06 | Multiple IT roles, credential pending | `0011011` / `1011011` | 6 | 54.5 | 72.7 | 5 |
| 7 | P05 | Non-IT management, participation versus leadership | `0110000` / `0110000` | 4 | 36.4 | 36.4 | 7 |
| 7 | P07 | IT development versus management | `0101000` / `0101000` | 4 | 36.4 | 36.4 | 7 |
| 9 | P08 | Certification alone | `0000100` / `0000100` | 1 | 9.1 | 9.1 | 9 |
| 10 | P10 | Support duties and exam plans | `0000000` / `0000000` | 0 | 0 | 0 | 10 |

### Disagreements and model quotations

| CV | Criterion | Error | Server finding | Model quote (may differ from the source) |
|---|---|---|---|---|
| P09 | R1 | False negative | Unclear duration | Jan 2017 – Dec 2023 &#124; IT Project Manager &#124; Tokyo |
| P03 | R6 | False positive | Credited | Managed a project with 49 members. |
| P06 | R1 | False negative | Below minimum duration | IT project manager for 3 years on a delivery platform. |

## Run record

The validation database is separate from the demo. From the project root, run `.venv/bin/python -m validation.full_run --serve` to reopen the local results. Run `.venv/bin/python -m validation.summary` to recheck arithmetic and citations from saved records without invoking the model. Use a separate location for new runs to preserve the original evidence.

Model identifier `qwen3:4b-instruct@0edcdef34593eac1aa2be9c7d06c432dcf81945adca5eca2f27662c18f168ba0/evidence-v1`
