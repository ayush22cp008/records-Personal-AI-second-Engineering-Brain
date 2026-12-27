# M3 Implementation Plan — PostgreSQL and Persistent Chat Backend

**Project:** Personal AI Engineering Brain  
**Prepared:** 27 December 2026  
**Chat / Node / Day:** Chat 2 / Node 1 / Day 1  
**Milestone:** Step 1, M3 — PostgreSQL and Persistent Chat Backend  
**Plan status:** DRAFT — for Ayush's review; implementation not authorized.  
**Acceptance authority:** 03_IMPLEMENTATION/plans/Chat2_Node1_M3_AcceptanceCriteria_PostgreSQLPersistentChat.md

## 1. Objective and authorization

Implement PostgreSQL-backed conversations and messages, persistence-first chat generation, and retry of failed message generation. Reuse the accepted M2 provider-independent ModelClient, ModelService, application-owned model types/errors, and Groq adapter.

This document is a plan only. It does not authorize source-code changes, dependency installation, local database setup, commits, pushes, merges, or deployment. Implementation starts only after Ayush explicitly approves this plan and M3 implementation.

M3 is a milestone within Step 1 — Personal Coding Partner. It does not waive Step 1's separately tracked daily-use and public README/demo completion gates.

## 2. Verified source baseline

The source repository main branch was inspected after M2 merge commit 16d537d48ff1f7b8b7c4e62734b120914874b994.

Relevant verified files:
- backend/app/main.py: FastAPI app factory, health endpoint, and M2 development-only router registered only when APP_ENV=development.
- backend/app/config.py: dataclass settings loaded from environment; Groq/model timeout/retry settings.
- backend/app/llm/client.py: synchronous provider-independent ModelClient.generate(ModelRequest) -> ModelResponse protocol.
- backend/app/llm/service.py: synchronous ModelService.generate_single_turn(user_message), centralized prompt builder and normalized ModelError.
- backend/app/llm/types.py: application-owned message roles, request/response/usage types and normalized error taxonomy.
- backend/app/llm/groq_adapter.py: Groq-specific adapter.
- backend/requirements.txt: FastAPI, Uvicorn, python-dotenv, Groq SDK, pytest and httpx; no SQLAlchemy, Alembic or PostgreSQL driver yet.

**Architecture implication:** start with synchronous SQLAlchemy sessions and synchronous FastAPI route handlers. Retain the existing synchronous ModelClient contract. Do not introduce async SQLAlchemy or convert the M2 model interface in M3 without new evidence and approval.

Before implementation, inspect the actual local working tree, branch and Python version. The remote snapshot is not proof that the local checkout is unchanged.

## 3. Architecture and module boundaries

Proposed layout, adapted to existing conventions after local inspection:

    backend/app/
      api/                 conversation_routes.py, chat_routes.py, dev_routes.py
      db/                  base.py, session.py
      models/              conversation.py, message.py
      repositories/        conversation_repository.py, message_repository.py
      services/            conversation_service.py, chat_service.py
      schemas/             conversation.py, message.py
      config.py
      llm/                 existing M2 modules remain

    backend/alembic/
      env.py
      versions/
    backend/alembic.ini

Responsibilities:
- API layer: HTTP validation, response serialization, status codes and dependency injection; no raw SQL or Groq SDK calls.
- Pydantic schemas: request/response contracts, separate from ORM models.
- ORM models: relational schema and database constraints.
- DB/session layer: engine, session factory and deterministic session lifecycle.
- Repositories: persistence queries and atomic state-claim operations.
- Services: transaction boundaries and orchestration between persistence and existing ModelService.
- Existing app.llm layer: remains provider-independent and receives only the current message string.

Use one SQLAlchemy Session per operation/request; never share a Session across concurrent requests. Do not hold a database transaction or row lock while waiting for Groq.

## 4. Technology and configuration

Proposed minimal additions:
- SQLAlchemy 2.x synchronous ORM.
- Alembic migrations.
- Psycopg 3 PostgreSQL driver, using a SQLAlchemy URL with postgresql+psycopg.
- PostgreSQL for local development and integration tests.

Choose compatible dependency versions after confirming the repository's Python runtime and existing dependency constraints. Do not add async drivers, a second ORM, Docker, or hosted database requirements without demonstrated need.

Configuration:
- Add backend-only DATABASE_URL (or equivalent structured settings if justified).
- Store actual credentials in ignored local backend/.env; .env.example contains placeholders only.
- Validate missing/invalid settings safely.
- Never log or return the connection URL, password, or credentials.
- Document local PostgreSQL setup, database creation, migration, run and test commands. Do not assume Docker is installed.

