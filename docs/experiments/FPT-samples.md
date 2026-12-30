# FPT Software sample library

> This report describes the original prototype. Raw result files, local services and code paths refer to that environment.

Select **FPT samples**, choose a posting, then **Generate rubric**. Check the JD quotes, weights, experience minimums and required/preferred labels. Leave **Evaluate three fictional CVs on approval** selected and click **Approve rubric and create job**. Open an applicant to inspect the highlighted citation and switch to **CV text** to compare it with the original. Corrections require a source line for credit and a note when changing the automated decision.

Local dataset (`datasets/fpt.json`) · Integration tests (`tests/test_local_ai.py`)

These are English adaptations of selected qualifications, retrieved December 29, 2026. They omit other requirements and duties and may include closed postings. The sample CVs, suggested weights and expected results are illustrative. They do not represent FPT's screening policies or applicants.

| Official source | Posted | Selected scope | Expected scores by demo CV |
|---|---|---|---|
| [Java Developer](https://career.fpt-software.com/jobs/java-developer-47) | 2026-01-14 | Java 24+ months, Spring | A 100 · B 50 · C 0 |
| [Senior External Auditor](https://career.fpt-software.com/jobs/senior-external-auditor) | 2026-12-23 | IFRS or GAAP, accounting software, English | D 100 · E 66.7 · F 0 |
| [Project Manager (JPN N1)](https://career.fpt-software.com/jobs/project-manager-jpn-n1) | 2026-05-03 | Japanese N1, software lifecycle, preferred certification | G 100 · H 40 · I 0 |

For example, Demo B shows 18 months of Java programming and use of Spring Boot. The minimum is 24 months, so only the second criterion receives 2 points, or 50% of 4. Both required and preferred items count toward the denominator. No automatic acceptance or rejection is made.

## Reproducible check

Start Ollama locally as described in the [README](../archive/prototype-setup.md). Run the following from the project root. The tests create isolated temporary SQLite files and do not write to the demo database.

```sh
FPT_LIVE=1 .venv/bin/python -m pytest -q tests/test_local_ai.py
```

The test compares fixed examples with expected outcomes. It does not estimate general accuracy. With Qwen3 4B Instruct (Ollama digest prefix 0edcdef34593), one earlier phrasing about other jurisdictions' GAAP caused the model to reject Australian GAAP for Demo E. Explicitly naming the Australian example resolved that case. Check alternatives, abbreviations, dates, ambiguous wording, and similar skills manually. An actual quote alone does not prove that the model correctly interpreted it.
