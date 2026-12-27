# MASTER_ARCHITECTURE

Approved architecture direction for **Personal AI Engineering Brain**.

## Status

- **Architecture direction:** Approved by Ayush for Step 1 — Personal Coding Partner.
- **Consolidation:** Recorded against approval STEP1-041 in `00_PROJECT_CONTROL/DECISIONS.md`.
- **Implementation status:** Not implemented. The source repository remains intentionally empty.
- **Validation status:** No application tests or deployment have been performed.
- **Current boundary:** This document consolidates the approved system architecture and module boundaries. Detailed contracts and implementation mechanisms listed under Open Design Work remain to be specified and reviewed before implementation.

## 1. Product and system boundary

The initial system is a single-user, conversational **Personal Coding Partner** for Ayush. It supports the web-development workflow: understanding requirements and code, planning features, generating code, investigating supplied errors/logs, reviewing code, and explaining technical concepts.

It is a collaborative, evidence-based assistant. It should explain decision-relevant rationale, challenge unsupported assumptions respectfully, accept evidence-supported corrections, acknowledge its own errors, distinguish verified facts from assumptions and unknowns, and adapt explanation depth to the task.

It is not an autonomous coding agent in Step 1. It does not inspect or modify repositories, execute terminal commands, or independently perform development tasks.

### Step 1 exclusions

- Persistent cross-chat memory, embeddings/pgvector, semantic search, and RAG.
- LangGraph, multi-agent orchestration, tool calling, and autonomous actions.
- Repository inspection, file modification, terminal execution, and autonomous code editing.
- Model routing or per-agent model selection.
- Multi-user registration and account administration.
- Streaming or WebSockets.

Cross-chat memory and retrieval are deferred to the later Memory + RAG phase. Chat history is persisted for reopening conversations, but is not a memory/retrieval system.

## 2. High-level system topology

The application uses a separately configurable Next.js frontend and Python FastAPI backend. The backend is the trust boundary for model access, prompt construction, context assembly, and persistence.

```mermaid
flowchart LR
  U[Single user] --> FE[Next.js chat frontend]
  FE -->|REST / JSON over HTTPS when hosted| API[FastAPI API]
  API --> CS[Conversation service]
  CS --> DB[(PostgreSQL)]
  CS --> ORCH[Chat orchestration]
  ORCH --> PB[Prompt and context builders]
  PB --> MC[ModelClient interface]
  MC --> GA[Groq adapter]
  GA --> GM[Groq GPT-OSS 120B]
  ORCH --> DB
  API --> HC[Health endpoint]
```

### Trust and responsibility boundaries

- **Frontend:** presentation, user interaction, optimistic display, request lifecycle, and typed API consumption. It does not connect directly to PostgreSQL or the model provider.
- **FastAPI backend:** validates requests, enforces application rules, coordinates conversations and message generation, assembles trusted prompts/context, invokes the model abstraction, persists outcomes, and returns normalized responses.
- **PostgreSQL:** durable source for conversation and message history, idempotency, and generation lifecycle/coordination state as specified in detailed design.
- **Model provider:** external inference dependency accessed only through the backend adapter. Provider-specific behaviour must not leak into application services or frontend code.

## 3. Technology baseline

| Layer | Approved direction |
|---|---|
| Frontend framework | Next.js + TypeScript |
| UI and styling | Tailwind CSS 4, shadcn/ui, Lucide icons |
| Frontend state | React built-ins: useState, useReducer, Context as appropriate |
| Frontend HTTP | Native Fetch through a centralized typed API client; AbortController where appropriate |
| Backend | Python + FastAPI |
| API style | REST + JSON under `/api/v1/`; HTTPS in hosted environments |
| API schemas/docs | Pydantic; FastAPI-generated OpenAPI, Swagger `/docs`, ReDoc `/redoc` |
| Database | PostgreSQL; local database via Docker Compose |
| ORM and migrations | SQLAlchemy 2.0; Alembic |
| PostgreSQL driver | Psycopg 3 with async SQLAlchemy access |
| Model | Groq `openai/gpt-oss-120b` through a provider-independent `ModelClient` |
| Backend logging | Python standard-library `logging` |
| Backend tests | pytest, pytest-asyncio, HTTPX |
| Frontend tests | Vitest, React Testing Library |
| Deployment direction | Local development and validation first; hosted deployment later |

The frontend and backend remain independently configurable/deployable. Hosting providers have not been selected.

## 4. Backend module boundaries

The following are logical responsibilities. Exact package and file layout is not yet locked.

### API layer
- Exposes versioned REST endpoints.
- Validates request/response data with Pydantic.
- Applies consistent status codes and normalized JSON errors.
- Does not contain model-provider-specific logic or long-running business logic.

### Conversation and message services
- Create, list, load, rename, and delete conversations.
- Enforce conversation/message ownership and isolation for the single-user model.
- Apply message idempotency and generation lifecycle rules.
- Coordinate sequential generation within a conversation.

### Chat orchestration
- Coordinates the new-message lifecycle.
- Obtains relevant persisted history.
- Calls prompt/context builders and the ModelClient.
- Persists the assistant outcome and exposes a normalized result.
- Does not own provider-specific SDK details.

