# M2 Implementation Plan — ModelClient and Groq Integration

**Project:** Personal AI Engineering Brain  
**Date prepared:** 2026-12-27  
**Chat / Node / Day:** Chat 2 / Node 1 / Day 1  
**Milestone:** Step 1, M2 — ModelClient and Groq Integration  
**Approval:** Approved by Ayush on 2026-12-27  
**Execution status:** Handoff prepared; Antigravity execution has not yet been evidenced.

## 1. Authoritative scope and approval

Follow the approved M2 proposal in `00_PROJECT_CONTROL/ROADMAP.md` and approval record:
`06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone2_ModelClientAndGroqIntegration.md`.

Selected design: **Option A — temporary stateless local integration route/test harness**.

The source repository currently contains the M1 baseline:
- `backend/app/main.py`: minimal FastAPI app and `GET /api/v1/health`.
- `backend/requirements.txt`: FastAPI, Uvicorn, python-dotenv.
- `backend/.env.example`: APP_NAME, APP_ENV, API_HOST, API_PORT.
- No LLM provider SDK, model service, database, or chat endpoint is present in the inspected M1 baseline.

Before editing, inspect the current working tree and source branch again. Do not assume the remote baseline is unchanged from the above snapshot.

## 2. Mandatory architecture boundaries

1. Keep a provider-independent `ModelClient` interface and application-owned request/response/error types.
2. Keep Groq SDK imports, provider-specific payload mapping, response extraction, and provider error translation inside the Groq adapter module.
3. Use only the approved initial model `openai/gpt-oss-120b`; one shared model only. No model routing, per-agent model selection, or second provider.
4. Centralize the single-turn prompt builder. Preserve clear system/user role separation and treat the user message as untrusted input. Do not add tools or autonomous actions.
5. Use a temporary integration surface only. Preferred route path if an HTTP route is needed: `POST /api/v1/dev/model-check`. It must be registered only when `APP_ENV=development`; it must fail closed when the environment is missing or not development. An equivalent local test harness is acceptable if it verifies the complete service → ModelClient → Groq adapter → real Groq API path.
6. The temporary route/harness is stateless: no conversation/message persistence, history, or idempotency storage. Do not implement or advertise the final `POST /api/v1/chat` endpoint in M2.
7. Keep the existing health endpoint behaviour intact.
8. Do not add PostgreSQL, SQLAlchemy, Alembic, frontend chat UI, RAG, embeddings, LangChain/LangGraph, agents, tools, streaming, authentication, multi-user support, or deployment.

## 3. Implementation tasks

### M2-T1 — Inspect and design before coding
- Inspect current backend structure, Python version guidance, environment loading, app construction, and existing tests.
- Select a small maintainable module layout consistent with the actual repository.
- Confirm the currently supported Groq SDK interface and model parameters from authoritative provider/SDK documentation before implementation.
- Record the selected SDK/package version and why it supports the required model and settings.
- Specify exact timeout, retryable error/status mapping, backoff/jitter, and normalized error codes before coding. Respect the approved Retry-After ceiling.
- Do not silently change approved scope. Escalate any material conflict for review.

### M2-T2 — Provider-independent contract
- Define application-owned model request/response types and a `ModelClient` protocol/interface.
- Define a small normalized error taxonomy suitable for the service/API layer.
- Ensure the service does not import Groq SDK classes or inspect raw Groq response objects.

### M2-T3 — Groq adapter and settings
- Add the official Groq SDK dependency using a deliberate compatible version constraint.
- Add validated backend settings for Groq API key, model ID, reasoning effort, max output tokens (initial target 2048), and request timeout.
- Keep secrets in backend environment only; update `.env.example` with placeholders only.
- Disable SDK-managed retries so the adapter is the sole retry owner.
- Translate provider response and provider errors into application-owned types.

### M2-T4 — Prompt builder and service
- Add one centralized minimal single-turn prompt builder with system and user messages.
- Keep system instructions controlled by backend code/configuration; do not allow the request body to override system instructions.
- Add a service that invokes the interface and returns a normalized answer.
- Detect empty output and provider finish conditions indicating truncation/incompleteness. Never silently label incomplete output as complete.

