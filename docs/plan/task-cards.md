# Task cards

FPT TEAM 3 · Draft 0.1 · [Development plan](SDP.md) · [Work breakdown](WBS.md)

P01–P15 cover Stage 1. P16 is a Stage 2 proposal. Assignments and hours are estimates. Record actual results and evidence when each card meets its completion criteria.

<a id="p01"></a>

## P01 · Agree on acceptance criteria

WBS 1.1 · Lead Business analyst · Review Project manager · D1 · 4 hours · Requires None

US1.2 · US3.1 · US5.2 · T1, T3, T4, T8

- **Prepare** · Compare the [checkpoints](../verification/checkpoint.md) with the SRS. List decisions on 3:1 weights, multiline citations, alternatives and chatbot delivery.
- **Action** · Decide if the rule engine with aliases, duration and negation qualifies as the baseline. Select two assessors and set error, time, throughput and latency targets before disclosing results.
- **Done when** · Each decision has a reviewer, date and scope. Assign owners and review dates to open issues. Defer P13 if thresholds are missing.
- **Evidence** · Share the same CP1–CP3 decision log and evaluation protocol with P11 and P13.

<a id="p02"></a>

## P02 · Prepare English PDFs and rubrics

WBS 1.2 · Lead Team · Review Business analyst · D2–3 · 12 hours · Requires P01

US1.1 · US5.1 · US5.2 · T1, T7, T8

- **Prepare** · For each of [JD1–JD5](../verification/verification.md), include a clear match, shortfall, boundary case, equivalent phrase and ambiguous case. Prepare at least 25 CVs and a separate blank PDF.
- **Action** · Test JD1 client work versus consulting, JD2 alternative frameworks, JD3 at 35/36 months, JD4 degree equivalence and JD5 at 59/60 Java months with Hibernate checked separately.
- **Done when** · Log public sources, fictional CV IDs and order. Flag name-only and paragraph/list pairs. Keep development examples and the three built-in jobs separate.
- **Evidence** · Provide the manifest, originals, five 3:1 rubrics and interpretation notes. Withhold automated results from assessors.

<a id="p03"></a>

## P03 · Approve the job rubric

WBS 2.1 · Lead Frontend engineer · Review Business analyst · D2–3 · 8 hours · Requires P01

US1.1 · US1.2 · T1, T4, T6

- **Prepare** · Compare the Editor (`frontend/src/panels.tsx`) and both draft APIs with the English JD. Check weights after adding rows or changing priorities. Warn that regeneration replaces edits.
- **Action** · Confirm three points per required criterion and one per preferred criterion. If enforcement is approved, update drafting, editing and server validation together. Preserve historical 2:1 versions.
- **Done when** · Reject blank JDs, empty rubrics, duplicates and invalid quotes. Count English or Japanese once. Reopening preserves order, minimum months, weights and method.
- **Evidence** · Save draft differences, the unranked preapproval screen, HTTP 422 examples and the version response.

<a id="p04"></a>

## P04 · Handle PDF uploads and recovery

WBS 2.2 · Lead Backend engineer · Review Frontend engineer · D2–3 · 6 hours · Requires P01

US2.1 · T2

- **Prepare** · Send valid, blank, encrypted and valid PDFs through the file API (`backend/app.py`) and UploadPanel. Test at and above 10,000,000 bytes, 50 pages, 1,500 extracted lines and 60,000 characters.
- **Action** · Block duplicate submissions during processing. Explain extraction failures and continue. Distinguish saved, failed and unattempted files after interruption.
- **Done when** · Blank PDFs have a number and reason with no score or rank. A readable, unrelated CV ranks at zero. After a lost response, reload before retrying unsaved files.
- **Evidence** · Save sizes, IDs, recovery screens and boundary results. Recheck HTTP 503 interruptions in P10.

<a id="p05"></a>

## P05 · Validate AI findings and quotations

WBS 2.3 · Lead AI engineer · Review Backend engineer · D2–4 · 10 hours · Requires P01

US2.2 · US3.1 · T3

- **Prepare** · Test duration, negation and ambiguity in assess and check in local_ai.py (`backend/local_ai.py`). Compare each finding, reason, quote and location with its CV and criterion.
- **Action** · Test a sentence across two lines and repeated quotations. Apply CP2 context rules. Withhold automatic credit when the source cannot be located uniquely.
- **Done when** · Eighteen months falls short of 24. JavaScript alone earns no Java credit. Flag partial retrieval on long CVs. Return one finding per rubric item.
- **Evidence** · Compare unit tests (`tests/test_local_ai.py`) with live output and multiline PDF locations. Record text matching and qualification judgments separately.

