# Project Communication and Change Log

## Carried-forward decisions

- Conversation history and generated test cases are stored by the backend; the frontend only retains the active conversation ID.
- MongoDB credentials and model-provider secrets remain server-side. No live MongoDB generation or deletion is used for local UI validation.
- Clear History deletes the active conversation only after explicit user confirmation and confirmed backend success. New conversation only detaches the current view.
- The history API remains local-only; do not expose it to shared use without an approved authentication/ownership design.
- Detailed backend and frontend phase instructions remain in `prompts/backend-langchain-persistent-memory.prompt.md` and `prompts/frontend-langchain-persistent-memory.prompt.md`.

## Current update — individual conversation expand/collapse

**Request:** Add expand/collapse controls for each individual conversation in the history list.

**Decision:** Preserve existing behavior by showing each history turn expanded initially. Each turn toggles independently, keyed by its execution ID. Reset per-turn toggle state when starting a new conversation or after successful history deletion.

**Implementation:** Added per-turn accessible Expand/Collapse buttons with `aria-expanded` and `aria-controls`. No backend, API, MongoDB, environment-variable, or secret-handling changes were made.

**API handoff:** None; no endpoint contract changed.

**Validation:** Workspace typecheck passed; all 34 workspace tests passed (11 frontend, 23 backend); frontend production build passed.

**Snapshot:** Not captured. No history record was available in the browser to demonstrate the individual control; no live generation was submitted.

**Open questions:** None.
