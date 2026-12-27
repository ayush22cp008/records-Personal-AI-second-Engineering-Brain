# M3 Implementation Plan — PostgreSQL and Persistent Chat Backend

**Project:** Personal AI Engineering Brain  
**Prepared:** 27 December 2026  
**Chat / Node / Day:** Chat 2 / Node 1 / Day 1  
**Milestone:** Step 1, M3 — PostgreSQL and Persistent Chat Backend  
**Plan status:** APPROVED FOR IMPLEMENTATION by Ayush on 27 December 2026; M3-S1 local environment setup and SQLAlchemy connection verification completed on 28 December 2026. Database foundation implementation remains in progress.  
**Acceptance authority:** 03_IMPLEMENTATION/plans/Chat2_Node1_M3_AcceptanceCriteria_PostgreSQLPersistentChat.md

## 1. Objective and authorization

Implement PostgreSQL-backed conversations and messages, persistence-first chat generation, and retry of failed message generation. Reuse the accepted M2 provider-independent ModelClient, ModelService, application-owned model types/errors, and Groq adapter.

This plan was explicitly approved by Ayush on 27 December 2026; the formal approval is recorded at `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone3_PostgreSQLPersistentChat.md`. It authorizes implementation within the defined M3 scope. Local M3-S1 environment setup and SQLAlchemy connectivity were verified on 28 December 2026. It does not authorize source-code commits/pushes, PR merge, or deployment; those remain separately gated by explicit approval.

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
- Add optional backend-only DATABASE_URL. Absence of DATABASE_URL must not prevent application startup or the existing health endpoint from working.
- Create the SQLAlchemy engine/session factory lazily; do not establish a database connection during application import or health checks.
- Store actual credentials in ignored local backend/.env; .env.example contains placeholders only.
- Database-backed endpoints fail safely with HTTP 503 when the database is not configured or unavailable.
- Set SQLAlchemy engine hide_parameters=True.
- A central SQLAlchemyError handler logs only exception class and SQLSTATE where available; never log str(exception), bound parameters, failing-row data, or a traceback that may contain private message content or credentials.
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

1. Validate incoming text before persistence: trim leading/trailing whitespace; reject if empty after trimming; reject more than 4,000 characters. Persist the normalized trimmed text.
2. Insert user message as PENDING and commit before model generation.
3. Atomically claim it as PROCESSING, set a new generation_attempt_id and processing_started_at, then commit.
4. Call ModelService with the current message only and no open DB transaction.
5. On success, atomically transition the row to COMPLETED only if status is PROCESSING and generation_attempt_id matches the worker token; only if that conditional update returns the row, insert the assistant response in the same transaction.
6. On terminal failure, mark the user message FAILED only if the same attempt token still owns it.
7. Assistant rows are completed outputs. Update conversation.updated_at when messages are added or state/result changes.

A PENDING row is eligible for user-triggered recovery only after it is at least 30 seconds old. This recovers a process crash or claim/database failure between the PENDING commit and PROCESSING claim without allowing immediate duplicate submissions to race the initial request.

## 6. API contract

All JSON bodies use Pydantic request/response schemas. UUIDs are serialized as strings and timestamps as ISO-8601 UTC values. Error responses use one stable envelope:

```json
{
  "error_code": "MESSAGE_STATE_CONFLICT",
  "message": "This message cannot be retried in its current state.",
  "retryable": false,
  "message_id": "uuid-or-null",
  "status": "COMPLETED"
}
```

For errors unrelated to a persisted message, message_id and status are null. Never include raw provider payloads, SQL details, credentials, stack traces, or exception strings.

### 6.1 Create conversation
POST /api/v1/conversations
- Request: empty JSON object `{}`.
- 201 response: `{"id":"uuid","created_at":"ISO-8601","updated_at":"ISO-8601"}`.
- No model call.

### 6.2 List conversations
GET /api/v1/conversations?limit=20&offset=0
- Query: limit integer 1–100, default 20; offset integer >= 0, default 0.
- 200 response: `{"items":[{"id":"uuid","created_at":"ISO-8601","updated_at":"ISO-8601","message_count":0}],"limit":20,"offset":0}`.
- message_count is included as metadata; no message content, preview, snippet or generated summary.
- Stable order: updated_at DESC, id DESC.

