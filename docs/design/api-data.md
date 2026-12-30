# API and data specification · Current implementation

FastAPI implementation (`backend/app.py`) · Frontend types (`frontend/src/types.ts`) · [Entity relationship diagram](diagrams.md)

## 1. Requests and responses

The base URL is `http://127.0.0.1:8123/api`. Append the paths below to that URL. Request bodies use JSON except for file uploads. Successful responses in this table use HTTP 200.

| Method and path | Input | Response and side effects |
|---|---|---|
| GET /library | None | Returns examples, engine and model. If model discovery fails, engine is empty. |
| POST /draft | jd | Returns an array of draft rules from the rule engine. |
| POST /llm/draft | jd | Returns rules, engine and discarded, the count of criteria removed during validation. |
| POST /jobs | Job | Returns the integer job ID. A new job starts at v1. An existing id and current version create the next version and reassess all its CVs. |
| GET /jobs/{job}?version=0 | Omit version or use 0 for the latest | Returns jobs, id, current, version, jd, rules, engine, example and rows. |
| POST /{job}/{v}/file | One multipart field named file | Returns an integer submission number even if extraction fails. Check error on the corresponding row. |
| POST /{job}/{v}/text | name of 1–100 characters and text of 1–20,000 characters | Returns the submission number for direct text entry. |
| GET /{job}/original/{num} | A submission with a stored original | Returns the original file as an attachment or HTTP 404. |
| GET /{job}/{v}/cv/{num}/{pos} | Criterion position | Returns the search method and up to three candidate indices. |
| POST /{job}/{v}/cv/{num}/{pos} | Review | Returns null after appending the review. Reload the job to see updated scores. |
| DELETE /{job}/{v}/cv/{num} | Current version | Returns null. Removes the CV and its assessments across all versions. |

`job` identifies the job, `v` is a one-based version and `num` identifies a submission within the job. `pos` is the zero-based criterion position. A review's `index` is the zero-based position in the extracted lines array. Display `lines[index].place` for the source page and line.

## 2. Validation rules

- **Job.** Both company and title accept 1–120 characters. The JD accepts 1–12,000 characters and rules must contain 1–30 entries. New jobs default to id 0 and version 0. The engine identifier accepts up to 160 characters. Use an empty string for rule matching or send the unchanged engine identifier from the AI draft. When example is set, company, title and JD must match that sample. Only new sample jobs can set include_samples to true.
- **Rule.** The term accepts 1–120 characters, quote 1–1,000 and aliases up to 400. The required flag is Boolean. Weight is an integer from 1 to 100 and months an integer from 0 to 1,200. Zero months means no minimum. Terms must be unique ignoring case. Each quotation must occur in the JD. The server rejects criteria that match personal-attribute patterns.
- **PDF.** Limits are 10,000,000 bytes, 50 pages, 1,500 nonempty extracted lines and 60,000 characters across those lines. Encrypted and empty files fail extraction. The additional DOCX path limits uncompressed content to 32,000,000 bytes.
- **Review.** Select Unreviewed, Verified or Follow up using the wire values below. The note field is required and accepts up to 500 characters. The index may be null or a valid source position. Verified requires a line. When a reviewer chooses Verified or Follow up and changes the automatic decision or evidence position, the server rejects a blank note.

### Status values

The English interface translates status strings. The API uses Korean strings, represented here as JSON Unicode escapes. A JSON parser decodes these values automatically. The last three rows describe CV-level responses only.

| English label | JSON string | Used for |
|---|---|---|
| Unreviewed | `"\ubbf8\uac80\ud1a0"` | Criterion or CV |
| Verified | `"\uadfc\uac70 \ud655\uc778"` | Criterion |
| Follow up | `"\ucd94\uac00 \ud655\uc778"` | Criterion |
| In review | `"\uac80\ud1a0 \uc911"` | CV |
| Reviewed | `"\uac80\ud1a0 \uc644\ub8cc"` | CV |
| Failed | `"\uc2e4\ud328"` | CV |

## 3. Reproducible requests

Send this body to `POST /api/jobs` to approve the manual rubric used in the [verification example](../verification/verification.md). Omitting engine selects rule matching.

```json
{
  "company": "Demo",
  "title": "Web Developer",
  "jd": "Required: Django, HTML. Preferred: Python.",
  "rules": [
    {"term":"Django","quote":"Django","required":true,"weight":3,"months":0,"aliases":""},
    {"term":"HTML","quote":"HTML","required":true,"weight":3,"months":0,"aliases":""},
    {"term":"Python","quote":"Python","required":false,"weight":1,"months":0,"aliases":""}
  ]
}
```

Use the returned job ID to upload files A through E in order. To mark the first criterion for B as **Follow up**, send this body to `POST /api/{job}/1/cv/2/0`.

```json
{"status":"\ucd94\uac00 \ud655\uc778","index":0,"note":"Verify project context"}
```

After the update, `GET /api/jobs/{job}` should return these fields for B. The CV is now **In review**.

```json
{"num":2,"name":"B.pdf","points":1,"score":14.3,"rank":4,"status":"\uac80\ud1a0 \uc911"}
```

## 4. Storage and consistency

| Table | Key | Stored values |
|---|---|---|
| jobs | id | Company, title and last assigned submission number (seq). |
| versions | job, v | JD and ordered rules array. |
| policies | job, v | Engine and example. Legacy versions without a policy use rule matching. |
| cvs | job, num | Display name, extracted lines and locations, original BLOB and error. Failed extraction leaves the original empty. |
| assessments | job, v, num | Results array with automatic finding (auto), reason, index, optional excerpt, method and retrieved flag, plus review history. |

Each history entry stores the status, note, evidence index and UTC timestamp. The position in results corresponds to the same position in the version's rules array. Failed submissions use an empty array. On retrieval, the server derives `ok` from the latest review or the automatic finding, then computes points, score and rank. The automatic evidence index may differ from the latest reviewer selection. The frontend CV type would need a points field to display the server's raw point total directly.

## 5. Failure responses

| HTTP status | Meaning | Client action |
|---|---|---|
| 403 | Origin mismatch on a request other than GET | Check that the app and API use the same origin. |
| 404 | Missing job, version, criterion or original | Reload the list and check original file availability. |
| 409 | The requested rubric version is stale | Open the current version and select the criterion again. |
| 422 | Invalid length, range, duplicate, quotation, evidence or note | Display a string detail when available. For structured errors, prompt the reviewer to check the fields. |
| 503 | MODEL_UNAVAILABLE, MODEL_CHANGED, MODEL_OUTPUT or MODEL_LIMIT | Stop the current request. Check the model and input before retrying the affected item. |

If the response is lost, check whether the operation succeeded before retrying. Upload and review requests lack an idempotency key.