## 5. Proposed database schema

### 5.1 conversations

| Column | Type | Rule |
|---|---|---|
| id | UUID | Primary key |
| created_at | timezone-aware timestamp | Set on creation |
| updated_at | timezone-aware timestamp | Updated when a message is added or generation state/result changes |

No deletion or soft-delete field/API in M3. No title is required unless a concrete need is identified; do not add a model-generated title.

### 5.2 messages

| Column | Type | Rule |
|---|---|---|
| id | UUID | Primary key |
| conversation_id | UUID | Non-null FK to conversations.id; indexed |
| role | enum/string | user or assistant |
| content | text | Non-empty validated content |
| status | enum/string | User lifecycle: PENDING, PROCESSING, COMPLETED, FAILED; assistant rows are COMPLETED |
| in_reply_to_message_id | nullable UUID | Self-FK to the user message answered; unique for assistant response rows |
| generation_attempt_id | nullable UUID | Fencing token for active generation attempt |
| processing_started_at | nullable timezone-aware timestamp | Supports stale-attempt recovery |
| created_at | timezone-aware timestamp | Stable creation time |

Required database invariants:
- FK from messages to conversations.
- Self-FK for assistant response association.
- Unique partial index on in_reply_to_message_id for assistant rows, enforcing at most one persisted assistant response per user message.
- Check constraints for valid role/status/response-association combinations.
- Indexes for conversation_id + created_at + id and status/processing lookups.

Validate exact enum, check-constraint and partial-index DDL against the selected PostgreSQL version before coding.

### 5.3 Lifecycle

1. Insert user message as PENDING and commit before model generation.
2. Atomically claim it as PROCESSING, set a new generation_attempt_id and processing_started_at, then commit.
3. Call ModelService with the current message only and no open DB transaction.
4. On success, in one short transaction verify the attempt token, insert the assistant response and mark the user message COMPLETED.
5. On terminal failure, mark the user message FAILED only if the same attempt token still owns it.
6. Assistant rows are completed outputs. Update conversation.updated_at when messages are added or state/result changes.

## 6. API contract

Exact JSON schemas and error mapping are finalized during design confirmation before implementation. Proposed routes:

### 6.1 Create conversation
POST /api/v1/conversations
- Empty/minimal request body.
- 201 response with id, created_at and updated_at.
- No model call.

### 6.2 List conversations
GET /api/v1/conversations?limit=20&offset=0
- Paginated metadata only.
- Suggested fields: id, created_at, updated_at, message_count.
- Never include message text, latest-message preview, snippet or generated summary.
- Stable order: updated_at DESC, id DESC.
- Validate bounded limit and non-negative offset.

### 6.3 Retrieve conversation
GET /api/v1/conversations/{conversation_id}
- Returns metadata and persisted messages ordered by created_at ASC, id ASC.
- Message fields: id, role, content, status, timestamps and reply association where useful.
- This is history retrieval for the application/client only. Prior messages are not sent to the LLM in M3.
- Unknown ID returns normalized 404.

### 6.4 Send chat message
POST /api/v1/chat
- Request: conversation_id and one bounded, non-empty message.
- Conversation must already exist; creation is a separate endpoint.
- Persist user message first, claim it, then invoke ModelService.generate_single_turn(current_message).
- Success returns normalized user and assistant message records.
- If generation fails after the user row is committed, return a normalized error with the persisted user-message ID and FAILED status so it can be retried.
- Choose exact HTTP mapping for normalized ModelError categories during design confirmation. Preserve timeout, rate-limit, provider and invalid-request distinctions.
- Never expose stack traces, raw provider payloads, credentials or private diagnostics.

### 6.5 Retry
POST /api/v1/messages/{message_id}/retry
- Operates on the existing user message; never inserts another user message.
- FAILED is the ordinary retryable state.
- Atomically claim, then invoke ModelService with the stored current message only.
- Success inserts one assistant response and marks the original user message COMPLETED.
- COMPLETED messages cannot be regenerated.
- PROCESSING returns conflict/in-progress unless stale recovery is permitted.
- Missing IDs return 404; assistant IDs and invalid states return clear errors.

No deletion endpoint, authentication or multi-user ownership model in M3.

## 7. Transactions, retry and concurrency

### 7.1 Keep provider calls outside transactions