<a id="p06"></a>

## P06 · Verify raw scores and ties

WBS 2.4 · Lead Backend engineer · Review Business analyst · D4 · 6 hours · Requires P03, P04

US1.2 · US2.3 · US4.1 · T4

- **Prepare** · Use the [API example](../design/api-data.md) and PDFs A–E in a temporary database. Award each criterion once. Include every saved weight in the denominator.
- **Action** · Round 100 × raw points ÷ total points to one decimal. Rank equals one plus the number with higher raw points. Order tied CVs by submission number.
- **Done when** · A–D score 85.7, 57.1, 57.1 and 42.9 with ranks 1, 2, 2 and 4. E has no rank. Meeting both alternatives earns credit once.
- **Evidence** · Compare expected points, score and rank with the API and regression tests (`tests/test_prototype.py`). Retain 80, 60 and 60 for the logistics example.

<a id="p07"></a>

## P07 · Show strengths and gaps for tied CVs

WBS 3.1 · Lead Frontend engineer · Review Business analyst · D5–6 · 8 hours · Requires P06

US2.2 · US2.3 · T4

- **Prepare** · Add the server’s points field to the CV type (`frontend/src/types.ts`). Show earned and total points, supported items and missing required criteria in Applicant (`frontend/src/main.tsx`) and Detail.
- **Action** · Use the current ok value and rubric order. Count failures in total submissions and exclude them from missing evidence counts. Preserve server ranks during search.
- **Done when** · B and C share second at 4/7 and 57.1. B lacks HTML evidence and C lacks Django evidence. Filtering to B preserves rank 2. A–E yield five submissions and three with required gaps.
- **Evidence** · Capture full, filtered, failed and narrow views. Names and status must be readable without color or hover.

<a id="p08"></a>

## P08 · Verify sources and correction history

WBS 3.2 · Lead AI engineer · Review Frontend engineer · D5 · 4 hours · Requires P05, P06

US3.1 · US3.2 · T3, T5

- **Prepare** · Check the JD quote, B’s CV sentence, page and line in ReviewForm (`frontend/src/panels.tsx`). Inspect the score after selecting evidence and before saving. Open a zero-score CV.
- **Action** · Expect 422 for Verified without a source or a changed automatic decision or location without a reason. Save Follow up for B’s Django finding with a reason.
- **Done when** · B moves to fourth at 1/7 and 14.3. D moves to third. B retains its ID. Unreviewed restores 57.1. The automatic finding, reasons and timestamps remain visible.
- **Evidence** · Save both screens, rejection responses and the history array. Check that low ranks trigger no hiring decision or notice.

<a id="p09"></a>

## P09 · Add a late CV and reassess the job

WBS 3.3 · Lead Backend engineer · Review AI engineer · D6 · 6 hours · Requires P08

US4.1 · US4.2 · T4, T6

- **Prepare** · After restoring B, add F with all three criteria to v1. Follow the [version flow](../design/diagrams.md) to change a shared weight and approve v2.
- **Action** · Try editing, uploading and deleting in v1. Simulate model failure during the next reassessment. Test deletion on a separate temporary copy.
- **Done when** · F ranks first at 100 and A second at 85.7. Reviews stay in v1. Stale writes return 409. A failed version remains unpublished and prior results stay readable.
- **Evidence** · Compare counts, scores and histories by version. Log 409 and rollback. Confirm deletion removes one CV across versions and preserves other CVs and the rubric.

<a id="p10"></a>

## P10 · Demonstrate offline operation and recovery

WBS 3.4 · Lead Backend engineer · Review AI engineer · D7 · 6 hours · Requires P02, P09

US5.1 · US4.1 · T6, T7

- **Prepare** · Follow [setup instructions](../archive/prototype-setup.md). Block external traffic while allowing loopback. Draft, assess and search using a public JD and fictional PDFs separate from P11.
- **Action** · Run without a dedicated GPU server. Test TF-IDF without E5. Stop the demo model or change its identifier and request another assessment.
- **Done when** · A 503 stops the batch and rolls back the current write. Earlier files and results remain readable. After recovery retry only unsaved items.
- **Evidence** · Record the environment, model name, digest, logic revision, network isolation, runtime, submission lists before and after 503, and retry outcome.

<a id="p11"></a>

## P11 · Establish independent human judgments

WBS 4.1 · Lead QA pair · Review Business analyst · D4–6 · 16 hours · Requires P02, P03

US5.2 · T8