### M2-T5 — Temporary local integration surface
- Prefer `POST /api/v1/dev/model-check` only if a route provides useful end-to-end verification.
- Route request should accept one bounded non-empty user message; response should expose only normalized answer/model metadata and safe error information.
- Register route only in explicit development environment; tests must prove it is absent or unavailable otherwise.
- No browser/frontend integration, persistence, or production route registration.

### M2-T6 — Reliability and error handling
- Maximum two automatic retries after the initial attempt, only for approved eligible transient failures.
- Respect provider `Retry-After`; if the required wait exceeds 30 seconds, stop retrying and return a clear normalized error.
- Never retry authentication failures or invalid requests.
- Apply bounded timeout and backoff/jitter; ensure retry sleeps and total request duration are bounded.
- Treat timeout ambiguity honestly: no exactly-once provider-execution claim.
- Do not return stack traces, API keys, raw sensitive provider payloads, or private diagnostics to the client.

### M2-T7 — Automated and manual verification
- Add unit tests for contract/service/prompt behaviour and mocked adapter responses.
- Add retry call-count/classification/Retry-After tests, timeout tests, auth/invalid-request no-retry tests, empty/truncated-output tests, and normalized-error leakage tests.
- Add local-route environment guard tests if a route is used.
- Run the full backend test suite and existing health endpoint regression test.
- Ayush performs one real local Groq request using his local key; never ask him to paste the key into chat or commit it.
- Record exact commands, results, limitations, and commit SHA only when evidence is available.

## 4. Acceptance criteria

Use the M2-AC1 through M2-AC11 table in the approved roadmap as the acceptance authority. No criterion is passed without recorded evidence. At minimum, evidence must include:
- Code review showing provider independence and adapter isolation.
- Mocked tests covering all retry/error/output edge cases.
- Proof the temporary route is local-development-only, or equivalent harness is local-only.
- Passing backend tests and health regression check.
- Ayush's real local provider request result.
- Secret/configuration review and source commit SHA.

## 5. Execution and repository controls

- **Antigravity:** implementation executor, only within this plan and approved M2 scope.
- **ChatGPT:** review architecture, implementation diffs, tests, and evidence; identify issues with reasons.
- **Ayush:** project authority, local real-provider verification, and final M2 acceptance.
- Work locally first. Do not deploy.
- Do not push or commit to GitHub unless Ayush separately authorizes the specific push/commit action; local implementation approval is not blanket GitHub-push permission.
- Do not modify the records repository as a substitute for source implementation.
- Do not start M3 when M2 work is complete; M3 requires separate explicit approval.

## 6. Handoff prompt for Antigravity

Implement **Step 1, Milestone 2 — ModelClient and Groq Integration** in the currently open local source repository.

Ayush has explicitly approved M2 implementation. Read and follow the approved M2 proposal in the records repository and this implementation plan. Selected design is Option A: a temporary stateless local-only integration route or equivalent local test harness.

Start by inspecting the current working tree and backend structure. Confirm the current SDK documentation and exact Groq model parameter support before choosing implementation details. Write a short design summary (module layout, SDK version, settings, timeout/retry classification/backoff, normalized error codes, local-only guard) before coding. Then implement the approved tasks and tests.

Hard constraints:
- Keep ModelClient provider-independent; Groq SDK details stay inside the adapter.
- Use only `openai/gpt-oss-120b`.
- Keep secrets backend-only.
- Disable SDK automatic retries; implement at most two adapter retries after the initial attempt for eligible transient failures only.
- Respect Retry-After; if required wait is over 30 seconds, stop retrying.
- Do not retry auth or invalid-request failures.
- Detect timeout, empty, and truncated/incomplete output.
- The temporary integration route must be development-only and fail closed outside explicit local development. It is not the final `POST /api/v1/chat`.
- No persistence/database, final chat lifecycle, frontend UI, memory/RAG, agents/tools, streaming, auth, multi-user, or deployment.
- Preserve `GET /api/v1/health`.
- Do not commit or push to GitHub unless Ayush separately instructs you to do so.

After implementation, provide:
1. Changed-file list and concise design explanation.
2. Dependency/version changes.
3. Test commands and actual outputs/results.
4. Retry/error/output handling evidence.
5. Proof the temporary route is disabled outside development (or harness is local-only).
6. Manual local run instructions for Ayush's real Groq verification.
7. Any known limitations and the local git diff/status.
Do not claim a test passed unless you ran it. Do not claim the milestone is complete; Ayush makes final acceptance decision.