Use short DB transactions:
1. Insert user message as PENDING; commit.
2. Atomically claim PENDING/FAILED as PROCESSING with a fresh attempt UUID; commit.
3. Call ModelService/Groq without a DB transaction held.
4. Open a new transaction, verify status and attempt UUID, insert assistant row and mark user COMPLETED atomically; commit.
5. On failure, update to FAILED only if the same attempt UUID still owns the row.

This prevents long-held locks and preserves the user message if the provider fails.

### 7.2 Atomic claim

Use a PostgreSQL conditional update or equivalent transaction-safe operation:
- Initial send: PENDING → PROCESSING.
- Explicit retry: FAILED → PROCESSING.
- Stale recovery: expired PROCESSING → PROCESSING with a new attempt UUID.

Only the worker that successfully updates/returns the row owns that attempt. If no row is updated, another request owns it or its state is ineligible.

### 7.3 Stale PROCESSING recovery and fencing

A process can stop after persisting PROCESSING but before saving a result. Avoid permanently stuck messages:
- Record processing_started_at.
- Use a lease longer than the configured ModelClient maximum total duration plus a safety margin. M2 currently caps that duration at 120 seconds; initial lease proposal is 150 seconds, subject to confirmation.
- A retry request may reclaim expired PROCESSING using one atomic conditional update and a new generation_attempt_id.
- Completion/failure must verify the attempt UUID. An old worker whose attempt was replaced cannot persist its response or overwrite the newer state.
- The unique assistant-response constraint is the final persistence guard.
- This provides at-most-one persisted assistant response, not exactly-once Groq execution. A provider request may have executed even if its result was not saved.

Test lease expiry and fencing with a controllable clock. Any materially different recovery design must be reviewed with Ayush before changing scope.

### 7.4 Failure windows to test
- Failure before user-message commit: no accepted persisted message.
- Failure after commit but before provider call: message remains recoverable.
- Provider error: current attempt becomes FAILED.
- Provider succeeds but process stops before result commit: message remains PROCESSING until stale recovery; another provider call may occur.
- Concurrent retries: only one claim wins.
- Old attempt returns after lease takeover: fencing prevents stale persistence.
- Assistant insert or user status update fails: transaction rolls back both.
- Unique response constraint blocks duplicate persisted assistant output.

## 8. Implementation stages and gates

### M3-S0 — Local inspection and design confirmation
- Inspect local branch/status, Python version, dependency/test conventions, app factory, settings and environment loading.
- Confirm local PostgreSQL availability/version and local setup path; no hosted DB or Docker assumption.
- Confirm compatible SQLAlchemy/Alembic/Psycopg versions.
- Finalize exact schema/constraints, HTTP schemas, error mapping and lease behavior.
- Gate: no unresolved architectural conflict with accepted criteria.

### M3-S1 — Database foundation and migrations
- Add SQLAlchemy, Alembic and PostgreSQL driver.
- Add DATABASE_URL configuration, engine/session lifecycle, ORM base and models.
- Add initial Alembic migration and local instructions.
- Configure isolated PostgreSQL integration tests.
- Gate: fresh PostgreSQL DB migrates successfully; schema/constraints verified; no API/LLM behavior changed.

### M3-S2 — Conversation and message persistence
- Add repositories/services for create/list/get.
- Add conversation APIs.
- Enforce metadata-only listing and deterministic history order.
- Verify persistence after backend restart.
- Gate: PostgreSQL repository/API tests pass; no deletion route or preview fields.

### M3-S3 — Persistence-first chat
- Add POST /api/v1/chat.
- Persist user row before ModelService call.
- Implement atomic claim, attempt token, success transaction and terminal failure state.
- Pass only the current message to ModelService.
- Gate: success/failure lifecycle tests pass; preserve M2 model/provider boundary.

### M3-S4 — Retry and concurrency
- Add retry endpoint for existing user messages.
- Implement FAILED claim and stale PROCESSING reclaim with lease + fencing token.
- Enforce unique assistant response association.
- Test simultaneous retries, stale worker completion, failure windows and transaction rollback.
- Gate: PostgreSQL concurrency tests prove at most one persisted assistant response per user message.

### M3-S5 — Regression, security and manual verification
- Run all backend tests, including PostgreSQL integration suite.
- Run M1 health regression and all M2 model/config/retry/error tests.
- Review env examples, ignored secrets, logs, API errors, docs and migration instructions.
- Ayush manually verifies create/list/retrieve/send/failure/retry and persistence after backend restart using local PostgreSQL/Groq.
- Record exact commands/results, DB version, manual evidence, limitations and source commits if any.
- Gate: evidence mapped to M3-AC1..AC12; Ayush explicitly accepts M3.

