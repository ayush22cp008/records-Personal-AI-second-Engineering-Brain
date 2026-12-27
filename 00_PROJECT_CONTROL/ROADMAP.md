# ROADMAP

Planned execution tracker for **Personal AI Engineering Brain**.

## How to use this roadmap

- This file tracks practical milestones, estimated effort, dependencies, and progress.
- The approved seven-step sequence remains governed by `Personal_AI_Brain_Build_Order_Plan.md`. This roadmap does not change that sequence or the approved architecture.
- Plan in **focused working days / flexible work windows**, not fixed daily deadlines. Ayush's normal availability is approximately **5–6 hours when available**, but actual time may be lower or higher depending on the day.
- Estimates are planning ranges, not promises. Re-estimate when evidence, blockers, or implementation discoveries justify it.
- Update task status, actual effort, blockers, commits, and test evidence as work progresses.
- A milestone is complete only after its acceptance criteria are demonstrated and Ayush explicitly accepts it.
- Do not begin a proposed milestone until its detailed scope, implementation task, and acceptance criteria are approved.

## Current execution overview

| Step | Capability | Status | Planning approach |
|---|---|---|---|
| 1 | Personal Coding Partner | In progress | Detailed milestones tracked below |
| 2 | Memory + RAG | Not started | Plan when Step 1 is accepted |
| 3 | Evaluation (small) | Not started | Plan when Step 2 is accepted |
| 4 | Coding Agent + Review Agent | Not started | Plan when Step 3 is accepted |
| 5 | Tool Control Plane + Security | Not started | Plan when Step 4 is accepted |
| 6 | Manager + Multi-Agent + Runtime | Not started | Plan when Step 5 is accepted |
| 7 | Advanced / Future capabilities | Not started | Scope one capability at a time, in the approved order |

The seven-step order and each step's overall completion gate remain defined in `Personal_AI_Brain_Build_Order_Plan.md`.

## Step 1 — Personal Coding Partner

**Overall status:** In progress

**Overall completion gate:** Use the Personal Coding Partner daily for real web-development work for at least 1–2 weeks, then publish a README and short demo. This real-use validation is a flexible calendar window, not a fixed daily work schedule.

### Milestone tracker

| Milestone | Deliverable / scope | Estimated focused effort | Status |
|---|---|---:|---|
| M1 — Foundation and Configuration | Minimal Next.js + TypeScript frontend, Python + FastAPI backend, environment/configuration baseline, health endpoint, local run instructions, and initial manual verification. | Completed | Accepted — 2026-12-27 |
| M2 — ModelClient and Groq integration | Implement the provider-independent `ModelClient` contract, Groq adapter for `openai/gpt-oss-120b`, single-turn service, and temporary stateless local-only integration route/test harness. This is not the final persistence-aware chat API. | 2–4 focused working days | Approved — implementation authorized; evidence pending |
| M3 — PostgreSQL and Persistent Conversations | Add local PostgreSQL, SQLAlchemy 2.0 / Psycopg 3, Alembic migrations, and durable conversation/message history. Define and review the detailed schema, transaction boundaries, idempotency, and generation lifecycle before implementation. This is chat-history persistence, not cross-chat memory or RAG. | 4–7 focused working days | Proposed — not started |
| M4 — Frontend Chat Experience | Build the chat interface and connect it to the backend APIs: create/list/open conversations, send messages, loading/error states, and retry behaviour within the approved Step 1 scope. | 3–5 focused working days | Proposed — not started |
| M5 — Integration, Verification, and Public Artifact | Verify end-to-end frontend/backend/database/model workflows, fix demonstrated issues, record automated and manual test evidence, prepare README and a short demo, and begin real-work validation. | 3–5 focused working days, plus the 1–2-week real-use validation window | Proposed — not started |

**Estimated remaining build effort:** 12–21 focused working days for M2–M5, excluding the separate 1–2-week real-use validation window. This is a rough planning range and may change after detailed design or implementation evidence.

### Milestone execution record

For each milestone, track:

- Planned start / target window (flexible; no fixed daily schedule required).
- Actual start and completion dates.
- Estimated versus actual focused effort.
- Individual tasks and status: Not Started / In Progress / Blocked / Done.
- Owner: Ayush / ChatGPT (planning and review) / Antigravity (approved implementation execution).
- Dependencies and blockers.
- Relevant source-repository commits and test/manual-verification evidence.
- Acceptance decision by Ayush.

