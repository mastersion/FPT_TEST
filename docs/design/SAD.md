# Software Architecture Document · Local single-user assessment

Draft 0.1 · CP3 review · [SRS](../requirements/SRS.md) · [Architecture and flows](diagrams.md) · [Interfaces](api-data.md) · [Screens](ui-ux.md)

## 1. Deployment and boundaries

The recruiter opens the React app in a browser on one computer. FastAPI serves static files and the API from the same origin at `127.0.0.1:8123`. Ollama listens at `127.0.0.1:11434`. The local SQLite database stores application materials and review records. PostgreSQL belongs to a separate development environment. Notion supplies the team requirements during planning. The application runs independently of Notion.

The recruiter approves the rubric and verifies evidence. The model proposes criteria and quotations in a constrained format. The server validates citations and calculates scores and ranks. Follow the [run instructions](../archive/prototype-setup.md) when preparing a new environment.

## 2. Component responsibilities

| Component | Responsibilities | Requirements |
|---|---|---|
| App and Applicant (`frontend/src/main.tsx`) | Select the job and version, display totals, filter results and retain the selected CV number. Use the server's ranks. | FR6, FR8 |
| Editor and UploadPanel (`frontend/src/panels.tsx`) | Edit and approve the JD rubric, upload files sequentially and track progress. | FR1–FR3 |
| Detail and ReviewForm (`frontend/src/panels.tsx`) | Compare findings with sources, search for evidence and save reviewer decisions and reasons. | FR7, EX2 |
| FastAPI (`backend/app.py`) | Validate input and versions, manage write transactions, select the evaluation method and compute scores and ranks. | FR3, FR5, FR8, EX1–EX3 |
| Rule engine (`backend/engine.py`) | Extract document text, match keywords, aliases and explicit durations, and suggest similar evidence. | FR3, FR7, NFR5 |
| Local AI (`backend/local_ai.py`) | Structure JDs, assess CVs by criterion, identify the model and validate quotations. | FR2, FR4, FR7, NFR1 |
| Validation code (`validation/full_run.py`) | Run the earlier full-JD experiment on a separate sample. The independent human comparison has its own protocol. | NFR5 |

## 3. Architecture decisions and consequences

### D1 · Compare applications within a job and rubric version

Store the rubric once per version. Add a new CV only to the current version. When shared criteria change, create a version and reassess every CV for the job. Start fresh reviews because a criterion's position can change across versions. Deleting a CV removes its assessments and notes across all versions.

### D2 · Keep the evaluation method independent of scoring weights

An empty `engine` selects rule matching. An AI identifier combines the model name, digest and assessment logic revision. If the model changes, the server stops new AI writes for that version to preserve reproducibility.

Reviewers can set the FR5 weights of 3:1 in the current editor. If the team adds a dedicated mode, use one weighting function for draft generation, new rows, required/preferred changes and approval validation. Continue reading historical versions with their saved weights.

### D3 · Separate evidence retrieval from scoring

The model processes up to six criteria per request. The server filters candidate text using patterns for personal attributes and embedded instructions. For long documents, TF-IDF selects passages within a budget of roughly 7,500 characters. Automatic credit requires a supported finding with a quotation matching a single candidate and passing applicable checks for negation, duration and language levels. Repeated text in overlapping passages can leave a finding unverified.

When reviewers request similar evidence, the search combines TF-IDF with a cached E5 model. If E5 is unavailable, TF-IDF alone returns up to three suggestions. A selection affects the score only after the reviewer saves a decision.

### D4 · Commit uploads one file at a time

SQLite writes begin with `BEGIN IMMEDIATE`. Creating a rubric version and reassessing existing applications share one transaction. Model inference runs inside the write transaction, so long requests can block other writes. The database lock timeout is 60 seconds and the model request timeout is 180 seconds.

Run one demo batch at a time given the [earlier lock timeout](../experiments/fulljd-report.md). For higher throughput, consider preparing results outside the write transaction and rechecking the rubric version immediately before committing.

## 4. Failure handling and operational limits

| Situation | Current behavior and recovery | Residual risk |
|---|---|---|
| Scanned, encrypted or unreadable file | Save a failure row and reason. Continue with the next file. Register a replacement as a new submission. | Failed rows count toward the total number of applicants. |
| Model offline, changed or returning invalid output | HTTP 503 rolls back the current write. Restore the original model or approve a new version. | Earlier files may already be committed. |
| Stale editor | On HTTP 409, load the latest version and reconsider the edits. | Repeated review requests within one version lack a deduplication key. |
| Lost response | Reload the job and recent review history before retrying. | Uploading the same file again can create a duplicate. |
| Long documents or multiple employment periods | Indicate partial retrieval, check the original and correct findings as needed. | Combined periods, date ranges, team sizes and OR conditions may be missed. |

The app checks request origins and disables API response caching. It lacks user authentication. Pattern filters may leave identifying information in the text. Use only public or fictional data. Live deployment would require authentication, company-level authorization and verification of retention and backup deletion procedures.

## 5. Stage 2 proposal

Limit the initial FR9 chatbot to read-only questions about one criterion for the open job, version and CV. The server would read the selected assessment and its verified citation, then report missing evidence when appropriate. Score corrections would continue through the review form. Define the API after agreeing on permitted questions and whether delivery is mandatory.