## 9. Test strategy

Use unit tests for deterministic service/validation logic and real PostgreSQL integration tests for constraints, migrations, transactions, locks and concurrency. SQLite is not a substitute for PostgreSQL-specific acceptance evidence.

Required groups:
1. Configuration: missing/invalid DATABASE_URL, safe errors, local .env behavior.
2. Migrations: fresh database upgrade and current schema.
3. Conversation APIs: create, metadata-only list, pagination/order, retrieve, unknown IDs.
4. Message integrity: role/status constraints, FKs, unique response association, ordering.
5. Chat lifecycle: user row committed before fake ModelClient invocation; current message only; success, provider failure, timeout, empty/truncated output mapping; preserved user row.
6. Retry: same user-message ID, no duplicate user row, completed/non-user/missing/in-progress state handling.
7. Concurrency: simultaneous claims, unique response, stale fencing/recovery, transaction rollback.
8. Durability: restart API process and retrieve prior conversations/messages.
9. Regression: all existing M1/M2 tests, dev-route guard and health endpoint.

Inject a fake ModelClient/ModelService in automated tests; do not call Groq in automated tests. Ayush separately performs a manual local Groq verification with his own .env. Never request API keys in chat.

## 10. Operational and security requirements

- PostgreSQL is local-development infrastructure for this milestone; no deployment or hosted production DB.
- Never commit .env, DB credentials, Groq keys or private database dumps.
- .env.example contains placeholders only.
- Do not log full prompts, assistant outputs, API keys or DATABASE_URL.
- Bound request/message size and pagination.
- Use parameterized ORM/repository operations.
- Run migrations explicitly; do not auto-create/mutate schema at application startup.
- Keep M2 dev model-check route development-only. The new chat endpoint is the persistence-aware M3 contract.
- No frontend, auth, multi-user, memory/RAG, agents/tools, streaming, background worker, deployment or model routing.

## 11. Ownership and repository controls

- Antigravity: implementation executor only after explicit M3 approval; follow stages and gates.
- ChatGPT: design/code/test/evidence review and records maintenance; do not claim local commands were run unless actually executed.
- Ayush: final authority; approves plan and implementation, performs local PostgreSQL/Groq verification, separately authorizes commits/pushes/merges, and accepts M3.
- Work locally first. This plan grants no source push, PR merge or deployment authorization.
- Material changes to accepted criteria require Ayush's agreement.

## 12. Acceptance mapping

| Criterion | Plan coverage |
|---|---|
| M3-AC1 PostgreSQL configuration | Sections 4, 10 |
| M3-AC2 Architecture/separation | Sections 2–4 |
| M3-AC3 Alembic migrations | Sections 4, 8 S1, 9 |
| M3-AC4 Conversation persistence/APIs | Sections 5, 6, 8 S2 |
| M3-AC5 Message persistence/integrity | Sections 5, 7, 9 |
| M3-AC6 API contract | Section 6 |
| M3-AC7 Persistence-first lifecycle | Sections 5.3, 7.1, 8 S3 |
| M3-AC8 Retry | Sections 6.5, 7, 8 S4 |
| M3-AC9 Concurrency protection | Section 7, 8 S4 |
| M3-AC10 Errors/privacy/regression | Sections 6, 10 |
| M3-AC11 Verification | Sections 8 S5, 9 |
| M3-AC12 Scope discipline | Sections 1, 10, 11 |

## 13. Open review points before implementation approval

These are plan details, not changes to finalized scope:
1. Confirm local PostgreSQL installation/version and exact setup commands.
2. Confirm dependency versions against actual Python runtime.
3. Confirm final response schemas and HTTP status mapping for ModelError categories.
4. Confirm initial 150-second processing lease (or a better evidence-based value) against the maximum ModelClient duration.
5. Confirm exact partial unique index/check-constraint DDL for chosen PostgreSQL version.
6. Confirm pagination limits and whether message_count belongs in the list response.

The user's settled decisions remain fixed: no deletion, metadata-only listing, current-message-only LLM context. Any proposed change requires explicit agreement.

## 14. Implementation authorization

**NOT AUTHORIZED.** This plan is ready for Ayush's technical review. Implementation may begin only after Ayush explicitly approves this plan and M3 implementation.

Until then: do not modify source code, install dependencies, create database schema, commit/push source changes, merge, or deploy.
