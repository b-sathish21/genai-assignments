# Backend Prompt: LangChain Persistent Memory with MongoDB

## Execution and safety rules

- Implement only a phase the user explicitly approved. After each phase, report the API/config/scripts/test evidence and stop for approval before proceeding.
- Keep provider credentials and the MongoDB connection string server-side. Never print `.env` values, MongoDB URIs, API keys, query text, generated content, or serialized message bodies in logs or reports.
- Read only existing `.env` values needed at runtime. The names currently present include `MONGODB_URI`, `MONGODB_DB_NAME`, and `MONGODB_COLLECTION`; do not echo their values.
- The user has explicitly identified `MONGODB_COLLECTION` as the desired generation-history target. Use it as the default for generation records; `MONGODB_GENERATION_HISTORY_COLLECTION` can override it. Keep LangChain message documents in their own collection (`MONGODB_MEMORY_COLLECTION`, default `conversation_memory`). Source inspection found no implemented RAG/vector retrieval path.
- Preserve Express/TypeScript/Zod, the current LangChain model-switching service, existing generation contract compatibility, Jira behavior, CORS allowlisting, Helmet, and Swagger running on its separate port.
- Avoid deprecated LangChain memory abstractions. Check installed package versions and use a supported LangChain MongoDB message-history integration (such as `@langchain/mongodb` with `MongoDBChatMessageHistory`) and the current runnable/history APIs. Add only needed dependencies.
- Update `01_A_LOG.md` at each phase with sanitized decisions, API contracts, questions/answers, validation, and approval status.
- Do not include production secrets or actual `.env` values in Swagger examples or test fixtures.

## Verified current architecture

- Monorepo root scripts: `npm run dev` starts backend and Vite frontend; `npm test` and `npm run typecheck` are available.
- Backend: Express 4 + TypeScript + Zod, with LangChain core/OpenAI integration and `ModelSwitchingService` already implemented.
- `POST /api/generate-tests` validates a story, calls the model-switching service, validates generated cases, and returns test cases plus provider/model metadata. It has no conversation ID, execution ID, database persistence, or history retrieval today.
- `GET /api/generate-tests/models` returns configured model identifiers only.
- Current prompt creation lives in `backend/src/prompt.ts`; model invocation/fallback lives in `backend/src/llm/modelSwitching.ts`.
- Backend configuration loads root `.env`. Existing MongoDB settings are present by name, but a search of backend/frontend source found no MongoDB driver/client, database access, vector store, or retrieval path.
- Frontend generator state and form are in `frontend/src/App.tsx`; API calls are in `frontend/src/api.ts`; shared request/response interfaces are in `frontend/src/types.ts`. There is no conversation/history UI.
- Root `npm run dev` currently starts the backend (which also runs Swagger on its separate port) and frontend. Keep this single-command behavior.
- Existing backend validation returns stable `400` field details. Do not weaken required story fields or generated-output validation.

## Recommended persistence contract (approval required before implementation)

Use the existing server-side `MONGODB_URI` and `MONGODB_DB_NAME` settings; do not expose them to the browser. The explicitly requested `MONGODB_COLLECTION` is the fallback target for generation-history records; `MONGODB_GENERATION_HISTORY_COLLECTION` overrides it when configured.

Recommended separation:

1. A LangChain message-history collection configured by a new `MONGODB_MEMORY_COLLECTION` variable, e.g. a development default such as `conversation_messages`. Store LangChain-compatible Human/AI message documents keyed by `conversationId`.
2. A generation-record collection configured by `MONGODB_GENERATION_HISTORY_COLLECTION`, falling back to the existing `MONGODB_COLLECTION` (the user-requested target). Store one immutable generation record per completed generation with Mongo-generated record `_id`, `conversationId`, UUID `executionId`, user query fields, generated test cases, model/provider/fallback/token metadata, and UTC `createdAt`.

The two collections have different schemas and should not be mixed into one LangChain message-history collection. The final choice of one vs. two collections is a user decision recorded at the Phase 1 gate. Never silently create a vector-store collection or modify existing RAG data.

Recommended request/response evolution, subject to approval:

