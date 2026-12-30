# Design diagrams · Current prototype

[Components and decisions](SAD.md) · [Data contracts](api-data.md) · [Review screens](ui-ux.md)

## 1. Runtime and data flow

```mermaid
flowchart LR
    U["Recruiter"]
    subgraph Local["Single-user computer"]
        UI["React · TypeScript"]
        API["FastAPI · 8123"]
        E["Document extraction and rule matching"]
        AI["JD and CV evidence validation"]
        L["Ollama · Qwen3 4B"]
        S["TF-IDF and optional E5"]
        DB[("SQLite")]
        UI -->|"JD, CVs and reviews"| API
        API -->|"Scores, evidence and ranks"| UI
        API --> E
        API --> AI
        AI <-->|"Local JSON requests and responses"| L
        API -->|"Find similar evidence"| S
        API <-->|"Versions, originals and review history"| DB
    end
    U <-->|"Inspect and correct findings"| UI
```

## 2. Rubric approval and file processing

```mermaid
sequenceDiagram
    actor R as Reviewer
    participant UI as Interface
    participant API as FastAPI
    participant AI as Local AI module
    participant DB as SQLite
    R->>UI: Enter an English JD
    UI->>API: POST /api/llm/draft
    API->>AI: Extract criteria and JD quotations
    AI-->>API: rules, engine, discarded
    API-->>UI: Editable draft
    R->>UI: Verify quotations and 3:1 weights
    UI->>API: POST /api/jobs
    API->>DB: Save approved rubric and policy
    API-->>UI: Job ID
    loop Each selected PDF
        UI->>API: POST /api/{job}/{v}/file
        API->>API: Extract text and check limits
        API->>DB: Begin write and check current version
        alt Stale version
            API-->>UI: 409, stop and reload
        else Extraction failed
            API->>DB: Commit failure row and empty results
            API-->>UI: Submission number
        else Text extracted
            API->>AI: Compare criteria with CV passages
            alt Model succeeds
                AI-->>API: Findings with citation checks
                API->>DB: Commit original and findings
                API-->>UI: Submission number
            else Model error
                API->>DB: Roll back the current file
                API-->>UI: 503, stop batch
            end
        end
    end
    UI->>API: GET /api/jobs/{job} after completion
    API->>DB: Read the current version and results
    API-->>UI: Scores and ranks using the latest reviews
```

## 3. Review state for one criterion

```mermaid
stateDiagram-v2
    state "Unreviewed" as Auto
    state "Verified" as Yes
    state "Follow up" as Hold
    [*] --> Auto : Automatic assessment complete
    Auto --> Yes : Select supporting line
    Auto --> Hold : Flag for follow-up
    Yes --> Hold : Reopen finding
    Hold --> Yes : Verify source
    Yes --> Auto : Restore automatic finding
    Hold --> Auto : Restore automatic finding
```

Each save appends a history entry. A CV with some criteria reviewed is **In review**. Once all criteria have a review, the CV is **Reviewed**. Extraction failures bypass this state machine.

## 4. Logical data model

```mermaid
erDiagram
    JOBS ||--|{ VERSIONS : defines
    JOBS ||--o{ CVS : receives
    VERSIONS ||--o| POLICIES : uses
    VERSIONS ||--o{ ASSESSMENTS : evaluates
    CVS ||--o{ ASSESSMENTS : has
    JOBS {
        int id PK
        string company
        string title
        int seq
    }
    VERSIONS {
        int job PK,FK
        int v PK,FK
        string jd
        string rules
    }
    POLICIES {
        int job PK,FK
        int v PK,FK
        string engine
        string example
    }
    CVS {
        int job PK,FK
        int num PK
        string name
        string lines
        blob original
        string error
    }
    ASSESSMENTS {
        int job PK,FK
        int v PK,FK
        int num PK,FK
        string results
    }
```

The rules, lines and results fields hold JSON strings. Each entry in results contains its own review history. Legacy rubrics without a policy use rule matching.
