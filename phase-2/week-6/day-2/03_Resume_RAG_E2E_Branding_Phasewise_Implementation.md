# Resume RAG E2E Search and Wood Branding
## Phase-wise Implementation Guide

> **Scope:** This is an implementation guide, not an instruction to change code now. Implement each approved phase in the existing application. Do not create a replacement project or remove existing features.

## 1. Goal

Add a distinct **E2E** recruiter search mode that uses the existing end-to-end retrieval pipeline, presents its final ranked results clearly, and applies Wood organization branding. Preserve the existing BM25, vector, hybrid, ingestion, authentication, and candidate-profile experiences.

The E2E search journey should be:

```text
Recruiter query
    -> BM25 + vector retrieval
    -> merge and deduplicate by resumeId
    -> Groq re-ranking
    -> final ranked candidates
    -> overall results summary + per-candidate fit summaries
    -> responsive E2E results UI
```

## 2. Current Architecture and Findings

### Project shape

This is a full-stack TypeScript application, not a new-project/greenfield task:

- **Backend:** Node.js, Express, TypeScript, MongoDB Node driver, and MongoDB Atlas Search/Vector Search. The backend entry points are `src/server.ts` and `src/app.ts`.
- **Frontend:** React 18, TypeScript, Vite, and a single-page app under `recruitbot-web/`.
- **Ingestion:** PDF upload/parsing, Mistral embeddings, MongoDB persistence, and SHA-256 file-hash duplicate prevention live under `src/modules/ingestion/`.
- **Retrieval:** BM25 and vector search, candidate mapping, hybrid result handling, and end-to-end orchestration live under `src/modules/retrieval/`.
- **Recruiter access:** Authentication middleware protects ingestion and retrieval routes. Candidate profile data is returned through a permission-protected, allowlisted endpoint.
- **Tests and docs:** Backend Jest tests are in `tests/`; frontend build and lint scripts are defined by `recruitbot-web/package.json`. API documentation is generated under `docs/api/`.

### Existing capability versus remaining work

| Area | Already present | Required enhancement |
|---|---|---|
| Retrieval | BM25 and vector retrieval, hybrid execution, query validation, stage timings, fallback handling | Reuse the existing pipeline; avoid creating another retrieval implementation |
| Deduplication | `mergeAndDeduplicateCandidates` merges BM25/vector candidates by `resumeId`; ingestion separately avoids re-ingesting identical file hashes | Keep search deduplication semantics and test no duplicate result cards in E2E mode |
| Re-ranking | Groq re-ranker returns rank, relevance score, and reason; the E2E service invokes it | Preserve and expose score/reason in the E2E response when ranking succeeds; communicate fallback when it does not |
| Per-candidate summaries | E2E service can summarize each final candidate and records a warning when summarization fails | Continue returning fit summaries and display them without fabricating missing summaries |
| Overall results summary | No aggregate summary across the final ranked list exists | Add one summary grounded only in the final result set; include a warning/omission state on failure |
| E2E backend endpoint | Authenticated `POST /v1/search` is registered and orchestrates retrieval, deduplication, re-ranking, and optional per-candidate summaries | Extend the response contract for score/reason and overall summary, with tests and API docs |
| Frontend search | The existing UI supports BM25, vector, and hybrid. Hybrid results are fused in the browser from the separate debug endpoints | Add a fourth, separate `E2E` mode that calls `POST /v1/search`; do not change the existing modes' behavior |
| Results UI | Result list/cards, candidate profile modal, mode labels, duration, loading dots, responsive sidebar, toasts, and authentication already exist | Add E2E-specific summary, match rationale, fit details, source, timings, and degraded-state presentation |
| Branding | Current product label is RecruitBot and the UI has a dark theme with an existing responsive shell | Apply Wood identity/theme to the existing shell/pages while preserving recruiter functions and accessible contrast |

### Existing E2E request shape

The backend validates an explicit `options` object. A valid example based on the current service contract is:

```json
{
  "query": "Find a QA engineer experienced with API automation and cloud delivery",
  "filters": {
    "minYearsExperience": 5
  },
  "options": {
    "bm25TopK": 20,
    "vectorTopK": 20,
    "rerankTopN": 10,
    "finalTopK": 5,
    "summarize": true,
    "summaryStyle": "short",
    "summaryMaxTokens": 150
  }
}
```

Use the live validation contract in `src/modules/retrieval/services/EndToEndSearchService.ts` as the source of truth. Do not omit `summaryMaxTokens` when `summarize` is true.

## 3. Confirmed Product Decisions

