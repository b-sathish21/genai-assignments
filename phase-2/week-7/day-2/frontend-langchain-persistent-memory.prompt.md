# Frontend Prompt: LangChain Persistent Memory with MongoDB

## Execution and security rules

- Implement only a phase the user explicitly approved. Do not start frontend implementation until the backend contract and Phase 2 are approved.
- Never receive or store MongoDB URIs, LLM provider keys, database passwords, or other server secrets in the browser or a `VITE_*` setting.
- Persist only the approved opaque conversation identifier and necessary UI state. Do not log user stories, conversation transcripts, generated test cases, or credentials.
- Preserve the current React/TypeScript/Vite generator, Jira-to-generator flow, LangChain model selection, safe errors, and API-base URL override.
- Update `01_A_LOG.md` with sanitized decisions, API contract, test/screenshot evidence, and approval state after every phase.
- If an API or authorization decision is unspecified, stop and request clarification instead of inventing a contract.

## Verified current frontend architecture

- React 18 + TypeScript + Vite. Root `npm run dev` runs frontend and backend; backend also starts Swagger on its separate port.
- Generator form and results are in `frontend/src/App.tsx`; network calls are in `frontend/src/api.ts`; API types are in `frontend/src/types.ts`.
- Generation calls `POST /api/generate-tests` with story details, task, and optional model ID. Response includes generated cases and provider/model/token/fallback metadata.
- There is no current conversation ID, transcript/history UI, or history API client.
- Jira credentials use a separate encrypted browser storage module. Do not mix Jira API keys with conversation data.
- Backend currently has no authentication/user identity. A conversation ID alone does not provide account-level authorization for sensitive history.

## Proposed frontend contract (must match the approved backend contract)

- On the first generation, omit `conversationId`; backend returns a cryptographically random ID plus `executionId` and persisted-record ID.
- Persist the returned `conversationId` in browser storage only after the backend confirms persistence succeeded. Send it on later `POST /api/generate-tests` requests.
- Provide an explicit “New conversation” action that clears the active conversation ID and visible history, without deleting server-side records unless a deletion API is separately approved and implemented.
- Load history with `GET /api/generate-tests/:conversationId/history?limit=<bounded>` and render turns in chronological order. Handle loading, empty, unavailable, malformed, and authorization responses without exposing internal service details.
- Show each turn's creation timestamp, user query/story, generated cases, and model metadata only when present in the approved response.
- Do not imply that a generation was persisted unless the API confirms it. Explain safe retry behavior if the API reports a persistence failure.
- Treat history as sensitive user content: do not include it in logs/analytics and clear it from the visible UI on switching conversations.

## Phase 1 — Architecture and prompt preparation (complete)

No frontend or runtime code changes. Record the current UI/API boundary, missing conversation state, proposed API flow, and history-access decision in `01_A_LOG.md`.

## Phase 2 — Backend API contract

Owned by `prompts/backend-langchain-persistent-memory.prompt.md`. Do not implement frontend changes until backend routes, schemas, identifiers, persistence semantics, and security ownership are approved and available.

## Phase 3 — Conversation and history UI (complete)

1. Add conversation state and storage using the approved contract. Prefer a small typed helper over coupling storage logic into form rendering.
2. Preserve existing manual generation and Jira issue generation. When a Jira story lacks required fields, explain which field must be supplied rather than sending invalid data.
3. Add history loading/rendering and “New conversation” behavior. Avoid any interface that exposes server credentials.
4. Handle server-side authorization/ownership errors and Mongo unavailability distinctly with user-safe text; do not surface stack traces, Mongo error messages, or connection details.
5. Add focused tests for new-conversation flow, conversation ID persistence/reuse, history display, empty history, and API failure handling. Keep existing generation and Jira behavior intact.
6. Typecheck/build the frontend and verify frontend requests match the backend schemas exactly.

**Phase 3 completion evidence (2026-11-27):** Added browser-local active conversation ID storage, generation ID reuse, bounded history loading/rendering, refresh and New conversation actions, and safe handling for empty, malformed, unavailable, and unauthorized history responses. The UI explicitly warns that this unauthenticated API is local/single-user only. Storage/API unit tests, browser integration flows, frontend typecheck/build, and the full runtime-validation plan passed. A synthetic-data browser snapshot was captured in the session (not saved as a workspace file).

**Phase 3 gate:** Stop after frontend work. Report the exact endpoints/body/response consumed, pass/fail UI cases, screenshot reference, and wait for approval.

## Phase 4 — Swagger, CORS, coordinated runtime, and end-to-end verification (complete)

