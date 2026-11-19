# Item Regression Agent — Backend Architecture

## 1. Compatibility and implementation boundary

- **Compatibility:** technically compatible with the existing backend. The project already loads JIRA issues, searches MongoDB test cases with BM25 and vector retrieval, and has an LLM reranking service.
- **Primary testcase source:** MongoDB, using the configured `test_cases` collection and search indexes. Keep Excel and a generic JIRA test-management adapter as future source options. No specific JIRA test-management product was selected.
- **JIRA input:** use the selected issue context already loaded by the UI: project key, issue key/ID, summary, description, and acceptance criteria. Validate this context in the backend before retrieval.
- **Existing fields:** testcases include ID, title, description, steps, expected results, priority, risk, and related metadata. The current source does not establish actual results, evidence, execution dates, or executors; return `NA` for these absent detail fields.
- **Configuration:** load MongoDB, JIRA, embedding, and LLM settings from the existing `.env` at runtime. Never copy secret values into architecture or Postman examples.
- **New implementation scope:** add regression-specific scoring/reasoning, inclusion decisions, filesystem run logs, export endpoints, and a PDF generator. The project already has the `xlsx` package; no PDF generation dependency was identified.

## 2. Flow phases and inspection points

1. **Validate issue context** — check issue key and usable issue text; return a generated `runId` and normalized issue context.
2. **Retrieve candidates** — construct a query from summary, description, and acceptance criteria. Reuse hybrid BM25 + vector search. Default candidate limit is 50 and is configurable per run.
3. **Evaluate candidates** — produce a regression relevance score (0–100), an evidence-grounded explanation, AI priority, and `Relevant`/`Not Relevant`.
4. **Decide inclusion** — set `To Be Included` to `Yes` for scores greater than or equal to 70; otherwise `No`.
5. **Save run log** — write results and reviewer decisions as a JSON file in repository-root `ITEM REGRESSION LOG`. Keep runs separate; a refresh creates a new run rather than overwriting history.
6. **Read results and testcase detail** — read results by `runId`; fetch testcase detail by TC ID. Missing execution metadata is `NA`.
7. **Export** — export only results with `To Be Included = Yes`. Excel includes testcase details; PDF includes the search-result columns.

## 3. API response conventions

All JSON request bodies use `Content-Type: application/json`. These are **proposed endpoints**; they do not currently exist.

Common JSON response envelope:

```json
{
  "status": "success",
  "message": "Human-readable outcome",
  "data": {}
}
```

Error responses use `status: "error"` and a specific `message`. Use `400` for invalid input, `404` for missing runs/testcases, `502` for upstream JIRA/MongoDB/LLM dependency failures, and `500` for unexpected server errors. Include `details` only when safe; never return credentials.

## 4. Per-phase Postman contracts

### Phase 1 — Validate issue

- **Endpoint:** `POST /api/item-regression/issues/validate`
- **Headers:** `Content-Type: application/json`
- **Params:** none
- **Body:**

```json
{
  "projectKey": "SCRUM",
  "issueId": "12345",
  "issueKey": "Scrum-10",
  "summary": "Example summary",
  "description": "Example description",
  "acceptanceCriteria": "Example acceptance criteria"
}
```

- **Success:** HTTP `200`; `status: "success"`; message `"Issue context validated"`; `data` contains `runId`, normalized `issueContext`, and `createdAt`.
- **Validation failure:** HTTP `400`; `status: "error"`; message identifies missing/invalid issue fields.
- **Next request variables:** save `data.runId` as `runId` and `data.issueContext` as `issueContext`.

### Phase 2 — Retrieve candidates

- **Endpoint:** `POST /api/item-regression/runs/{runId}/retrieval`
- **Headers:** `Content-Type: application/json`
- **Params:** path `runId`
- **Body:**

```json
{
  "issueContext": "{{issueContext}}",
  "candidateLimit": 50
}
```

- **Success:** HTTP `200`; `status: "success"`; message `"Candidate retrieval completed"`; `data` contains the query and candidate testcase records with source fields and retrieval evidence.
- **Asynchronous start:** HTTP `202`; message `"Retrieval started"`; `data.jobId` is used with the job-status endpoint.
- **Validation failure:** HTTP `400`; dependency failure: HTTP `502`.
- **Next request variables:** save `data.candidates` as `candidates`. If response is `202`, save `data.jobId` as `jobId` and poll job status.

### Phase 3 — Evaluate candidates

- **Endpoint:** `POST /api/item-regression/runs/{runId}/evaluation`
- **Headers:** `Content-Type: application/json`
- **Params:** path `runId`
- **Body:**

```json
{
  "issueContext": "{{issueContext}}",
  "candidates": "{{candidates}}"
}
```