- Add **E2E** as a new search option. Keep BM25, vector, and hybrid available and functionally unchanged.
- In E2E mode, show both an **overall summary of the final ranked results** and each candidate's **fit summary**.
- Use **Wood** with the descriptor **“a Sidara company”**, guided by the supplied website screenshot.
- Use the supplied official logo source: <https://www.woodgroup.com/__data/assets/file/0024/368601/Logo-Wood-Sidara.svg>.
- No code is changed by this guide itself; implementation should proceed only when separately requested.

## 4. Implementation Phases

### Phase 1 — Baseline and scope lock

**Goal:** Confirm the existing API/UI behavior and freeze compatibility requirements before changing anything.

**Inspect:**

- `src/modules/retrieval/services/EndToEndSearchService.ts`
- `src/modules/retrieval/services/LLMService.ts`
- `src/modules/retrieval/controllers/retrievalController.ts`
- `src/modules/retrieval/routes/retrievalRoutes.ts`
- `recruitbot-web/src/lib/api/search.api.ts`
- `recruitbot-web/src/types/search.types.ts`
- `recruitbot-web/src/features/chat/components/Sidebar.tsx`
- `recruitbot-web/src/features/chat/components/search-results/`
- `recruitbot-web/src/app/` and `recruitbot-web/src/features/ingestion/`

**Steps:**

1. Verify current endpoint request/response behavior and authentication.
2. Record current BM25, vector, hybrid, candidate-profile, ingestion, login/logout, loading, validation, and error flows.
3. Confirm the Wood logo source is available and decide the local public asset path; the preferred path is `recruitbot-web/public/brand/wood-sidara.svg`.
4. Do not inspect, log, or include real resume contents in implementation examples or test fixtures.

**Acceptance gate:**

- Existing modes and routes have explicit regression checks.
- E2E API options and response types are documented before frontend integration.
- No live provider/database call is needed for this baseline.

### Phase 2 — Complete the E2E API result contract

**Goal:** Make the existing end-to-end API return all information needed by the E2E UI.

**Likely files:**

- `src/modules/retrieval/services/EndToEndSearchService.ts`
- `src/modules/retrieval/services/LLMService.ts`
- `src/modules/retrieval/controllers/retrievalController.ts` (only if validation or response mapping needs changes)
- `src/swagger/openapi.ts`
- `tests/endToEndSearchService.test.ts`
- `tests/endToEndSearchEndpoint.test.ts`

**Steps:**

1. Preserve current BM25/vector retrieval, candidate-ID deduplication, reranking order, options validation, warnings, timings, and fallbacks.
2. Include `relevanceScore` and `reason` for each candidate when the re-ranker succeeds. In a reranker fallback, omit those fields or explicitly mark them unavailable; never invent a score or reason.
3. Add an overall summary operation over only the final ranked candidates. Keep the existing individual candidate fit summaries.
4. Return the overall summary as optional when unavailable; report a stable warning/degraded state on provider failure without turning successful retrieval into a success-shaped empty result.
5. Keep output grounded in retrieved candidate facts. Treat resume/query content as untrusted data. Do not expose raw resume text, embeddings, contact details, secrets, or prompts in logs/API results; return only candidate fields needed by the recruiter.
6. Document the request/response/error contract in the generated OpenAPI definition.

**Target response shape (illustrative; optional fields depend on successful LLM stages):**

```json
{
  "query": "the normalized recruiter query",
  "summary": "A concise summary based only on the final ranked candidates.",
  "results": [
    {
      "rank": 1,
      "resumeId": "64f000000000000000000001",
      "name": "Example Candidate",
      "role": "QA Engineer",
      "company": "Example Co",
      "totalExperience": 6,
      "skills": ["API testing", "Automation"],
      "sources": ["bm25", "vector"],
      "relevanceScore": 0.87,
      "reason": "Matches the requested API automation experience.",
      "summary": "Candidate fit summary grounded in the stored profile."
    }
  ],
  "degraded": false,
  "warnings": [],
  "timings": {
    "embeddingMs": 0,
    "bm25Ms": 0,
    "vectorMs": 0,
    "rerankMs": 0,
    "summarizeMs": 0,
    "totalMs": 0
  }
}
```

The example is illustrative, not a new fixed score threshold. Keep score meaning explicit; it is a model relevance score, not a probability of job success or an employment recommendation. Do not include real candidate data in fixtures.

**Acceptance gate:**

- Tests prove re-ranker fields appear only when supplied by the re-ranker and refer to retrieved candidate IDs.
- Tests cover aggregate and per-candidate summaries, including empty results and summary-provider failure.
- Tests cover reranker failure, single-source fallback, both-source failure, invalid options, and degraded warnings.
- Swagger documents the actual response and warning semantics.

### Phase 3 — Add E2E as a separate frontend search mode

**Goal:** Connect the new mode to the completed E2E endpoint without changing existing search modes.

