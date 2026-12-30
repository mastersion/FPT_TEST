# Running the original prototype

> These instructions describe the original implementation. They require its source checkout, dependencies and local test fixtures. The public documentation repository alone cannot run the application.

Use an English job description (JD) or one of the [three FPT Software examples](../experiments/FPT-samples.md) to approve a rubric, assess fictional CVs, compare rankings, inspect evidence and correct findings. This local prototype supports one user. Use public or fictional data only. Authentication, company-level access controls and procedures for personal data are pending.

[Project intent](../project-intent.md) · [User stories](../requirements/user-stories.md) · [Design](../design/SAD.md) · [Development plan](../plan/SDP.md) · [Work breakdown](../plan/WBS.md) · [Task cards](../plan/task-cards.md)

## Local setup

On a new Mac, install Ollama with `brew install ollama`. Start the local server in one terminal if it is not already running.

```sh
OLLAMA_HOST=127.0.0.1:11434 OLLAMA_NO_CLOUD=1 ollama serve
```

On first setup, install uv and Node.js 24 with npm. In a second terminal, run these commands from the project root.

```sh
ollama pull qwen3:4b-instruct
uv sync --locked
.venv/bin/python -m backend.check_model --download
npm ci --prefix frontend
```

## Build and run

```sh
npm run build --prefix frontend
HF_HUB_OFFLINE=1 .venv/bin/python -m uvicorn backend.app:app --host 127.0.0.1 --port 8123 --no-access-log
```

Open the app at `http://127.0.0.1:8123` or API documentation at `http://127.0.0.1:8123/docs`. Choose **EN** in the header, then **Jobs → New job** to enter a company, title and JD or select an FPT sample. Switching between English and Korean preserves original text, job titles, quotations and notes.

The app stores originals and reviews in `.local-data/review.sqlite`. First launch creates the Hanbit Logistics job with ten fictional CVs and sample notes. Docker is optional. Stop the server with Ctrl+C. For live frontend updates, also run `npm run dev --prefix frontend` and open the Vite address.

## Assessment and limitations

- New jobs default to local AI. Drafts suggest 2 points for required and 1 for preferred criteria. For the team acceptance test, set required items to 3 and preferred items to 1 before approving. Check all quotations, priorities, alternatives and minimum experience.
- The local Ollama server receives the JD for drafting or the approved criteria and CV text for assessment. Each version stores its method and model digest. A changed or unavailable model blocks new AI results. Switching methods requires a new version. Rule-only jobs retain their original method.
- With rag-v3 the server retrieves interpretation notes from `backend/knowledge.json` for the full JD. The model classifies indexed clauses or extracts grounded terms from unstructured JDs. Each approved requirement searches only the current CV. The model selects source positions from the retrieved passages. The server resolves original text, combines overlapping month ranges once, checks supported exam thresholds and team-size ranges, and requires evidence for each part of recognized skill lists. A second local pass checks role and tool context in selected cases.
- Interview-only criteria are excluded from both earned and available points, even after review. The score is 100 × supported points ÷ available points. Equal raw points share rank. Reviewers can inspect and correct the evidence. A person makes all hiring decisions.
- Older AI rubrics keep their original results. Use **View rubric → New version → Generate rubric** before adding CVs to a job pinned to an older engine. Confirm the new rules to reassess existing CVs.
- The browser uploads files sequentially. Each file is limited to 10 MB. PDFs are limited to 50 pages. Extracted text is limited to 1,500 lines and 60,000 characters. Scanned documents require resubmission with extractable text.
- The local BM25 and multilingual E5 index selects up to four passages per criterion, or six for tenure. The assessment stops if E5 is unavailable. The app retains the ranked passages separately from accepted citations. Relevant passages can be missed. Check date ranges, combined periods, tables and compound conditions manually. Accuracy on real applications has not been measured.
- The rule engine uses priority labels, simple patterns, approved aliases and explicit durations. Check negation, numeric conditions and multilingual synonyms against the original.
- **Find similar evidence** returns up to three candidates using local TF-IDF and cached multilingual-e5-base. If E5 is unavailable, search uses TF-IDF alone. Similarity does not award points.

## RAG validation

See the [before and after report](../experiments/rag-report.md) and [all 60 cases](../experiments/rag-appendix.md). The three short library examples are separate. Compare against the captured v2.3 runs for the [initial cohort](../experiments/engine-v2-report.md) and [additional cohort](../experiments/holdout-report.md).

For local replay, retain the original files in `.local-data/fulljd-input.json`, `.local-data/fulljd-v2.3/` and `.local-data/holdout/`. The runner uses a separate directory `.local-data/rag-v3/`. A completed run resumes from disk. To repeat inference, archive that directory first. Keep the original inputs and expected labels unchanged. The offline report verifies hashes, the semantic crosswalk, quote locations, points and ranks.

