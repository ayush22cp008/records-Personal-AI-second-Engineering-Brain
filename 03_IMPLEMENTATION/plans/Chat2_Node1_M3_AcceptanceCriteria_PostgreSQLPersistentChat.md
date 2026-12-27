# Chat 2 / Node 1 — M3 Acceptance Criteria
## PostgreSQL and Persistent Chat Backend

**Status:** ACCEPTANCE CRITERIA FINALIZED by Ayush on 27 December 2026.  
**Implementation status:** APPROVED TO BEGIN (27 December 2026); local M3-S1 environment setup and SQLAlchemy connection verification completed (28 December 2026); database foundation implementation remains in progress.  
**Source milestone:** M3, following accepted and merged M2.  
**Purpose:** Define the acceptance contract before preparing the implementation plan or authorizing implementation.

## 1. Objective

Replace M2's temporary stateless development-only model-check flow with a persistence-aware chat backend. Store conversations and messages in PostgreSQL, reuse the existing provider-independent ModelClient and Groq adapter, and implement a reliable message-generation lifecycle with retry support.

M3 is a milestone within the current Step 1 — Personal Coding Partner. It does not by itself declare Step 1 complete. The broader Step 1 daily-use and public-artifact gates remain tracked separately in the authoritative Build Order Plan.

## 2. Final user decisions

The following decisions were explicitly supplied by Ayush and are locked for M3 unless new technical evidence or a material requirement change justifies reopening them:

1. **Conversation deletion:** No deletion feature in M3. Neither soft-delete nor permanent-delete API is included.
2. **Conversation listing:** Return conversation metadata only. Do not include message previews or message content in list results.
3. **Model context:** Send only the current user message to the LLM. Do not send prior conversation messages as generation context in M3.
4. **Additional requirements:** None.

Retrieving a conversation may return its persisted message history for the application/client, but that history must not be fed into the LLM in M3. Persistence/history retrieval and model context are separate concerns.

## 3. Acceptance criteria

### M3-AC1 — PostgreSQL configuration
- PostgreSQL connection settings are supplied through backend environment configuration.
- Database credentials are not hardcoded or exposed in source control.
- Connection/setup failures are handled with safe, normalized errors.
- Local development setup is documented.

### M3-AC2 — Database architecture and separation
- SQLAlchemy is integrated for persistence.
- Database models, session lifecycle, and repository/data-access responsibilities are separated from API handlers and LLM/provider code.
- Existing M2 ModelClient, application-owned request/response/error types, Groq adapter, and provider boundary are reused.
- Groq SDK/provider-specific types do not leak into database or API domain layers.

### M3-AC3 — Alembic migrations
- Alembic is configured and migration history is committed.
- A fresh PostgreSQL database can be created to the current schema using migrations.
- Upgrade instructions are documented and verified.
- No manual table creation is required.

### M3-AC4 — Conversation persistence and APIs
- A conversation has a stable unique identifier and creation/update timestamps.
- The API can create, list, and retrieve conversations.
- Listing returns metadata only; no message preview or message body is included.
- Retrieving one conversation returns its persisted messages in a deterministic order.
- Conversations and their messages survive backend process restarts.

### M3-AC5 — Message persistence and integrity
- Each message has a stable unique identifier and belongs to a conversation through a foreign key.
- User and assistant roles are represented explicitly.
- Message content, status, and timestamps are persisted.
- Database constraints and indexes support referential integrity and the required lookup patterns.
- Invalid conversation references and invalid message states are rejected safely.

### M3-AC6 — Chat and conversation API contract
The implementation exposes documented, validated API endpoints for creating conversations, listing metadata, retrieving persisted history, sending a message, and retrying generation for an existing message.

The implementation plan fixes exact routes, request/response schemas, validation rules, and normalized HTTP error mapping before implementation. The M2 development-only model-check route is not the production chat contract.

### M3-AC7 — Persistence-first generation lifecycle
- Validate and normalize the submitted message before persistence: trim surrounding whitespace, reject an empty result, and enforce the 4,000-character maximum.
- Persist the user message before calling the ModelClient. A newly accepted user message enters PENDING.
- Atomically claim it as PROCESSING and call the existing ModelClient using only the current user message; do not include prior conversation messages.
- On successful generation, persist exactly one assistant response for that user message and mark the user message COMPLETED in one transaction, using an atomic conditional completion update that verifies the active attempt token before inserting the assistant response.
- On a terminal generation failure, preserve the user message and mark it FAILED only if the same attempt still owns it.
- A provider/network failure must not erase the persisted user message.
- The lifecycle and state transitions are deterministic and covered by tests.

### M3-AC8 — Retry and recover existing messages
- A FAILED user message can be retried through a dedicated retry operation.
- A PENDING user message older than the defined pending-recovery threshold (30 seconds) can be recovered through the same retry operation. This covers a process crash or database failure after the PENDING commit but before the initial PROCESSING claim.
- FAILED retry and stale-PENDING recovery both operate on the existing persisted user message; neither inserts a duplicate user message.
- Claiming either eligible state is atomic and assigns a fresh generation-attempt token.
- A successful retry/recovery persists one assistant response and transitions the original user message to COMPLETED.
- A message already COMPLETED cannot be regenerated through the retry operation. A fresh PENDING message younger than the threshold and an actively PROCESSING message are not eligible for recovery.
- Invalid, missing, or non-retryable message states return clear normalized errors.
- Retry behavior remains bounded by the existing M2 ModelClient/provider timeout and retry policy.