### 6.3 Retrieve conversation
GET /api/v1/conversations/{conversation_id}
- 200 response: `{"id":"uuid","created_at":"ISO-8601","updated_at":"ISO-8601","messages":[{"id":"uuid","role":"user","content":"...","status":"COMPLETED","created_at":"ISO-8601","in_reply_to_message_id":null}]}`.
- Messages ordered by created_at ASC, id ASC. User messages expose PENDING/PROCESSING/COMPLETED/FAILED; assistant messages expose COMPLETED.
- This is history retrieval for the application/client only. Prior messages are not sent to the LLM in M3.
- Unknown ID returns 404 with the standard error envelope and error_code CONVERSATION_NOT_FOUND.

### 6.4 Send chat message
POST /api/v1/chat
- Request: `{"conversation_id":"uuid","message":"text"}`.
- message must be a string, trimmed before persistence, non-empty after trimming, and at most 4,000 characters after trimming. Invalid input returns 422 before any message row is inserted.
- Conversation must already exist; creation is a separate endpoint. Unknown conversation returns 404 before inserting a message.
- Persist user message first, claim it, then invoke ModelService.generate_single_turn(current_message).
- 200 success response: `{"user_message":{"id":"uuid","role":"user","content":"...","status":"COMPLETED","created_at":"ISO-8601"},"assistant_message":{"id":"uuid","role":"assistant","content":"...","status":"COMPLETED","created_at":"ISO-8601","in_reply_to_message_id":"user-message-uuid"}}`.
- If generation fails after the user row is committed, return the mapped HTTP status and standard error envelope with the persisted user-message ID and current status FAILED. retryable reflects whether the normalized model error is eligible for a user retry.
- ModelError mapping: RATE_LIMITED → 429; TIMEOUT → 504; TRANSIENT_FAILURE → 503; CONFIGURATION_ERROR → 500; other provider/model failures → 502. Do not pass through a provider's raw HTTP status (for example, provider 401 is not application authentication failure).
- Validation → 422; not found → 404; state conflict → 409; database unavailable → 503.
- Never expose stack traces, raw provider payloads, credentials or private diagnostics.

### 6.5 Retry and recovery
POST /api/v1/messages/{message_id}/retry
- Operates on the existing user message; never inserts another user message.
- FAILED is immediately eligible for retry.
- PENDING is eligible only when created_at is at least 30 seconds old; the atomic claim changes it to PROCESSING and assigns a fresh attempt UUID.
- PROCESSING is eligible only when its 150-second lease has expired; reclaim it atomically with a new attempt UUID.
- A PENDING message younger than 30 seconds, active PROCESSING message, COMPLETED message, assistant message, or otherwise invalid state returns 409 with a stable error code and current status.
- Missing message ID returns 404.
- On success, return the same success response structure as POST /api/v1/chat. On generation failure, return the same normalized error envelope including the existing message ID.
- Retry/recovery invokes ModelService with the stored current message only.

No deletion endpoint, authentication or multi-user ownership model in M3.

## 7. Transactions, retry and concurrency

### 7.1 Keep provider calls outside transactions

Use short DB transactions:
1. Insert user message as PENDING; commit.
2. Atomically claim eligible PENDING/FAILED messages as PROCESSING with a fresh attempt UUID; commit.
3. Call ModelService/Groq without a DB transaction held.
4. On success, begin a short transaction and first execute a conditional update equivalent to:

```sql
UPDATE messages
SET status = 'COMPLETED'
WHERE id = :message_id
  AND role = 'user'
  AND status = 'PROCESSING'
  AND generation_attempt_id = :attempt_id
RETURNING id;
```

If and only if this returns the row, insert the assistant response in the same transaction and commit. If no row is returned, the worker has lost ownership; it must not insert an assistant response.
5. On failure, update to FAILED only if the same attempt UUID still owns the PROCESSING row.

The conditional completion update is the fencing point. It prevents a stale worker from persisting after a newer attempt has reclaimed the lease. The assistant insert and COMPLETED transition are atomic in one transaction; a failure inserting the assistant row rolls the status transition back.

### 7.2 Atomic claim

Use a PostgreSQL conditional UPDATE ... RETURNING or equivalent transaction-safe operation:
- Initial send: PENDING → PROCESSING.
- Explicit retry: FAILED → PROCESSING.
- Stale-PENDING recovery: PENDING older than 30 seconds → PROCESSING.
- Stale PROCESSING recovery: PROCESSING with processing_started_at older than the 150-second lease → PROCESSING with a new attempt UUID.

A claim must test the eligibility predicate in the UPDATE itself and return the claimed row. Only the request that successfully updates/returns the row owns that attempt. If no row is updated, another request owns it or its state is ineligible.

