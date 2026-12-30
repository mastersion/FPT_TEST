# UI/UX design · Comparing CVs and checking evidence

Draft 0.1 · [SRS](../requirements/SRS.md) · Dashboard code (`frontend/src/main.tsx`) · Panel code (`frontend/src/panels.tsx`)

These wireframes build on the current job editor, comparison table and detail panel. The 3:1 weighting guidance, raw points and side-by-side summaries of strengths and gaps are proposed improvements. The figures come from the [temporary database test](../verification/verification.md).

## 1. Create a job · US1

```text
New job                                                         [Close]
Company   Demo                       Job title   Web Developer
JD        Required: Django, HTML. Preferred: Python.
Method    Rule match                                  [Generate rubric]

Criterion    Priority     Points    Minimum months    JD quotation
Django       Required        3             0          Django
HTML         Required        3             0          HTML
Python       Preferred       1             0          Python

[Add criterion]      Total 7 points     [Approve rubric and create job]
```

For the team demo, change each required criterion's default weight from 2 to 3. For the AI workflow, select the local model and check for missing criteria, OR alternatives and numeric limits in the source. Warn reviewers before regenerating a draft because regeneration replaces edits. Place the total next to the approval action.

## 2. Upload CVs · US2

```text
Add CV                                      Demo / Web Developer / v1
[Upload files]     A.pdf  B.pdf  C.pdf  D.pdf  E.pdf
Fictional English text-based PDFs · 10 MB and 50 pages per file
Processed  3 / 5                                       [Processing...]
```

Upload files sequentially. The processed count can include extraction failures. Disable duplicate submissions while processing. A reviewer can read the error on a failed row and submit a replacement PDF with extractable text. If inference stops, distinguish files already registered from those awaiting retry.

## 3. Comparison table · US2

```text
Demo / Web Developer   [v1 v]                   [View rubric]  [Add CV]
Applicants 5         Reviewed 0          Missing required evidence 3
[All] [Unreviewed] [In review] [Reviewed] [Failed]             [Search]

Rank  CV      Score   Supported        Missing required    Status
 1    A.pdf    85.7   Django, HTML     None                Unreviewed
 2    B.pdf    57.1   Django, Python   HTML                Unreviewed
 2    C.pdf    57.1   HTML, Python     Django              Unreviewed
 4    D.pdf    42.9   Django           HTML                Unreviewed
 -    E.pdf       -   Unable to extract text.              Failed
```

The summary counts cover the selected version. Search and status filters narrow the visible rows while preserving the overall ranks. Reviewers can search by name or CV number and compare the different required evidence missing from tied CVs. Exclude failed files from the missing-evidence count. Show criterion names and status text alongside visual indicators.

## 4. Review and correct a finding · US3

```text
CV-002 · B.pdf                       Provisional 4 / 7 points · 57.1
Missing required evidence    HTML

[-] Django · Required · 3 points             Automatically credited
    JD    Required: Django, HTML. Preferred: Python.
    CV    "Used Django and Python."               Page 1, line 1
    [Find similar evidence]     [Select a source line]
    ( ) Unreviewed     ( ) Verified     (x) Follow up
    Notes   Verify project context
                                                       [Save review]
[+] HTML     0 / 3
[+] Python   1 / 1
```

Keep the previous score of 57.1 visible until the review is saved. After the reviewer marks Django for follow-up and saves, B earns 1 of 7 points, scores 14.3 and moves to fourth place. C and D keep their scores, and D moves to third place. Keep B's CV number and history accessible after reordering. Selecting Unreviewed restores the automatic finding.

## 5. Transitions and proposed accessibility checks · US4

| State | Behavior and message |
|---|---|
| No CVs | Show “No CVs have been added yet” and an Add CV action. |
| Missing evidence | Show “No supporting evidence found” and allow manual source selection. Indicate when only selected passages of a long CV were assessed. |
| Missing correction reason | Show “Explain why you changed the decision or evidence” next to Notes. Preserve existing input. |
| Historical version | Identify the selected and latest versions. Hide editing, upload and deletion controls. |
| Version conflict | Show “The rubric has changed. Check the latest version” with a reload action. |
| Deletion | Explain that deletion removes the original, assessments and notes from every version. Give Cancel initial focus. |
| Narrow screen | Prioritize CV number, score and status. Place criterion details in an expandable section. |

Test the full workflow from opening a row to saving a review using only the keyboard. Return focus to the original row on close. Announce progress and errors to assistive technologies. Keep JDs, quotations and notes in their original language when the interface language changes.