### Current Step 1 position and next action

- M1 — Foundation and Configuration: **accepted and closed** on 2026-12-27. Its approval is recorded in `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone1_FoundationAndConfiguration.md`.
- M2: **approved for implementation** by Ayush on 2026-12-27; implementation evidence is pending. M3–M5 remain proposed and are not authorized for implementation.
- Step 1 overall remains in progress.
- **Next action:** Start the approved M2 implementation through Antigravity using `03_IMPLEMENTATION/plans/Chat2_Node1_M2_ImplementationPlan_ModelClientGroq.md`; record implementation commits and test evidence. Ayush performs the real local Groq verification and final M2 acceptance. M3 remains unauthorized until separately approved.

### M2 detailed proposal — ModelClient and Groq integration

**Proposal status:** Finalized and approved for implementation by Ayush on 2026-12-27. Implementation evidence is pending.

**Selected sequencing decision:** Ayush selected Option A: use a temporary, stateless, local-only integration route or equivalent local test harness to verify the complete ModelClient → Groq adapter → Groq API path before PostgreSQL is introduced. This temporary path is not the final persistent chat API and must not be treated as production-ready. M3 will implement the durable chat lifecycle and align it with the approved persistence, idempotency, and recovery decisions.

#### Objective and boundary

Demonstrate that the existing FastAPI backend can accept one user message, build a minimal single-turn prompt, call the approved Groq model through a provider-independent interface, normalize the result, and return a safe response.

M2 is a stateless model-integration milestone. It does not persist messages or conversations. The final `POST /api/v1/chat` workflow must follow the approved persistence-first lifecycle and is therefore completed with the PostgreSQL work in M3, not by exposing the temporary M2 route as the final chat contract.

#### Included deliverables

1. Provider-independent `ModelClient` contract using application-owned request/response types; application services must not depend on Groq SDK-specific types.
2. One Groq adapter for the approved initial model `openai/gpt-oss-120b`. Keep provider-specific SDK calls, request mapping, response mapping, and provider error interpretation inside the adapter.
3. A small model/chat service that calls the interface and constructs a minimal single-turn prompt with clear system/user role separation. Centralize prompt construction; do not add conversation-history retrieval or automatic summarization in M2.
4. A temporary local-only FastAPI integration route or equivalent test harness. If implemented as a route, use an explicitly development-scoped path such as `/api/v1/dev/model-check`, disable it outside local development, and document that it is temporary. It must not be presented as the final `POST /api/v1/chat` API.
5. Backend configuration for API key, model ID, reasoning effort, output limit, and request timeout. Initial output-token limit remains 2048 unless the approved model configuration requires a documented adjustment.
6. Adapter-owned bounded retry behaviour with SDK automatic retries disabled.
7. Normalized success and failure handling, including empty and truncated/incomplete model output.
8. Automated tests with mocked provider responses and local manual verification using a real Groq request.

#### Approved reliability rules to implement

- At most two automatic retries after the initial attempt for eligible transient provider failures.
- Respect provider `Retry-After`; if the required wait exceeds 30 seconds, stop automatic retrying and return a clear failure.
- Do not automatically retry authentication failures or invalid requests.
- Handle timeouts explicitly; do not claim exactly-once provider execution where timeout ambiguity makes that impossible.
- Detect empty and truncated/incomplete output and do not silently report it as a complete answer.
- Keep provider SDK automatic retries disabled; the adapter owns retry policy.
- Exact retryable status/error mapping, backoff/jitter, timeout value, and normalized error codes must be specified in the M2 technical design before implementation. Do not invent these values during coding.

#### Configuration and security requirements

- Groq credentials remain backend-only and must never be exposed through frontend configuration, browser responses, logs, or committed files.
- Read configuration through the existing backend settings/environment pattern; validate required values at startup or before use with a safe diagnostic.
- Do not log API keys or full private prompts/responses.
- Preserve the already verified Groq Zero Data Retention settings; M2 does not change provider data-control settings.
- Keep the integration provider-independent so a future provider can implement the same contract, but do not add a second provider, model routing, or per-agent model selection.

#### Explicit exclusions

