# Reusable Implementation Prompt — Resume RAG E2E and Wood Branding

---

## Prompt

Act as a senior full-stack TypeScript engineer and software architect. Implement the Resume RAG end-to-end search and Wood organization-branding enhancement in the **existing** project at `d:\GenAI_Course\ClassroomSession\week09day02\HR_Portal`.

### Objective

Add a distinct **E2E** search mode that uses the existing backend end-to-end search pipeline and presents all relevant final results clearly. Apply the Wood organization identity based on the supplied screenshot and the official logo URL below.

Implementation must preserve every existing recruiter workflow and feature. Do not replace the project, create a second app/server, or reimplement working services.

### Verified architecture and current state

- Backend: Node.js + TypeScript + Express, MongoDB Node driver / MongoDB Atlas Search and Vector Search. Entry points are `src/server.ts` and `src/app.ts`.
- Frontend: React + TypeScript + Vite under `recruitbot-web/`.
- Ingestion under `src/modules/ingestion/` uses PDF parsing, Mistral embeddings, MongoDB storage, and SHA-256 file-hash duplicate prevention.
- Recruiter authentication protects ingestion/retrieval routes. Candidate profile access is permission-protected and uses an allowlisted profile DTO.
- Retrieval already has BM25, vector, hybrid search, candidate merging/deduplication by `resumeId`, Groq re-ranking, individual candidate fit summaries, fallbacks, warnings, and timing data.
- Authenticated `POST /v1/search` already runs the backend E2E pipeline. The frontend currently calls separate BM25, vector, and hybrid endpoints; hybrid rank fusion happens in the browser.
- The E2E result currently loses the re-ranker's `relevanceScore` and `reason`, and there is no aggregate summary over the final ranked results.
- Existing UI already includes login/logout, responsive navigation, BM25/vector/hybrid mode selection, loading/error/toast handling, ingestion, and candidate profile details.

Read `03_Resume_RAG_E2E_Branding_Phasewise_Implementation.md` first. Treat it as the detailed phase plan and source of confirmed decisions. Read the relevant source files before making each change; do not assume the documented behavior is more current than code/tests.

### Confirmed product decisions

1. Add **E2E** as a new, distinct search option.
2. Keep BM25, vector, and hybrid modes and all existing functionality working as before.
3. E2E returns both:
   - one overall summary based only on the final ranked result set; and
   - per-candidate fit summaries, as supported by the current service.
4. Brand name: **Wood**. Descriptor: **“a Sidara company”**.
5. Official logo source: <https://www.woodgroup.com/__data/assets/file/0024/368601/Logo-Wood-Sidara.svg>.
6. This is a recruiting workspace, not a copy of the marketing website. Use the screenshot as visual direction only. The screenshot suggests a black/white hierarchy and blue primary-action accent; do not claim exact official color values unless an official brand specification is available.

### Required implementation

#### A. Complete the existing E2E API response

- Reuse `EndToEndSearchService`, `SearchService`, `LLMService`, the existing MongoDB collection, and the registered authenticated `POST /v1/search` route.
- Preserve the current validated request options, query limits, BM25/vector fallbacks, candidate-ID deduplication, timing logs, and warnings.
- Include the reranker's `relevanceScore` and `reason` when reranking succeeds. If reranking fails and the pipeline falls back, do not invent either value.
- Add an overall summary operation over only the final ranked candidates. Keep the existing per-candidate fit summaries.
- Treat summary outputs as optional when the provider fails. Return available results and a clear warning/degraded state when safe; retain the existing fatal behavior when both retrieval sources fail.
- Validate the LLM response schema and ensure re-ranked IDs are drawn only from the retrieved candidate set.
- Update OpenAPI source and API tests for the actual response/error contract.
- Keep raw resume text, embeddings, contact details, API keys, and session credentials out of logs, telemetry, and browser state. Return only the minimum candidate fields required for the authorized recruiter search; do not expose raw resume text or contact details in search results.

Use the existing options contract. When `summarize` is true, include `summaryStyle` and positive integer `summaryMaxTokens`; do not send a request that fails current backend validation.

#### B. Add E2E mode without changing existing modes

- Add an `e2e` search mode to frontend types and the visible search-mode navigation.
- Route only the E2E option through authenticated `POST /v1/search`.
- Leave the current `/search/bm25`, `/search/vector`, and `/search/hybrid` flows unchanged.
- Parse and validate the response at the API boundary. Malformed responses must become visible errors, not empty/success-shaped results.
- Preserve cookie credentials and existing login/session requirements.