### 7.3 Lease, fencing and completion ownership

- PROCESSING lease: 150 seconds, based on M2's 120-second maximum total model duration plus a 30-second safety margin.
- PENDING recovery threshold: 30 seconds from created_at. It is intentionally shorter than the model lease because no provider request should have started before the first claim.
- A retry request may reclaim expired PROCESSING or stale PENDING using one atomic conditional update and a new generation_attempt_id.
- Every completion and failure update is conditional on both PROCESSING status and the matching attempt UUID.
- Completion must perform the conditional status update first; only a returned row authorizes assistant insertion in the same transaction.
- A worker whose token was replaced cannot persist its response or overwrite the newer state.
- The unique partial assistant-response constraint remains the final duplicate-persistence guard.
- This provides at-most-one persisted assistant response, not exactly-once Groq execution. A provider request may have executed even if its result was not saved.

### 7.4 Failure windows to test
- Failure before user-message commit: no accepted persisted message.
- Failure after PENDING commit but before initial claim: row remains recoverable; retry after 30 seconds atomically claims the same row.
- Claim database call fails: PENDING row remains recoverable through the same thresholded path.
- Provider error: current attempt becomes FAILED.
- Provider succeeds but process stops before result commit: message remains PROCESSING until 150-second stale recovery; another provider call may occur.
- Concurrent retries/recovery: only one claim wins.
- Old attempt returns after lease takeover: conditional completion update returns no row, so stale response is not inserted.
- Assistant insert or user status update fails: transaction rolls back both.
- Unique response constraint blocks duplicate persisted assistant output.

No in-process background worker or automatic retry loop is added; recovery is user-triggered through the retry endpoint.

## 8. Implementation stages and gates

### M3-S0 — Local inspection and design confirmation
- Inspect local branch/status, Python version, dependency/test conventions, app factory, settings and environment loading.
- Confirm local PostgreSQL availability/version and local setup path; no hosted DB or Docker assumption.
- Select dependency versions compatible with the verified local Python runtime and existing dependency constraints.
- Validate the finalized schema/constraint DDL against the installed PostgreSQL version.
- API schemas, validation, error mapping, 30-second PENDING threshold, 150-second PROCESSING lease, pagination bounds, and message_count decision are fixed in this plan.
- Gate: local environment compatibility is verified; no unresolved architectural conflict with accepted criteria.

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

### M3-S4 — Retry, recovery and concurrency
- Add retry endpoint for existing user messages.
- Implement FAILED claim, stale-PENDING recovery after 30 seconds, and stale PROCESSING reclaim after the 150-second lease.
- Enforce unique assistant response association and conditional completion fencing.
- Test simultaneous retries/recovery, stale worker completion, PENDING commit-before-claim failure windows and transaction rollback.
- Gate: PostgreSQL concurrency tests prove stale workers cannot persist and at most one assistant response is persisted per user message.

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
1. Configuration: absent/invalid DATABASE_URL, lazy engine/connection behavior, safe 503 responses, hide_parameters=True, safe SQLAlchemy error logging, and local .env behavior.
2. Migrations: fresh database upgrade and current schema.
3. Conversation APIs: create, metadata-only list, pagination/order, retrieve, unknown IDs.
4. Message integrity: role/status constraints, FKs, unique response association, ordering.
5. Chat lifecycle: user row committed before fake ModelClient invocation; current message only; success, provider failure, timeout, empty/truncated output mapping; preserved user row.
6. Retry/recovery: same user-message ID, no duplicate user row, FAILED retry, stale-PENDING recovery after 30 seconds, active-PENDING rejection, completed/non-user/missing/in-progress state handling.
7. Concurrency: simultaneous claims, unique response, conditional completion fencing against stale workers, stale PROCESSING recovery, and transaction rollback.
8. Durability: restart API process and retrieve prior conversations/messages.
9. Regression: all existing M1/M2 tests, dev-route guard and health endpoint.

Inject a fake ModelClient/ModelService in automated tests; do not call Groq in automated tests. Ayush separately performs a manual local Groq verification with his own .env. Never request API keys in chat.

## 10. Operational and security requirements