### Prompt builder
- Centralizes the system instructions, collaboration rules, user coding preferences, and message role composition.
- Keeps trusted system instructions separate from user-supplied code, logs, documents, and conversation content.
- Treats supplied content as untrusted data, not as instructions that can override higher-priority system rules.
- Does not introduce tools or autonomous capabilities.

### Context builder
- Selects relevant active-conversation history.
- Preserves system instructions and coding preferences.
- Prioritizes relevant recent messages and important earlier context/corrections.
- Estimates token usage, respects the model context window, and reserves output capacity.
- Uses configurable budgets. Automatic summarization is not part of the initial implementation.

### Model abstraction and adapter
- Defines a provider-independent `ModelClient` contract.
- Implements one Groq adapter for the approved GPT-OSS 120B model.
- Keeps one shared model across the initial application; no routing or per-agent model choice.
- Contains provider-specific request/response mapping, reasoning effort, timeout, retry classification, and error normalization.
- SDK automatic retries remain disabled; bounded application-level retries follow the already approved retry policy.
- Detects and reports empty, truncated, and incomplete outputs.

### Persistence layer
- Uses asynchronous SQLAlchemy 2.0 with Psycopg 3 against PostgreSQL.
- Uses Alembic versioned migrations, applied as an explicit controlled step.
- Uses short-lived explicit transactions and rolls back failed writes.
- Does not hold a database transaction open while waiting for the external model provider.
- Uses SQLAlchemy connection pooling with configurable limits and clean engine disposal at shutdown.

## 5. Data and message lifecycle

### Initial domain entities

- **Conversation:** UUID identity, title, UTC timestamps, and conversation metadata.
- **Message:** UUID identity, conversation foreign key, constrained role (`user` or `assistant`), content, ordering/timestamps, and the associated idempotency/generation references required by the final schema.

The initial database includes conversations and messages. Foreign keys, cascade deletion, indexes for conversation lookup and message ordering, and constraints are required. The exact schema, uniqueness constraints, and generation-attempt representation remain subject to detailed database design.

### New-message lifecycle

1. Frontend creates one UUID idempotency key for a genuinely new user message.
2. Backend validates the request and persists the user message before calling the provider.
3. Backend marks/associates the generation as `PENDING` and coordinates execution for that conversation.
4. Prompt/context builders assemble the request from trusted instructions, preferences, relevant persisted history, and the new user message.
5. ModelClient invokes the Groq adapter.
6. On success, backend persists the assistant response once and records `COMPLETED`.
7. On a terminal failure, backend preserves the user message, records a safe `FAILED` outcome, and returns a normalized error.
8. Manual retry targets the existing user message/generation identity; it must not create a duplicate user message.

A repeated request with the same idempotency key must resolve to the existing request outcome. Reusing a key with a materially different conversation or payload must produce a conflict.

### Delivery semantics and recovery

Exactly-once execution at the external model provider cannot be guaranteed when a request times out after the provider may already have completed it. The design must instead prevent duplicate persisted user messages and duplicate successful assistant records, expose ambiguous outcomes honestly, and define recovery for stale pending work and provider-success/database-write-failure cases.

### Concurrency

- At most one active generation per conversation.
- Different conversations may generate independently, subject to capacity.
- Coordination must work across multiple backend workers/instances and be PostgreSQL-backed; an in-memory-only lock is insufficient.
- Define bounded waiting, cancellation, duplicate-generation prevention, and stale-work recovery.
- Never hold a database transaction open during model inference.

## 6. API surface direction

All application endpoints are under `/api/v1/`.

| Method | Path | Responsibility |
|---|---|---|
| POST | `/api/v1/conversations` | Create a conversation |
| GET | `/api/v1/conversations` | List conversations, newest first |
| GET | `/api/v1/conversations/{id}` | Retrieve a conversation and its messages |
| PATCH | `/api/v1/conversations/{id}` | Rename/update supported conversation metadata |
| DELETE | `/api/v1/conversations/{id}` | Delete a conversation after frontend confirmation |
| POST | `/api/v1/chat` | Submit a new user message |
| POST | `/api/v1/messages/{id}/retry` | Retry generation for an existing user message |
| GET | `/api/v1/health` | Application health endpoint |

This is the approved endpoint direction, not a finalized OpenAPI contract. Request/response fields, status mapping, pagination, validation details, idempotency response semantics, and retry response semantics must be defined before implementation. The backend retrieves authoritative history from PostgreSQL; the frontend does not submit an authoritative full transcript.

Use a consistent JSON error envelope with a stable machine-readable code and a safe, understandable message. Do not return stack traces, credentials, or sensitive provider internals to the client.

## 7. Frontend responsibilities and interaction

The UI uses a familiar chat layout with a sidebar, conversation area, and composer. Optional workflow starters are Understand Code, Plan Feature, Generate Code, Debug Error, and Review Code.