#### C. Show complete, comprehensible results

In E2E mode, present:

- The overall final-results summary, if returned.
- Result count, original query, final rank, and search duration/stage timings.
- Per-candidate name/role and available experience, company, relevant skills, and BM25/vector source labels.
- Per-candidate fit summary and reranker rationale/score when returned.
- Clear empty, degraded/fallback, and provider-summary-unavailable states.

Display relevance scores as model relevance signals, never as probabilities or hiring recommendations. Do not infer missing qualifications. Keep contact details behind the existing authorized candidate-profile flow.

#### D. Apply Wood branding and responsive UX

- Store the supplied SVG as a same-origin local asset, preferably `recruitbot-web/public/brand/wood-sidara.svg`; do not hotlink it at runtime.
- Use a clear Wood logo lockup with “a Sidara company.” Maintain a useful product label such as “Recruiter workspace” or “Candidate search.”
- Establish reusable theme tokens and consistently style the sign-in, application shell, search, result cards, candidate modal, ingestion page, buttons, and status messages.
- Create a polished recruiting UI inspired by the screenshot, not a page-for-page clone. Use official brand guidance if supplied; otherwise use conservative black, white, and blue accents without asserting exact brand hex values.
- Preserve responsive navigation and layouts on desktop, tablet, and narrow mobile widths. Maintain keyboard focus visibility, semantic landmarks, screen-reader announcements, reduced-motion support, and sufficient contrast.

#### E. Preserve real status and error behavior

- Show loading while a request is pending and always clear it on success or failure.
- Do not claim individual pipeline stages have completed in real time; the endpoint does not stream stage events.
- Show successful results only from the actual backend response.
- Show validation errors before submission, empty results distinctly, and actionable network/API errors.
- When one retrieval stage or an LLM enrichment stage degrades, show the available result set and the backend-provided warning.
- Preserve and regression-test authentication, ingestion, profile access, sign-out, chat clearing, and all three existing search modes.

### Execution sequence

Implement in the phases from `03_Resume_RAG_E2E_Branding_Phasewise_Implementation.md`:

1. Baseline existing routes, response contracts, and regressions.
2. Complete backend E2E score/reason and overall-summary contract.
3. Add the separate E2E frontend mode and API response parser.
4. Present overall and per-candidate results.
5. Apply Wood branding to existing pages and shell.
6. Verify loading, validation, success, empty, degraded, error, responsive, and accessibility states.
7. Run tests/build/lint and report evidence and any environment-dependent gaps.

Make surgical, phase-bounded changes. Keep current naming, formatting, helpers, dependencies, and test patterns. Do not add a package unless the implementation genuinely requires it. Do not delete, overwrite, or replace existing files; integrate with them. If a necessary behavior is not specified here, choose the least disruptive option and clearly document the assumption.

### Validation

Use synthetic candidate data only. Do not read, upload, or include real resumes in test fixtures. Do not make live Groq/Mistral calls, change production data, or invoke a real recruiter account unless the user separately authorizes it.

Run the smallest focused checks first, then the available full checks:

```powershell
npm test -- --runInBand tests/endToEndSearchService.test.ts tests/endToEndSearchEndpoint.test.ts
npm run build
npm test -- --runInBand
npm --prefix recruitbot-web run build
npm --prefix recruitbot-web run lint
```

If frontend automated tests are not configured, use existing tools or controlled synthetic API fixtures for browser verification; do not introduce a new test framework without need. Report commands and outcomes accurately. Separate mocked/unit evidence from checks requiring MongoDB Atlas, Mistral, Groq, or a bootstrapped recruiter.

### Completion criteria

- A new E2E option is visible and calls `POST /v1/search`.
- BM25, vector, and hybrid continue to work without behavior regressions.
- E2E results show final ranking, overall summary, per-candidate fit summaries, and available rationale/relevance information.
- Deduplication, fallback, warning, validation, and error states are tested and visible.
- Wood branding, local logo, responsive layout, and accessible interactions are applied consistently.
- Ingestion, authentication, and protected candidate-profile behavior remain intact.
- Backend/frontend checks pass, or any unavailable environment-dependent verification is explicitly reported.

### Final response format

Summarize the implemented changes by phase, list key files changed, state the tests/build/lint commands and results, note any unverified live integrations, and explicitly confirm preservation of existing search modes, ingestion, and authentication.
