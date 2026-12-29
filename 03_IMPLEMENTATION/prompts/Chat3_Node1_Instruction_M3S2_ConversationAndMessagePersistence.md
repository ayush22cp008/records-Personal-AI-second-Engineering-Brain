# Chat 3 / Node 1 — M3-S2 Conversation and Message Persistence

**Project:** Personal AI Engineering Brain  
**Date / day:** 29 December 2026 / Day 4  
**Approval:** Ayush explicitly approved the scoped M3-S2 execution on 29 December 2026. M3-S1 was accepted on 28 December; its GitHub checkpoint closed on 29 December.  
**Executor:** Codex (primary); ChatGPT reviews; Ayush retains final authority.  
**Execution:** Local source changes and isolated test DB verification only. No source commit/push/branch/PR/merge/deployment or start of S3.

## 1. Authority and preflight

Read the existing project governance at `00_PROJECT_CONTROL/General Project Setup.txt`, current `PROJECT_STATE.md` and `CURRENT_STATUS.md`, and these approved records:
- `03_IMPLEMENTATION/plans/Chat2_Node1_M3_ImplementationPlan_PostgreSQLPersistentChat.md` — sections 3–6, 8 (S2), 9–10 and latest status addendum.
- `03_IMPLEMENTATION/plans/Chat2_Node1_M3_AcceptanceCriteria_PostgreSQLPersistentChat.md` — especially AC2, AC4–5, AC6 (conversation routes only), AC10–12.
- `03_IMPLEMENTATION/implementation_reports/Chat2_Node1_M3S1_DatabaseFoundationAndInitialMigration_Report.md` and the formal M3 approval in `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone3_PostgreSQLPersistentChat.md`.

Source: https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain
Records: https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain

Confirm local project/Git root, origin, branch, HEAD and clean working tree. Expected source main is `071bf00e03400661038b354556c7148f3a915f44`. Inspect actual app factory, DB manager and ORM in `backend/app/db/`, config, migration and tests. Reuse their conventions; do not move the existing models to a new layout or repeat S1. Stop for a material baseline mismatch or conflicting local work; preserve all user changes.

Use existing Windows backend virtual environment. Prior baseline: 54 passed / 1 warning. Do not reinstall dependencies or change secrets. Retain Ask for approval; request individual outside-sandbox command approval if local sockets require it.

## 2. Implement S2 only

- Add separated synchronous repositories, conversation service, Pydantic schemas and conversation router; integrate with the existing FastAPI app factory and lazy DatabaseManager. Repositories handle queries, service owns transactions; no SQL/provider SDK in HTTP handlers. Use distinct sessions per operation/request and close/rollback safely.
- Reuse accepted S1 Conversation and Message ORM schema, timestamps, constraints and indexes. Do not change migration/schema unless a blocker is identified and Ayush separately approves. Support persisted-history reads; do not add generation/message submission or retry operations in this stage.
- Implement the approved contracts exactly (plan §6.1–6.3):
  - POST /api/v1/conversations: empty JSON object; 201 with id, created_at, updated_at.
  - GET /api/v1/conversations: limit 1–100 (default 20); offset >= 0 (default 0); 200 with items, limit, offset. Item fields: id, created_at, updated_at, message_count (including zero). Stable order updated_at DESC, id DESC. No preview/content/messages/summary.
  - GET /api/v1/conversations/{conversation_id}: 200 with id, created_at, updated_at, messages. Each message: id, role, content, status, created_at, in_reply_to_message_id; stable order created_at ASC, id ASC. Empty history is an empty list. UUIDs serialized as strings, timestamps ISO-8601 UTC. Unknown valid UUID returns 404 CONVERSATION_NOT_FOUND.
- Use the approved error envelope: error_code, message, retryable, message_id, status; message_id/status null for conversation-level errors. Invalid input/pagination/UUID: 422; database not configured/unavailable: safe 503. Follow plan for other DB errors; central safe handling must log only exception class and SQLSTATE if available, no exception text/tracebacks/SQL parameters or secrets. Preserve existing M1/M2 endpoint behavior, optional DATABASE_URL, lazy startup/health and hide_parameters=True.

## 3. Isolated PostgreSQL verification

Only use existing `personal_ai_brain_test` on PostgreSQL 19, localhost:5433, role `personal_ai_app`, for database tests. The main `personal_ai_brain` is NOT authorized for mutations or migrations. PostgreSQL 16 stays untouched. Require an explicit test-only URL/configuration (e.g. TEST_DATABASE_URL); never silently fall back to DATABASE_URL or print either URL. Verify actual database identity, port, role, schema and Alembic revision read-only before any test writes. Expected revision: 0001_initial. If test URL is missing, target incorrect/not verified, or unexpected data/schema exists, stop DB writes and report blocker; ask Ayush to provide configuration locally without exposing secrets. Never reset/drop/truncate databases/tables or run blanket deletes. Use isolated test records, controlled cleanup of only test-owned rows, or rollback as appropriate; no schema changes.

Add targeted tests for create/list/get, metadata only, pagination/bounds, stable order (including timestamp ties), message counts/history and role/status/association serialization using test fixtures, valid missing ID vs invalid UUID, optional DB config and safe DB failure handling; verify rollback/session closure as applicable. Use PostgreSQL, not SQLite, for persistence integration evidence. Test durability by committing test records, restarting/recreating the backend with fresh DB sessions and retrieving them; report whether an actual process restart or only app recreation was tested. Ayush will separately manually verify the actual restart before acceptance. Automated tests must make zero live Groq calls.

Run full existing + new backend tests with the project interpreter, pip check, git diff --check, scope/security review and final git status. Record exact test counts, warnings, commands and skips; do not imply skipped/blocked tests passed. Existing M1/M2 tests and dev-only route guard must remain green.

## 4. Out of scope and report

No chat POST, retry APIs, generation/state-machine/concurrency orchestration, deletion, LLM context/history injection, frontend/auth/RAG/agents, extra provider/dependencies, unrelated refactor, live Groq, main DB mutation/migration, or S3 work. No new governance files, AGENTS.md, or unrelated records edits.

Save one implementation report at `03_IMPLEMENTATION/implementation_reports/Chat3_Node1_M3S2_ConversationAndMessagePersistence_Report.md` in records. Include preflight, actual changed files, endpoint contracts, isolation/DB identity (no credentials), test commands/results including durability evidence, security/scope check, final local Git diff/status including untracked files, blockers and manual verification steps for Ayush. Preserve source changes locally, do not commit/push source or automatically push records; ask Ayush for any needed Git publication approval. Stop after S2, report READY FOR CHATGPT REVIEW or BLOCKED; do not declare acceptance.