```sh
HF_HUB_OFFLINE=1 .venv/bin/python -m validation.rag_run --drafts
HF_HUB_OFFLINE=1 .venv/bin/python -m validation.rag_run
HF_HUB_OFFLINE=1 .venv/bin/python -m validation.rag_retrieval
HF_HUB_OFFLINE=1 .venv/bin/python -m validation.rag_replay
.venv/bin/python -m validation.rag_report
HF_HUB_OFFLINE=1 .venv/bin/python -m validation.rag_run --serve
```

Open the validation workspace at `http://127.0.0.1:8135/?job=2&v=1`. Select an applicant and expand a criterion to see ranked search results and cited passages. The report uses the original automatic results saved before any reviewer corrections.

The knowledge file is a curated prototype glossary. A card without `company` is shared. A named card is retrieved only for a matching company string. These notes are examples, not employer-approved policies. This filter does not implement authentication. Restart after glossary edits and create a new version. Keep labels, personal details and applicant records out of the glossary.

## Rule-based logistics demonstration

1. Confirm the first three scores are 80, 60 and 60. Provisional scores include unreviewed findings supported by evidence.
2. Open the receiving and dispatch criterion for Choi Ji-woo. Six months falls short of the minimum. Search for similar evidence and compare candidates with the original. Save a reason if you change the evidence.
3. Upload text PDFs or DOCX files, or use direct entry. A fictional CV listing inventory counts, 18 months of receiving and dispatch, and returns processing should earn 100 with the matching terms in the Korean rubric. The filename serves only as a display name.
4. Create a new version and change returns processing to 2 points. The original three applicants tie at 4/6. Inspect previous versions and review history below the job title.
5. Create a separate job with monthly close required and voucher processing preferred. Review each draft rule. Check that aliases and scores remain separate when switching jobs.

## Verification

Run the prototype tests with a temporary database. The second command runs tests without the PostgreSQL connection check. The third includes live Ollama inference.

```sh
.venv/bin/python -m pytest -q tests/test_prototype.py
.venv/bin/python -m pytest -q -k 'not local_database'
FPT_LIVE=1 .venv/bin/python -m pytest -q -k 'not local_database'
```

See the [verification record](../verification/verification.md) for acceptance cases. To check the cached E5 model with English and Korean input, run `HF_HUB_OFFLINE=1 uv run python backend/check_model.py`. On a new machine first run `uv run python backend/check_model.py --download`. Hugging Face stores the model in the user cache outside the repository. The expected output `OK (2, 768)` confirms model execution only.

## Optional PostgreSQL development environment

The web prototype uses SQLite. The separate PostgreSQL 17 environment supports development and connection tests. Install Colima, Docker CLI, Compose and Buildx. On a fresh copy, create the local credentials once before starting a new volume. Preserve existing credentials and keep `.env` local.

```sh
test -e .env || (umask 077 && echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env)
```

Run from the project root. Skip the first line if Colima is already running.

```sh
colima start
docker compose up -d --wait
uv run pytest -q
```

Connect with `docker compose exec db psql -U fpt -d recruitment`. Exit with `\q`. The development database listens on `127.0.0.1:5432`. The local administrator account is for development only. Changing `.env` does not update a password on an existing volume.

Stop the database with `docker compose stop`. If no other containers need Colima, run `colima stop`. Data persists in the pgdata volume. Running `docker compose down -v` deletes the volume and its data.

## Toolchain

| Tools | Purpose |
|---|---|
| Homebrew, nvm | Install macOS tools and manage Node.js versions. |
| Colima, Lima, Docker CLI, Compose, Buildx | Run the optional database and prepare container builds. |
| Python 3.12, uv | Isolate dependencies in .venv and pin versions in uv.lock. Run Python with uv run python. |
| FastAPI, Uvicorn, python-multipart | Serve the application and handle uploads. |
| PostgreSQL 17, SQLAlchemy, Psycopg, Alembic, python-dotenv | Support the separate database, schema changes and local configuration. |
| pypdf, python-docx | Extract PDF text and Word paragraphs. |
| pandas, NumPy, scikit-learn | Organize results and compute TF-IDF and cosine similarity. |
| Sentence-Transformers, PyTorch, SentencePiece | Encode multilingual search candidates with E5. |
| pytest, HTTPX | Test requests, extraction and database connectivity. |
| Node.js, npm, React, TypeScript, Vite | Restore packages from package-lock.json, build screens, check types and serve development assets. |
| Git | Track local changes.  |