PostgreSQL, SQLAlchemy, Alembic, durable conversations/messages, final persistence-aware `POST /api/v1/chat`, idempotency storage, message retry endpoint, frontend chat UI, conversation history, cross-chat memory, embeddings, RAG, LangChain/LangGraph, agents, tools, streaming/WebSockets, authentication, multi-user support, deployment, and autonomous repository/terminal actions are outside M2.

#### Task breakdown and ownership

| Task | Work item | Owner | Completion evidence |
|---|---|---|---|
| M2-T1 | Inspect current backend structure and confirm configuration/testing conventions; record any required design adjustment before coding | ChatGPT plans; Ayush reviews | Reviewed task plan |
| M2-T2 | Define application-owned model request/response types and the provider-independent `ModelClient` contract | Antigravity executes after approval; ChatGPT reviews | Code review and unit tests |
| M2-T3 | Implement Groq adapter for the approved model and controlled configuration | Antigravity executes after approval | Mocked adapter tests; configuration tests |
| M2-T4 | Implement centralized minimal single-turn prompt construction and model service | Antigravity executes after approval | Service tests and prompt-boundary review |
| M2-T5 | Add the temporary local-only integration route or equivalent test harness, clearly separated from the final persistent chat API | Antigravity executes after approval | Local-only guard test and route/harness test |
| M2-T6 | Implement bounded retries, timeout/error normalization, and empty/truncated response handling | Antigravity executes after approval; ChatGPT reviews | Mocked failure/retry tests |
| M2-T7 | Run automated tests and one real local Groq request; inspect logs/configuration for secret exposure | Ayush verifies; ChatGPT reviews evidence | Test output, manual result, relevant commit SHA |

#### Acceptance criteria

| ID | Required result | Acceptance evidence |
|---|---|---|
| M2-AC1 | A provider-independent `ModelClient` exists with application-owned types | Code review confirms no Groq SDK types leak into service/API layers |
| M2-AC2 | The Groq adapter uses the approved `openai/gpt-oss-120b` model and configured reasoning/output settings | Adapter/configuration tests and inspected effective settings |
| M2-AC3 | A single user message can pass through service → interface → adapter → Groq and return a normalized answer | Successful local real-provider request through the temporary local-only route/harness |
| M2-AC4 | Temporary integration surface is clearly development-only and cannot be enabled in non-development environments | Automated guard test and configuration review |
| M2-AC5 | SDK automatic retries are disabled and adapter retry limit is at most two retries after the initial attempt | Mocked call-count tests |
| M2-AC6 | Eligible transient errors and rate limits follow approved retry/Retry-After rules; authentication and invalid-request errors are not retried | Mocked classification, wait-threshold, and call-count tests |
| M2-AC7 | Timeout, empty output, and truncated/incomplete output are handled explicitly | Mocked provider response tests |
| M2-AC8 | Client-facing errors are normalized and do not expose stack traces, credentials, or raw sensitive provider details | API/harness tests and response inspection |
| M2-AC9 | Existing `GET /api/v1/health` continues to work and existing M1 checks remain passing | Regression test/manual health check |
| M2-AC10 | No database, persistence, frontend chat UI, memory, RAG, agent, streaming, or deployment scope has been introduced | Scope/code review |
| M2-AC11 | Automated tests pass and Ayush completes a real local request and reviews the evidence | Test results, manual verification record, and source commit SHA |

#### Completion and approval gates

- All acceptance criteria must have recorded evidence; tests must not be marked passed without execution.
- Ayush performs the real local request and manual verification and makes the final M2 acceptance decision.
- M2 completion does not automatically authorize M3.
- Ayush's explicit M2 approval authorizes Antigravity to make source-code changes and install only dependencies necessary for the approved M2 scope. It does not authorize provider-setting changes, deployment, or work outside M2. M3 remains unauthorized.

## Planning and change-control notes

- The estimates above reflect Ayush's stated typical availability of 5–6 hours when available, while allowing for shorter or longer sessions. They are not a commitment to work every day.
- Do not assign artificial calendar due dates to future Steps 2–7. Refine their milestones and estimates as each step approaches and its requirements are understood.
- If a milestone estimate changes materially, record the reason and revised range here.
- Keep implementation evidence and formal approvals in their appropriate existing records; this roadmap is the execution overview, not a replacement for those records.