After separate approval, run the root `npm run dev` and verify frontend, backend, and Swagger work together; verify CORS; create a conversation, generate multiple turns, restart app/browser as applicable, and retrieve the same conversation history. Use mocks or an approved test database for deterministic tests; do not expose real `.env` values in screenshots. Separate live Mongo/LLM evidence from mocked evidence.

**Phase 4 completion evidence (2026-11-27):** Root `npm run dev` started frontend, backend, and Swagger together. Live health/OpenAPI/Swagger and allowed/rejected CORS probes passed. A deterministic browser flow exercised two mocked generation turns, conversation-ID reuse, reload/history restore, and New conversation clearing. Backend API routes were validated separately with in-memory store tests. No approved test database was provided, so no live MongoDB writes or LLM calls were made; real persistence remains unverified.

**Phase 4 gate:** Stop here. Any future phase requires separate user approval.

## Phase 5 — Security ownership and data-lifecycle readiness (assessment complete)

- The browser stores and sends only the conversation UUID; it has no authenticated user identity or ownership token contract.
- The UI handles `401`/`403` defensively, but the current backend does not enforce ownership. Do not imply that these UI states secure conversation history.
- No retention/deletion behavior or API exists. Do not add a deletion control or promise deletion until the backend policy/API is approved.
- **Phase 5 assessment evidence (2026-11-27):** Read-only review confirmed the current single-user limitation and missing identity/lifecycle contract. No UI/API changes or browser data changes were made.

**Phase 5 gate:** Stop. Before implementing shared-use UI, obtain user approval of the authentication/identity source, ownership rules, retention/deletion policy, and corresponding backend API contract.

## Phase 6 — Enforce the documented local-only boundary (complete)

- No frontend behavior/API contract changed. The Vite dev server remains on `localhost`; its configured API URL remains compatible with the backend's loopback-only listener.
- **Phase 6 evidence (2026-11-27):** Root `npm run dev` started the frontend, backend, and Swagger; frontend, API health, and Swagger returned `200`. No credentials or conversation contents were exposed and no browser history data was changed.

**Phase 6 gate:** Stop. No shared-use frontend/auth work is authorized until the user approves an identity source, ownership policy, retention/deletion behavior, and corresponding backend contract.

## Phase 7 — Configured generation-history collection (complete)

- No frontend request or response contract changed. The backend now stores generation records in the configured `MONGODB_COLLECTION` by default; LangChain message history remains in its separate backend collection. Mongo configuration and secrets remain server-side.
- **Phase 7 evidence (2026-11-27):** Backend mapping tests, typecheck, and backend suite passed. No live database writes were made and no UI change/snapshot was applicable.

**Phase 7 gate:** Stop. Confirm persistence against an approved isolated MongoDB before claiming a live end-to-end pass.

## Phase 8 — Expand/collapse and clear-history controls (complete)

- The overall conversation history panel is collapsible with accessible `Expand`/`Collapse` controls; it starts expanded to preserve the existing display behavior.
- Each conversation turn also has its own accessible `Expand`/`Collapse` control. Turns start expanded, can be toggled independently, and are keyed by execution ID. Starting a new conversation or successfully clearing history resets the per-turn toggle state.
- `Clear history` is shown for an active conversation and requires an explicit confirmation. It calls the backend DELETE endpoint, then clears the active conversation ID and visible history only after server success. The current result remains visible. On failure, the active ID/history remain and a safe error is shown.
- `New conversation` remains a local detach/reset action; it does not delete server records.
- **Phase 8 evidence:** Frontend API tests cover `204` delete success, `503` failure, and rejection of an unexpected success status. Browser smoke previously verified the overall history panel toggle. After adding per-turn toggles, workspace typecheck passed, all 34 workspace tests passed (11 frontend, 23 backend), and the frontend production build passed. The per-turn control was not separately browser-smoke-tested because no history record was available to display. No actual MongoDB delete or generation was run; no API contract or environment variable changed.

**Phase 8 gate:** Stop. Keep use local-only until authentication/ownership and data lifecycle policies are approved.

## Required frontend handoff for each phase

For every API consumed or added, include:

- Method, endpoint, headers, body, path/query parameters.
- Success/failure statuses and sanitized sample responses.
- Which non-secret identifiers/scripts/environment variables are passed to or received from the backend; explicitly state that Mongo/LLM secrets are never sent.
- Pass/fail UI scenarios and persistence outcome.
- Tests/build evidence and screenshot path (or why not applicable).
- Explicit request for approval before continuing.