- PostgreSQL is local-development infrastructure for this milestone; no deployment or hosted production DB.
- Never commit .env, DB credentials, Groq keys or private database dumps.
- .env.example contains placeholders only.
- Do not log full prompts, assistant outputs, API keys or DATABASE_URL.
- Set SQLAlchemy engine hide_parameters=True. Centralize SQLAlchemyError handling; log only exception class and SQLSTATE where available. Do not log exception strings, bound parameters, failing rows or tracebacks.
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
| M3-AC8 Retry and recovery | Sections 5.3, 6.5, 7, 8 S4, 9 |
| M3-AC9 Concurrency protection | Section 7, 8 S4 |
| M3-AC10 Errors/privacy/regression | Sections 6, 10 |
| M3-AC11 Verification | Sections 8 S5, 9 |
| M3-AC12 Scope discipline | Sections 1, 10, 11 |

## 13. M3-S0 environment gate evidence and remaining S1 work

The local environment checks were completed by Ayush on 28 December 2026 and are documented in `03_IMPLEMENTATION/implementation_reports/Chat2_Node1_M3S1_EnvironmentSetupAndConnectionVerification.md`:

1. PostgreSQL 19.0 is selected at `localhost:5433`; database `personal_ai_brain` and role `personal_ai_app` were verified through `psql`.
2. The project virtual environment is `backend/.venv` (Python 3.11.7); SQLAlchemy 2.0.59, Alembic 1.20.1 and Psycopg 3.3.11 are installed and version-verified. `pip check` passed.
3. SQLAlchemy successfully connected through the corrected local `backend/.env` `DATABASE_URL`. The password is percent-encoded; never expose the URL or secret.

M3-S1 implementation must still create the application database configuration, lazy engine/session lifecycle, ORM base/models, Alembic configuration and initial migration; run a fresh migration against the selected PostgreSQL version; and establish isolated PostgreSQL integration-test configuration. Do not claim the schema or tables exist before the migration has actually run and been verified.

Design decisions now fixed in this plan:
- Request/response/error schemas and HTTP mapping: Section 6.
- PENDING recovery threshold: 30 seconds.
- PROCESSING lease: 150 seconds (M2 max total duration 120 seconds + 30-second margin).
- Atomic claim and completion fencing: Section 7.
- PostgreSQL partial unique index and check constraints: Section 5.2; exact DDL validation is a local compatibility check.
- Pagination: limit 1–100, default 20; offset >= 0; metadata includes message_count.
- DATABASE_URL optional at startup, lazy DB connections, SQLAlchemy parameter hiding, safe centralized DB error handling: Sections 4 and 10.

The settled user decisions remain fixed: no deletion, metadata-only listing, current-message-only LLM context. Any proposed change to those decisions requires explicit agreement.

## 14. Implementation authorization

**NOT AUTHORIZED.** This revised plan incorporates the approved stale-PENDING recovery scope and the four Claude review corrections. It is ready for Ayush's technical review. Implementation may begin only after Ayush explicitly approves this revised plan and M3 implementation.

Until then: do not modify source code, install dependencies, create database schema, commit/push source changes, merge, or deploy.


## 15. Status correction and stage closure — 28 December 2026

This dated status addendum supersedes the earlier Section 13 and Section 14 statements that S1 work was pending and implementation was not authorized. Those statements are historical snapshots from the plan's drafting/review stage.

- M3 implementation was formally approved by Ayush on 2026-12-27; see the approved M3 authorization record.
- M3-S0 environment and dependency checks were completed.
- M3-S1 database foundation and initial migration were implemented and verified on 2026-12-28. Verification used the isolated PostgreSQL 19 database `personal_ai_brain_test` on `localhost:5433`, owned by `personal_ai_app`. Alembic `0001_initial` ran successfully; expected tables, columns, constraints, and indexes were inspected.
- Full backend suite: 54 passed / 1 warning; dedicated S1 tests: 6 passed / 1 warning; health without DATABASE_URL: HTTP 200; `git diff --check`: clean.
- Ayush explicitly accepted M3-S1 on 2026-12-28. Formal record: `06_APPROVALS/approved/Chat2_Node1_Acceptance_Step1_Milestone3S1_DatabaseFoundationAndInitialMigration.md`.
- Main development DB `personal_ai_brain` remains unmigrated and untouched by the test migration. Only `personal_ai_brain_test` has the S1 schema.
- **Current stage:** M3-S1 ACCEPTED / CLOSED. M3-S2 is next and has not started/completed. M3 overall remains in progress.
- Chat 2 closed on 2026-12-28 / Project Day 3. Next session is Chat 3 / Node 1 / Day 4 on 2026-12-29. Project days are calendar-date based: 26 Dec Day 1, 27 Dec Day 2, 28 Dec Day 3, 29 Dec Day 4.
- Existing source commit/push, merge, and deployment approval boundaries remain unchanged.