**Likely files:**

- `recruitbot-web/src/types/search.types.ts`
- `recruitbot-web/src/lib/api/search.api.ts`
- `recruitbot-web/src/features/chat/components/SearchModeNav.tsx`
- `recruitbot-web/src/features/chat/components/ChatTopbar.tsx`
- `recruitbot-web/src/features/chat/components/Sidebar.tsx`
- `recruitbot-web/src/hooks/use-search.ts`

**Steps:**

1. Add `e2e` to the frontend search-mode union and visible mode navigation.
2. Keep the BM25, vector, and hybrid request paths and result behavior intact.
3. For only the E2E selection, call `POST /v1/search` with a validated query, optional supported filters, and explicit options.
4. Define runtime response parsing for the actual E2E fields; reject malformed responses with the project's visible error path.
5. Preserve request credentials/authentication and existing API client error behavior.
6. Do not create a fake success, silently drop malformed fields, or fallback to a different endpoint after an E2E failure.

**Acceptance gate:**

- Selecting E2E calls only `/search` and correctly maps the server response.
- Selecting BM25, vector, or hybrid still calls its original endpoint and retains existing behavior.
- Invalid input, `401`, `400`, `502`, `503`, malformed response, and network error remain visible and recoverable.

### Phase 4 — Present the complete E2E results

**Goal:** Make final results, their relevance evidence, and any limitations understandable to recruiters.

**Likely files:**

- `recruitbot-web/src/types/search.types.ts`
- `recruitbot-web/src/features/chat/components/search-results/ResultsList.tsx`
- `recruitbot-web/src/features/chat/components/search-results/ResultSummary.tsx`
- `recruitbot-web/src/features/chat/components/search-results/ResultCard.tsx`
- `recruitbot-web/src/features/chat/components/search-results/ScorePill.tsx`
- `recruitbot-web/src/features/chat/components/search-results/results.css`
- `recruitbot-web/src/features/chat/components/ChatMessages.tsx`

**E2E view should show:**

- Overall summary of the final results, when available.
- Final result count and recruiter query.
- Ordered candidate cards with rank, candidate name/role, relevance score and reason when reranking succeeded.
- Per-candidate fit summary when available; relevant skills, experience, company, and retrieval source(s) where returned.
- Search duration/stage timings and a clear degraded/fallback warning where appropriate.
- Empty results and partial-summary states without misleading success messaging.

Keep detailed contact data behind the existing authenticated candidate-profile flow. A relevance score is not a hiring decision. Do not infer missing qualifications or display protected/sensitive candidate attributes as ranking criteria.

**Acceptance gate:**

- The UI displays only fields validated against the server contract.
- Missing optional LLM fields produce a neutral unavailable state, not invented content.
- Keyboard navigation, focus visibility, semantic headings, and screen-reader status announcements work.
- Long queries, skill lists, and summaries wrap without horizontal overflow.

### Phase 5 — Apply Wood organization branding

**Goal:** Replace generic RecruitBot branding with a cohesive Wood-branded experience without rebuilding the app.

**Likely files:**

- `recruitbot-web/public/brand/wood-sidara.svg` (new local asset)
- `recruitbot-web/src/features/chat/components/BrandAvatar.tsx`
- `recruitbot-web/src/features/chat/components/Sidebar.tsx`
- `recruitbot-web/src/app/AppShell.tsx`
- `recruitbot-web/src/app/app-shell.css`
- `recruitbot-web/src/index.css`
- `recruitbot-web/src/features/auth/login-page.css`
- `recruitbot-web/src/features/ingestion/pages/ingestion.css`
- Result/chat page styles as needed

**Steps:**

1. Obtain the SVG from the user-supplied official URL and store it as a same-origin app asset. Keep the source/ownership clear; do not hotlink it at runtime.
2. Use “Wood” and “a Sidara company” in the brand lockup. Retain descriptive product labeling where needed (for example, Wood Talent Search).
3. Establish shared CSS design tokens for surfaces, text, borders, focus, status, and primary action. Use black/white hierarchy and blue accents inspired by the screenshot.
4. Treat screenshot colors as directional only. Use approved official brand guidance for exact hex values if available; do not claim screenshot-derived values are official.
5. Apply branding consistently to search, login, ingestion, navigation, dialogs, result cards, buttons, and toasts.
6. Keep the design professional and purpose-built for recruiting; do not copy unrelated marketing-site content, navigation, images, or page layout.

**Acceptance gate:**

- Local logo renders with useful alt text (or decorative treatment if adjacent text fully labels it).
- Theme is consistent across authenticated search, sign-in, and ingestion pages.
- Text, controls, focus rings, and status colors meet accessible contrast requirements.
- No route, auth gate, or ingestion interaction is lost.

