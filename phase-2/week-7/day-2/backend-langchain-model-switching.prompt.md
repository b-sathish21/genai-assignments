# Backend Prompt: LangChain Model Switching

## Operating rules

- Work only in the phase explicitly approved by the user. Stop at that phase's gate and wait for approval before continuing.
- Treat the existing source and `.env` files as authoritative. Never print, copy, commit, or include secret values in logs, examples, reports, screenshots, or Swagger examples. Never add provider credentials to frontend configuration.
- Do not infer chat providers from embedding configuration. Confirm the approved fallback provider/model set before implementing fallback. The current chat integration is Groq; the Mistral/OpenAI model settings currently describe embeddings.
- Preserve the existing Express/TypeScript/Zod architecture, endpoint compatibility, and Jira behavior. Avoid unrelated refactors.
- At each completed phase, update `01_A_LOG.md` with sanitized decisions, changes, tests, and API details. Do not copy secret values into it.
- Include a progress screenshot only when a phase changes visible UI. No screenshot is applicable to backend-only phases.

## Architecture evidence to preserve

- Backend: Express 4 + TypeScript; `backend/src/server.ts` loads the root `.env`, configures CORS and JSON parsing, then mounts `/api/generate-tests` and `/api/jira`.
- Generation: `backend/src/routes/generate.ts` validates `GenerateRequestSchema`, builds the existing system/user prompts, calls `GroqClient`, and validates the model output with `GenerateResponseSchema`.
- Current LLM integration: `backend/src/llm/groqClient.ts` sends a raw OpenAI-compatible chat-completions request to configured Groq settings. The response exposes `model`, `promptTokens`, and `completionTokens`.
- Shared request/response contracts are in `backend/src/schemas.ts`. Preserve the existing `POST /api/generate-tests` request and response shape for clients that do not send model-selection fields.
- The root `.env` is ignored by `.gitignore`. Read configured values at runtime; only report variable names and whether required values are configured. Do not echo values.
- Existing configuration includes backend `PORT`, `CORS_ORIGIN`, and Groq base/key/model settings. Existing Mistral/OpenAI settings are embedding-related; do not treat them as chat configuration or fallback candidates.
- `frontend/.env` currently targets the backend's configured port. `frontend/src/api.ts` has a different hard-coded default; resolve this mismatch without breaking the existing env-based URL.
- Current backend diagnostics log Groq key fragments and full prompts/responses. Remove sensitive-value and user-content logging as part of the LLM integration.

## Phase 1 — Architecture and prompt preparation (complete)

No source/dependency changes. Record the current contracts, missing fallback-model configuration, port/CORS/Swagger integration needs, and open decisions in `01_A_LOG.md`.

## Phase 2 — Backend LangChain integration (requires approval)

1. Select the LangChain chat-model package(s) that fit the approved providers and the existing configured API endpoints. Add only required dependencies.
2. Introduce a typed, allowlisted model/provider configuration and model-selection policy. Support the approved task-specific default and permitted explicit selection. Never instantiate a provider from arbitrary request strings.
3. Keep the existing generation endpoint backward compatible. Any new selection properties must be optional, validated, and restricted to configured IDs.
4. Add a safe model-catalog endpoint only if the approved frontend contract requires it. Return public provider/model identifiers and supported task metadata only—never keys, key fragments, environment values, or upstream diagnostics.
5. Implement bounded retry/fallback for approved model candidates on rate limits (HTTP 429), temporary provider/model unavailability, and retryable network/5xx failures. Honor `Retry-After` where practical. Do not loop indefinitely or fallback on invalid user input or invalid generated output. Define explicit behavior when no fallback is configured.
6. Preserve Zod validation of input and generated test-case output. Return the actual successful provider/model and clear, non-sensitive fallback metadata if the agreed contract includes it.
7. Map provider failures to stable API responses; avoid leaking upstream response bodies, prompts, credentials, or stack traces to clients or logs. Log only safe event/status/model identifiers.
8. Add focused tests for configured selection, task policy, successful fallback after 429 and model-unavailable responses, exhausted fallbacks, invalid input, and invalid provider output. Mock provider calls; tests must not require live credentials.
9. Run the backend typecheck/build and focused tests.

**Phase 2 gate:** Stop after backend implementation and report the changed files, test evidence, configuration-variable names, and complete API contract. Do not modify the frontend or proceed to Phase 3 without explicit approval.

## Phase 3 — Frontend implementation

Owned by `prompts/frontend-langchain-model-switching.prompt.md`. Backend work is limited to resolving API-contract questions; do not edit frontend files in this phase.

## Phase 4 — Swagger, CORS, and coordinated development startup (requires approval)

1. Publish the approved OpenAPI contract in a Swagger HTML UI on its own configured port, separate from the API and frontend ports. The UI must target the actual API URL and permit Try-it-out for approved endpoints.
2. Document request/response schemas and status codes, but use placeholders for all credentials and mark secret fields as password-format. Do not include real `.env` data in examples.
3. Restrict credentialed CORS to configured frontend and Swagger origins. Do not use wildcard origins with credentials. Reject unapproved origins.
4. Ensure root `npm run dev` starts backend, frontend, and Swagger together and that shutdown/errors from each process remain visible. Use existing `.env` values where present; make any new port/config defaults explicit and documented.
5. Add focused tests/checks for allowed and rejected origins, Swagger document validity/Try-it-out URL, and coordinated startup.

**Phase 4 gate:** Stop and report the API/UI URLs, all ports and environment-variable names (values redacted), scripts, contract, and pass/fail checks. Wait for approval before Phase 5.

## Phase 5 — Final integration verification

Verify API-to-UI model selection and generation, configured fallback behavior, Jira compatibility, CORS, Swagger Try-it-out, and `npm run dev` startup. Run the smallest relevant test/build commands, then report pass/fail samples and update `01_A_LOG.md`. Do not claim success for an unconfigured fallback target or an untested live-provider behavior.

## Required phase handoff report

For every API added or changed, report:

- Endpoint and method
- Required headers
- Request body and query/path parameters
- Success and failure status codes with sanitized sample bodies
- Environment-variable **names** and purpose; never values
- What environment variables/scripts the API passes to the next layer
- What environment variables/scripts it receives from the previous layer
- Pass and fail scenarios, including 429/model-unavailable fallback outcomes
- Tests run and results
- Screenshot path, or `Not applicable (no visible UI change)`