- **Success:** HTTP `200`; `status: "success"`; message `"Candidate evaluation completed"`; each result contains `tcId`, `aiScore` (0–100), `reasoning`, `aiPriority`, and `result` (`Relevant` or `Not Relevant`).
- **Asynchronous start:** HTTP `202`; message `"Evaluation started"`; `data.jobId` is used with job status.
- **Validation failure:** HTTP `400`; LLM/upstream failure: HTTP `502`.
- **Next request variables:** save `data.results` as `evaluatedResults`.

### Phase 4 — Calculate inclusion decisions

- **Endpoint:** `POST /api/item-regression/runs/{runId}/decisions`
- **Headers:** `Content-Type: application/json`
- **Params:** path `runId`
- **Body:**

```json
{
  "results": "{{evaluatedResults}}"
}
```

- **Success:** HTTP `200`; `status: "success"`; message `"Inclusion decisions calculated"`; `data.results` includes `toBeIncluded`, set to `Yes` for scores ≥70 and `No` otherwise.
- **Validation failure:** HTTP `400`.
- **Next request variables:** save `data.results` as `decidedResults`.

### Phase 5 — Save JSON run log

- **Endpoint:** `POST /api/item-regression/runs/{runId}/log`
- **Headers:** `Content-Type: application/json`
- **Params:** path `runId`
- **Body:**

```json
{
  "issueContext": "{{issueContext}}",
  "results": "{{decidedResults}}"
}
```

- **Success:** HTTP `201`; `status: "success"`; message `"Run log saved"`; `data` contains `runId`, saved filename, and creation time.
- **Validation failure:** HTTP `400`; filesystem failure: HTTP `500` with an explicit error message.
- **Filename:** `<IssueKey>_DDMMYYYY_HHMMSS.json`, timestamp in Asia/Kolkata timezone. Example: `Scrum-10_26102026_110606.json`.

### Phase 6 — Read run results

- **Endpoint:** `GET /api/item-regression/runs/{runId}/results`
- **Headers:** none required
- **Params:** path `runId`; no body
- **Success:** HTTP `200`; `status: "success"`; message `"Run results retrieved"`; `data` contains issue context, results, and decisions.
- **Missing log:** HTTP `404`; `status: "error"`; message `"Run log not found"`.

### Phase 7 — Read testcase detail

- **Endpoint:** `GET /api/item-regression/testcases/{tcId}`
- **Headers:** none required
- **Params:** path `tcId`; no body
- **Success:** HTTP `200`; `status: "success"`; message `"Testcase retrieved"`; `data` contains testcase source fields and execution detail fields. Missing actual result, evidence, execution date, executor, or execution result is returned as `"NA"`.
- **Missing testcase:** HTTP `404`; `status: "error"`; message `"Testcase not found"`.

### Phase 8 — Export included results

- **Endpoint:** `GET /api/item-regression/runs/{runId}/export?format=xlsx` or `?format=pdf`
- **Headers:** none required
- **Params:** path `runId`; query `format` is `xlsx` or `pdf`; no body
- **Success:** HTTP `200`, binary file response with matching content type and filename:
  - Excel: `<IssueKey>_DDMMYYYY_HHMMSS.xlsx`
  - PDF: `<IssueKey>_DDMMYYYY_HHMMSS.pdf`
- **Content:** only rows where `To Be Included` is `Yes`. Excel includes testcase details; PDF includes the seven search-result columns.
- **Invalid format:** HTTP `400`; missing run: HTTP `404`; generation failure: HTTP `500`.

### Async job status

- **Endpoint:** `GET /api/item-regression/jobs/{jobId}`
- **Headers:** none required
- **Params:** path `jobId`; no body
- **Success:** HTTP `200`; message `"Job status retrieved"`; `data.status` is `pending`, `completed`, or `failed`, with result/error data as applicable.
- **Timing rule:** return phase results synchronously when expected/measured duration is at most 10 seconds. For expected duration above 10 seconds, return `202` with `jobId`; do not block beyond the threshold before switching to asynchronous execution.

## 5. Postman chaining variables

Define `baseUrl` at collection level. Chain `runId`, `issueContext`, `candidates`, `evaluatedResults`, and `decidedResults` from successful response bodies into the next phase. For `202` responses, capture `jobId` and poll the job-status endpoint before continuing. Include examples for success, validation failure, dependency failure, and empty results. Use placeholder values only; never place `.env` secrets in a collection.

## 6. Backend phase review checklist

- **Validation:** issue key and normalized issue fields are correct.
- **Retrieval:** candidate count respects the requested limit; IDs and source fields are present.
- **Evaluation:** scores stay in 0–100; reasoning is grounded in the issue and testcase; priority and result are populated.
- **Decision:** values at 69 and 70 confirm the cutoff behavior.
- **Log:** JSON contains results and decisions; Asia/Kolkata filename is correct; file is in `ITEM REGRESSION LOG`.
- **Detail:** testcase data is source-backed; absent execution data is `NA`.
- **Export:** only included cases are present; format and filename are correct.