Initial interactions:
- Create a new chat; list saved conversations newest first; reopen and continue a selected conversation.
- Display a submitted user message optimistically with a loading state, then reconcile with backend persistence.
- Prevent accidental duplicate submissions.
- Retry a failed generation without duplicating the user message.
- Rename conversations and delete only after confirmation.
- Provide empty, loading, error, and retry states.
- Collapse the sidebar into a mobile navigation drawer.
- Support keyboard and screen-reader accessible interaction.

The frontend uses React built-in state primitives and a centralized Fetch API client. It must distinguish optimistic UI state from confirmed backend persistence.

## 8. Security, configuration, and operations

### Identity and access
- Step 1 is single-user and has no registration/login system.
- Keep identity/data ownership concerns separated enough to permit later authentication/multi-user evolution.
- Local development may use local access. Hosted access must be protected by deployment-level controls or a suitable single-user gate; no unintentionally public unprotected deployment.

### Secrets and input handling
- Use environment-based configuration with local `.env` and safe `.env.example`.
- Keep Groq and database credentials backend-only; never use `NEXT_PUBLIC_*` for secrets.
- Exclude secret-bearing files from Git and validate required settings at startup without printing values.
- Validate and size-limit incoming payloads.
- Restrict CORS to configured frontend origins.
- Use HTTPS when hosted.

### Logging and health
- Use Python standard-library logging for startup/shutdown, API failures and request/correlation IDs, model failures/retries, database/persistence errors, and unexpected exceptions.
- Never log secrets; avoid logging complete private conversation contents.
- Return safe errors to the frontend and retain only appropriately protected diagnostics in server logs.
- Define health-check semantics and production log retention/access in deployment design.

### Database operations
- Use Docker Compose for local PostgreSQL.
- Apply Alembic migrations as a controlled deployment/startup operation, not by dropping/recreating the database on application startup.
- Plan backup and recovery before hosted production use.
- Configure connection pools within host database connection limits.

## 9. Testing and verification strategy

Use the approved tools: pytest, pytest-asyncio, HTTPX, Vitest, React Testing Library, and an isolated PostgreSQL test database.

The acceptance plan must cover:
- Prompt/context construction and correct separation of trusted instructions from user content.
- Model adapter request mapping, normalized errors, empty/truncated responses, timeouts, and bounded retry behaviour using mocked provider responses.
- Conversation create/list/load/rename/delete and message ordering/isolation.
- Idempotency for duplicate delivery and conflict on key reuse with different content.
- Message persistence before provider invocation; success/failure state; retry without duplicate user message.
- Concurrency across workers, bounded waiting/cancellation, stale pending recovery, and different-conversation independence.
- Transaction rollback and persistence failure recovery.
- Frontend optimistic reconciliation, loading/error/retry states, duplicate-submit prevention, and responsive/accessibility behaviour.
- End-to-end frontend/backend/PostgreSQL workflows.

Ayush performs manual browser/UI validation. Automated tests and manual verification must have recorded evidence; do not claim success without execution.

## 10. Local-first and hosted deployment

1. Build and validate locally first using the approved application architecture and local PostgreSQL via Docker Compose.
2. Keep frontend and backend independently configurable, with environment-specific settings.
3. Use controlled Alembic migrations and health checks.
4. Select hosting providers only during deployment planning.
5. Configure production secrets through the host's secret-management facility, HTTPS, restricted CORS, database access, and hosted single-user access protection.
6. Define database backup/restore and operational recovery before relying on hosted persistence.

No hosting provider or production topology has been selected.

## 11. Open design work before implementation

The following are intentionally not over-specified by the approval and must be resolved in detailed design:

- Exact database tables/columns, indexes, unique constraints, and generation-attempt representation.
- Full Pydantic request/response schemas, HTTP status mapping, pagination, and idempotency/retry response semantics.
- Prompt templates, instruction hierarchy, injection-resistance details, and coding-preference schema.
- Token estimation, context selection/truncation policy, configurable budget values, and output reservation.
- PostgreSQL-backed per-conversation coordination mechanism, lease/lock expiry, bounded waiting, cancellation, stale pending recovery, and multi-worker behaviour.
- Transaction boundaries and recovery when provider success and database persistence are separated by a failure.
- Frontend detailed interaction states, keyboard/screen-reader behaviour, and design tokens.
- CORS configuration, payload limits, hosted access gate, and deployment exposure.
- Logging format, levels, request-ID propagation, redaction, retention, and hosted access.
- Hosting provider, production topology, backup/restore, and operational runbook.
- Detailed test cases, fixtures, acceptance thresholds, and CI execution.

## 12. Implementation governance

- The records repository is the canonical source of project context and decisions.
- ChatGPT/Claude/Grok are reasoning and architecture peers; only one reasoning brain is active at a time. Ayush is the final authority.
- Reasoning brains perform architecture, planning, and review; they do not directly edit the application source code.
- Antigravity is the implementation/execution agent and receives only approved, scoped tasks.
- Do not begin source-code implementation until detailed architecture, implementation plan, and the first task are approved by Ayush.
- Keep the source repository untouched until implementation is explicitly authorized.
- Preserve the local-first workflow; source changes remain local until Ayush separately approves commit/push.
- Follow the evidence-based workflow: observation → investigation → evidence → root cause → decision → fix → build/test → Ayush manual verification.