- **Prepare** · Two assessors separately read identical approved rubrics and PDFs under the [comparison protocol](../verification/verification.md). Hide scenario labels, the other reviewer’s judgments and automated results.
- **Action** · Record credit, quote, location and rationale for each job, CV and criterion. Preserve both originals and reconcile disagreements against the source. Define exclusions in advance.
- **Done when** · Both records cover all samples. Freeze consensus and exclusions before viewing automated results. Reassign compromised samples to an independent assessor.
- **Evidence** · Retain both sets of labels, consensus, exclusions and freeze time. Estimate eight hours per assessor, 16 total.

<a id="p12"></a>

## P12 · Test the review workflow and accessibility

WBS 4.2 · Lead Frontend engineer · Review Business analyst · D7 · 6 hours · Requires P07, P09

US1–US4 · T1–T6

- **Prepare** · Check the [screen design](../design/ui-ux.md) and P05 citations. Use only the keyboard in a separate rule-based job to approve, upload, compare ties, correct and inspect versions.
- **Action** · Switch between English and Korean. Test a narrow screen, preserve inputs on errors and return focus to the original row when closing details.
- **Done when** · Originals, quotes and notes stay intact. Assistive technology announces progress and errors. Older versions are read-only. A 409 offers reload. Cancel receives initial deletion focus.
- **Evidence** · Record expected and actual T1–T6 outcomes, screenshots and build results. Link P05 live model evidence.

<a id="p13"></a>

## P13 · Collect original keyword and AI results

WBS 4.3 · Lead AI engineer · Review Backend engineer · D8 · 8 hours · Requires P10, P11, P12

US5.2 · T8

- **Prepare** · Confirm the P11 reference is frozen. Create two jobs per role with identical JDs, ordered criteria, weights, aliases, minimum months and PDF order. Use the P01 baseline.
- **Action** · Fix the model identifier. Preserve both outputs before corrections. Alternate manual and assisted review on separate sets of comparable difficulty for timing.
- **Done when** · For each method, reconcile submitted files with successes, failures and pending items. Verify empty review histories. Separate extraction errors from model interruptions.
- **Evidence** · Save settings, order, findings, citations, raw points, ranks, processing and review times by run ID. Keep the [earlier 2:1 study](../experiments/fulljd-report.md) separate.

<a id="p14"></a>

## P14 · Compare errors, ranks and review time

WBS 4.4 · Lead Business analyst · Review AI engineer · D9 · 6 hours · Requires P13

US5.2 · T8

- **Prepare** · Use the same comparable CVs per job for human, keyword and AI ranks. Report extraction failures and unresolved totals separately, with counts and reasons.
- **Action** · Average absolute differences from unrounded human scores. Count false positives and negatives by criterion. Divide exact rank matches, including ties, by comparable CVs.
- **Done when** · Report denominators by role and method, totals, the difference in mean absolute errors, total time, median time per CV and missed required gaps. Mark zero denominators unavailable.
- **Evidence** · Compare results with preset targets. Investigate changes in name-only or layout-only pairs. Limit conclusions to the sample.

<a id="p15"></a>

## P15 · Review the CP4 acceptance package

WBS 4.5 · Lead Project manager · Review Team · D10 · 4 hours · Requires P14

US1–US5 · T1–T8

- **Prepare** · Group code version, environment, JD and PDF list, rubrics, model ID, original outputs, labels, screens and report by run ID. Update the [verification record](../verification/verification.md).
- **Action** · Have a second person reproduce A–E and B’s correction, then recompute a sample score and rank. Assign each defect a card, owner and review date.
- **Done when** · T1–T8 have expectations, observations, evidence and decisions. Defer approval for failed required tests or open thresholds. Repeat affected and regression tests under a new run ID.
- **Evidence** · Enter reviewers, date, decision, rationale and evidence location in the [approval log](../verification/checkpoint.md). Limit approval to public or fictional demo data.

<a id="p16"></a>

## P16 · Define questions about one criterion

WBS 5.1 · Lead Business analyst · Review Project manager · Stage 2 · Hours TBD · Requires Scope agreed

US6 · T9

- **Prepare** · Use [SAD section 5](../design/SAD.md) to agree on mandatory delivery and supported questions. Exclude this proposal from Stage 1 effort.
- **Action** · If approved, design a read-only interface scoped to the selected job, version, CV and criterion. Keep corrections in the review form.
- **Done when** · For B, a Django question returns “Used Django and Python.” with its location. An HTML question reports missing evidence. Cite no other CV and leave scores and history unchanged.
- **Evidence** · Document question scope, a draft API and T9 cases. Estimate effort and assign implementation once the team approves scope.