### Phase 6 — UX states, responsiveness, and accessibility

**Goal:** Ensure the complete flow remains clear during normal, degraded, and failed requests.

**Steps:**

1. Keep input validation visible before submission; prevent empty/duplicate submissions as current UI behavior requires.
2. During E2E requests, show a non-blocking loading state such as “Searching, ranking, and preparing results.” Do not claim real-time stage completion when the API does not stream stage events.
3. On success, announce completion and show results; on empty response, show a helpful no-match state.
4. On partial provider failure, show available results and a specific warning; on fatal retrieval failure, show the API error and a retry path.
5. Use existing toast/status patterns consistently and clear stale errors when a new request succeeds.
6. Check desktop, tablet, and narrow mobile layouts, reduced motion, keyboard navigation, and screen-reader announcements.

**Acceptance gate:**

- Loading always ends after success or failure.
- A partial fallback is visually distinguishable from a fully completed LLM pipeline.
- No false stage/progress claims or silent errors.
- Existing login, logout, ingestion upload, profile dialog, and clear-chat flows remain usable.

### Phase 7 — Focused verification and handover

**Goal:** Verify the exact E2E path and prevent regressions to existing functions.

**Backend commands:**

```powershell
npm run build
npm test -- --runInBand
```

Run the focused endpoint/service suites first during development:

```powershell
npm test -- --runInBand tests/endToEndSearchService.test.ts tests/endToEndSearchEndpoint.test.ts
```

**Frontend commands:**

```powershell
npm --prefix recruitbot-web run build
npm --prefix recruitbot-web run lint
```

**Verification checklist:**

- E2E API tests cover normal ranking, deduplication, both summaries, warnings/fallbacks, invalid input, and error responses.
- Frontend tests or controlled browser/API fixtures verify selecting E2E, rendering final results, and visible loading/empty/degraded/error states.
- Regression checks verify BM25/vector/hybrid, login, candidate profile access, ingestion, mobile navigation, and sign-out.
- Responsive checks include a narrow viewport and desktop layout.
- Use synthetic candidate fixtures only. Do not invoke real provider calls, ingest real resumes, or write to a production database unless separately authorized.
- Record environment-backed checks (MongoDB Atlas, Mistral, Groq, recruiter account) separately from mock/unit/integration evidence.

**Completion gate:**

- Backend build, focused/full tests, frontend build, and frontend lint pass.
- The new E2E mode uses the real authenticated API contract and presents both summary levels.
- Existing search modes and ingestion/authentication functionality pass regression checks.
- Any blocked live verification is explicitly listed; it is not reported as passed.

## 5. Cross-cutting Rules

- Make small, non-destructive changes in the existing backend/frontend. Do not scaffold another app, duplicate retrieval services, replace the database, or delete existing features.
- Keep server-side validation authoritative. Validate response data on the frontend as untrusted input.
- Preserve `resumeId` as the search deduplication key; do not conflate it with ingestion's file-hash deduplication.
- Keep raw resumes, embeddings, contact details, API keys, and session credentials out of browser logs, telemetry, fixtures, and generated documentation. Expose only the minimum candidate fields required for the authorized recruiter workflow.
- Avoid presenting model rankings as objective hiring judgments. Show concise evidence from supplied fields and state when AI enrichment is unavailable.
- Update OpenAPI and directly related tests when API behavior changes.
- Keep the E2E mode distinct so existing BM25, vector, and hybrid behavior is not silently altered.

## 6. Main Files to Read Before Implementation

| Concern | Existing source of truth |
|---|---|
| E2E pipeline | `src/modules/retrieval/services/EndToEndSearchService.ts` |
| LLM rerank and candidate summaries | `src/modules/retrieval/services/LLMService.ts` |
| BM25/vector/hybrid execution | `src/modules/retrieval/services/SearchService.ts` |
| Candidate-ID merge/dedup | `src/modules/retrieval/utils/deduplicate.ts` |
| API route and auth boundary | `src/modules/retrieval/routes/retrievalRoutes.ts`, `src/app.ts` |
| Existing frontend search calls | `recruitbot-web/src/lib/api/search.api.ts` |
| Search mode types | `recruitbot-web/src/types/search.types.ts` |
| Result presentation | `recruitbot-web/src/features/chat/components/search-results/` |
| Brand shell and responsive navigation | `recruitbot-web/src/app/`, `recruitbot-web/src/features/chat/components/Sidebar.tsx` |
| Existing phase/test guidance | `02_Resume_Retrieval_Phasewise_Implementation.md`, `FRONTEND_WEB_INSTRUCTIONS_FINAL_V2_PHASE_VISIBLE.md`, and `tests/` |