- Keep `POST /api/generate-tests`; add optional `conversationId` to the request. If omitted, server creates a cryptographically random UUID. Return `conversationId`, unique per-request `executionId`, and a `memoryRecordId` (Mongo record ID) along with the backward-compatible response.
- Add `GET /api/generate-tests/:conversationId/history?limit=<bounded>` to return persisted generation turns chronologically, including user query, generated cases, model metadata, and timestamps. Validate UUID, cap `limit`, and avoid returning Mongo internals or provider credentials.
- Load prior messages for this conversation into the LangChain generation runnable. Bound context to a configured, documented recent-turn/token window; preserve the current system prompt as the authority and treat history as untrusted context.
- Persist messages and generation metadata before returning success. Define safe behavior for partial failures; do not return a success-shaped response when persistence failed.
- Current API has no authentication or user identity. Do not claim multi-tenant authorization. Before exposing history beyond a local/single-user demo, decide and implement ownership/authentication or explicitly approve a single-user deployment constraint. Conversation UUID secrecy alone is not account authorization.

## Phase 1 — Architecture, prompt, and decisions (complete before implementation)

Record source evidence, current APIs, Mongo settings by name only, absence of implemented RAG/DB usage, the proposed collection/data model, data-access risks, and the open decisions below in `01_A_LOG.md`. Prepare a separate frontend prompt. Do not change runtime code or install dependencies.

### Phase 1 decision gate

Stop and request user approval for:

- One collection or the recommended two collections; confirm whether `MONGODB_COLLECTION` is reserved for vector/RAG data.
- History access/security model given that no user authentication currently exists.
- Retention/deletion expectation (recommended for local prototype: retain until explicitly deleted; do not add TTL without approval).
- Conversation UI preference (recommended: one active persistent conversation with a “New conversation” action).
- Approval to begin Phase 2 backend work.

## Phase 2 — Backend persistence and LangChain memory (requires approval)

1. Add and configure the MongoDB client and supported LangChain message-history integration. Reuse existing URI/database settings at runtime; validate missing/invalid settings and fail explicitly. Never log the connection string.
2. Add indexes needed for conversation lookups and chronological pagination. Use a unique execution ID and an appropriate unique key/idempotency policy. Handle Mongo client lifecycle cleanly.
3. Evolve generation to accept an optional validated conversation ID and load recent history into a LangChain runnable without changing existing behavior for requests without a conversation.
4. Generate the execution ID per generation and persist user query, actual generated test-case JSON, conversation/execution/memory-record identifiers, model/provider/fallback/token metadata, and UTC generation time.
5. Add `GET /api/generate-tests/:conversationId/history?limit=<bounded>` with input validation, a bounded result size, stable response types, and the approved ownership/security rule. Never allow arbitrary Mongo query filters from the client.
6. Make persistence failure visible with a stable non-success API response. Avoid duplicate generations where feasible; document how retries/idempotency work and do not silently claim persistence.
7. Keep memory inputs bounded and guard against history being treated as trusted instructions. Preserve schema validation for the model response.
8. Add mocked unit/integration tests for ID generation, context reuse across requests, persistence shape, ordering/pagination, missing Mongo configuration, duplicate/retry behavior, storage failure, and unauthorized/invalid conversation IDs. Do not require live LLM credentials. Use an isolated Mongo test instance only if the approved environment provides one.
9. Run backend typecheck/build/tests and dependency audit.

**Phase 2 gate:** Stop. Report all changed files, the API contract, Mongo collection/index names, environment-variable names/purpose (values redacted), scripts, pass/fail examples, and test evidence. Wait for approval before frontend changes.

## Phase 3 — Swagger contract and backend CORS/security (complete)

1. Add the approved request/response schemas and all status codes for generation and history routes to the OpenAPI document served by the existing Swagger UI on the separate port.
2. Use synthetic examples only. Do not include connection strings, credentials, real user stories, or stored conversation data.
3. Verify CORS permits only configured frontend and Swagger origins; no wildcard with credentials. Apply safe limits to JSON size, history page size, and request identifiers.
4. Ensure logs exclude user story content, history messages, generated test cases, credentials, and Mongo URIs.
5. Probe Swagger UI and OpenAPI JSON and test allowed/rejected origins.