### M3-AC9 — Duplicate and concurrency protection
- Concurrent retry/recovery attempts cannot create multiple assistant responses for the same user message.
- Enforce the invariant using database constraints and transaction-safe conditional updates, not only an in-process check.
- Completion must first atomically transition the user row from PROCESSING to COMPLETED only when its generation_attempt_id matches the worker's token; only if that conditional update returns the row may the same transaction insert the assistant response.
- State transitions are safe under concurrent requests and process restarts.
- Do not claim exactly-once execution at the external Groq/provider level. A timeout or network failure can leave provider execution ambiguous; the application must prevent stale workers and duplicate persisted assistant responses.

### M3-AC10 — Error handling, privacy, and regression safety
- Database, validation, and provider failures produce safe, normalized API errors.
- No stack traces, API keys, credentials, connection URLs, SQL parameters, or provider-sensitive internals are exposed to clients or logs.
- SQLAlchemy engine parameter hiding is enabled. Central database-error handling logs only safe exception classification (exception type and SQLSTATE where available), never exception strings or tracebacks that may contain message content or credentials.
- Database configuration is optional at application startup and database connections are lazy; database-backed endpoints return a safe 503 when the database is not configured or unavailable. The existing health endpoint and M2 tests continue to work without DATABASE_URL.
- Logs do not contain credentials or full private prompts/responses.
- Existing M2 timeout, bounded retry, empty/truncated output, and provider error behavior remain intact.

### M3-AC11 — Automated and manual verification
- Unit tests cover services, repositories, validation, and state transitions where applicable.
- Integration tests run against PostgreSQL, not only SQLite or mocks, for database-specific behavior.
- Tests cover fresh migrations, conversation creation/list/retrieval, message persistence, restart durability, successful generation, failed generation, FAILED retry, stale-PENDING recovery after the commit-before-claim failure window, duplicate prevention, stale-worker fencing, and concurrent retry/recovery behavior.
- M1 and M2 regression suites pass, including health behavior when DATABASE_URL is absent.
- Ayush manually verifies the local end-to-end chat flow, persistence after backend restart, and retry/recovery behavior against the configured local PostgreSQL/Groq setup.
- Evidence provenance must distinguish tests run by Ayush, Antigravity, and ChatGPT. No test is claimed as executed unless evidence is available.

### M3-AC12 — Scope discipline
M3 does NOT include:
- Conversation deletion (soft or permanent).
- Message-history context sent to the LLM; only the current user message is sent.
- Message previews in conversation listing.
- Frontend chat UI.
- Authentication or multi-user support.
- Cross-chat memory or long-term application memory.
- Embeddings, vector search, or RAG.
- LangChain or LangGraph.
- Agents, tools, or multi-agent execution.
- Streaming, WebSockets, or background job infrastructure.
- Deployment or production infrastructure.
- Multiple providers, model routing, or per-agent model selection.
- Autonomous repository or terminal capabilities.

## 4. Acceptance and authorization rules

- These criteria define what M3 must satisfy; they do not assert that any M3 component is implemented or accepted.
- The detailed M3 implementation plan was approved by Ayush on 27 December 2026; formal approval is recorded in `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone3_PostgreSQLPersistentChat.md`.
- M3 implementation is authorized within the approved plan and staged gates. M3-S1 local environment/dependency setup and SQLAlchemy connectivity were verified on 28 December 2026; ORM/migration/schema implementation remains pending.
- Source commits/pushes, merge, and deployment remain subject to their existing separate authorization boundaries.
- M3 is accepted only after evidence for every applicable criterion is reviewed and Ayush explicitly accepts the milestone.

## 5. Decision provenance

Ayush finalized the following three scope decisions in Chat 2 on 27 December 2026:
- Conversation deletion: No deletion in M3.
- Conversation listing: Metadata only.
- Message history: Current message only.
- Additional requirements: None.

The 12 acceptance criteria above were finalized from those decisions and the proposed M3 scope. Any implementation detail not explicitly fixed here must be resolved in the implementation plan without changing these scope decisions.


## 6. Status update — 28 December 2026

This dated status addendum supersedes the earlier Section 4 statement that ORM/migration/schema implementation remained pending. That statement was accurate when this criteria document was written but is now historical.

- M3-S1 was implemented, tested, migrated against the isolated PostgreSQL 19 test DB `personal_ai_brain_test`, manually schema-inspected, and explicitly accepted by Ayush on 2026-12-28.
- Evidence: full suite 54 passed / 1 warning; S1 suite 6 passed / 1 warning; Alembic `0001_initial` successful; schema columns/constraints/indexes verified; health without DATABASE_URL returned HTTP 200; `git diff --check` clean.
- The main development database `personal_ai_brain` remains unmigrated; the test DB migration did not populate it.
- M3-S1 is ACCEPTED / CLOSED. M3-S2 is the next stage and has not started/completed. M3 overall remains in progress.
- Chat 2 closed 2026-12-28 / Project Day 3. Next session: Chat 3 / Node 1 / Day 4 (2026-12-29). Count project days by calendar dates, not chats/sessions.
- Formal S1 acceptance: `06_APPROVALS/approved/Chat2_Node1_Acceptance_Step1_Milestone3S1_DatabaseFoundationAndInitialMigration.md`.