**Phase 3 completion evidence (2026-11-27):** OpenAPI now documents generation IDs and the bounded history endpoint; exact-origin CORS validation, 1 MB body limits, and sanitized `400`/`413` handling are implemented. Swagger/OpenAPI, CORS allow/reject, oversized-body, backend tests/build, and the full runtime-validation plan passed. The history endpoint remains unauthenticated and is restricted by documented policy to local/single-user use pending an approved ownership model.

**Phase 3 gate:** Stop with the complete API handoff and wait for approval before any further phase.

## Phase 5 — Security ownership and data-lifecycle readiness (assessment complete)

- The history API validates conversation UUIDs and limits but has no caller authentication or conversation ownership check. UUID values and CORS are not authorization.
- Existing Swagger documentation limits the API to local/single-user use. No retention/deletion policy or API is defined.
- Do not add an identity provider, owner field, retention period, or deletion behavior without explicit user decisions. Before shared/production use, obtain the approved identity source, owner-scoping rules, retention/deletion requirements, and isolated verification boundary.
- **Phase 5 assessment evidence (2026-11-27):** Read-only review confirmed the current history route, persistence/index setup, and documented single-user constraint. No runtime code/API changes or live MongoDB/LLM calls were made.

**Phase 5 gate:** Stop. The next implementation phase requires user approval of identity/ownership, retention/deletion, and isolated test-boundary decisions.

## Phase 6 — Enforce the documented local-only boundary (complete)

- Until identity/ownership and retention decisions exist, keep this unauthenticated history API local-only.
- Bind the API server to `127.0.0.1`; keep Swagger loopback-bound. Do not add authentication, retention, or deletion behavior by inference.
- **Phase 6 evidence (2026-11-27):** API host is now loopback-only. Backend typecheck and all 18 backend tests passed. Root dev startup succeeded; socket inspection confirmed API and Swagger loopback listeners and health/Swagger/frontend probes returned `200`. No MongoDB writes or LLM calls were made.

**Phase 6 gate:** Stop. Do not expose the API beyond the local machine until an authenticated ownership model and data-lifecycle policy are approved and implemented.

## Phase 7 — Persist generation history to the configured collection (complete)

- Use `MONGODB_DB_NAME` for the database and `MONGODB_COLLECTION` as the default generation-history collection, while keeping LangChain message history separate. Honor `MONGODB_GENERATION_HISTORY_COLLECTION` as an explicit override.
- **Phase 7 evidence (2026-11-27):** Generation records now target the collection specified by the user; added tests for the configured-name fallback, explicit override, and distinct collection requirement. Backend typecheck and tests passed. No live MongoDB/LLM calls were made.

**Phase 7 gate:** Stop. A live persistence test requires an approved isolated MongoDB target; do not test against production data.

## Phase 8 — Clear persisted conversation history (complete)

- Added idempotent `DELETE /api/generate-tests/:conversationId/history`. Validate UUID and transactionally delete the LangChain message document and generation records. Return `204` even if no records exist; return `400` for invalid IDs and `503` for unavailable storage. No auth/ownership is added; the existing loopback-only boundary remains required.
- Documented the endpoint in OpenAPI/Swagger. No request body or secret-bearing configuration is accepted.
- **Phase 8 evidence (2026-11-27):** Route tests verify deletion of both in-memory message/history data, idempotent not-found behavior, invalid ID, and storage failure. Swagger contract tests, backend typecheck/build, and the backend suite passed. No live MongoDB deletion was executed.

**Phase 8 gate:** Stop. Do not expose this unauthenticated deletion API beyond the local-only environment.

## Required backend handoff for each phase

For every API added or changed, include:

- Method, endpoint, headers, body, path/query parameters.
- Success/failure HTTP statuses and sanitized JSON examples.
- `MONGODB_URI`, `MONGODB_DB_NAME`, existing `MONGODB_COLLECTION`, and any new collection variable names with purposes (never values).
- Scripts invoked/started and environment variables passed to the next service; variables/scripts received from the frontend.
- Pass/fail scenarios, persistence semantics, and what happens if LLM success is followed by Mongo failure.
- Tests/build/audit evidence; screenshot path or `Not applicable (no UI change)`.
- Explicit request for approval before the next phase.

