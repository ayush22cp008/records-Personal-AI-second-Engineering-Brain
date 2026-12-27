# Chat 2 — Node 1 — M3-S1 Database Foundation and Initial Migration

**Project:** Personal AI Engineering Brain  
**Source repository:** https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain  
**Records repository:** https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain  
**Active task:** Step 1 / M3-S1 — database foundation and migrations  
**Approval:** M3 implementation was explicitly approved by Ayush on 27 December 2026. See `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone3_PostgreSQLPersistentChat.md`. This instruction is within that approved scope.  
**Execution:** Local only. No source commit, push, PR, merge, or deployment.

## 1. Read before acting

Read these records first:
1. `00_PROJECT_CONTROL/General Project Setup.txt`
2. `00_PROJECT_CONTROL/PROJECT_STATE.md`
3. `00_PROJECT_CONTROL/CURRENT_STATUS.md`
4. `00_PROJECT_CONTROL/MASTER_ARCHITECTURE.md`
5. `00_PROJECT_CONTROL/Personal_AI_Engineering_Brain_Project_Decision_Record.md`
6. `03_IMPLEMENTATION/plans/Chat2_Node1_M3_ImplementationPlan_PostgreSQLPersistentChat.md`
7. `03_IMPLEMENTATION/plans/Chat2_Node1_M3_AcceptanceCriteria_PostgreSQLPersistentChat.md`
8. `03_IMPLEMENTATION/implementation_reports/Chat2_Node1_M3S1_EnvironmentSetupAndConnectionVerification.md`
9. `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone3_PostgreSQLPersistentChat.md`

The plan and acceptance criteria are authoritative. If an older paragraph contradicts the formal approval or latest project status, use the formal approval and latest status; do not treat stale draft language as a cancellation of approval.

## 2. Verified local environment — do not repeat setup

Ayush has manually completed and verified:
- Source working directory: `C:\Users\ayush\Desktop\personal_ai_second_engineering_brain`
- Backend virtual environment: `backend\.venv` (Python 3.11.7).
- PostgreSQL 19.0 at `localhost:5433`.
- Database: `personal_ai_brain`.
- Application role: `personal_ai_app`.
- SQLAlchemy 2.0.59, Alembic 1.20.1, Psycopg 3.3.11 installed in `backend\.venv`.
- `pip check` passed.
- SQLAlchemy connected successfully through `backend/.env` and returned database `personal_ai_brain`, user `personal_ai_app`, port `5433`.
- The password contains URL-special characters and is correctly percent-encoded in the local `DATABASE_URL`.

**Do not** reinstall these dependencies, reset the DB password, edit the password, print or expose `.env`, or ask Ayush for credentials. Never print the connection URL. PostgreSQL 16 is a separate existing installation and must not be altered or uninstalled.

## 3. Mandatory preflight — inspection only

Before editing any file or changing the database:
1. Confirm the absolute project root, Git root, current directory, repository identity, branch, and `git status --short`.
2. Inspect the complete relevant backend tree, current config/settings, app factory, requirements, tests, ignore rules, README, and local migration-related files.
3. Confirm whether `backend/.env` and `backend/.venv` are ignored. Never read or print secret values.
4. Inspect the target PostgreSQL database read-only: server version, current database/user/port, and whether any non-system schemas/tables or Alembic version table already exist. Do not print credentials.
5. Compare actual local source state with the approved M3 plan and this task.
6. Report preflight findings and any unexpected/uncommitted work. Preserve all pre-existing user changes.

**STOP before modifications** if the source root/repository/branch is unexpected, the worktree has changes that may conflict, the target DB already contains unexpected application objects/data, credentials are missing, or the environment differs materially from the verified baseline. Explain the evidence and ask Ayush; do not reset, clean, overwrite, drop, recreate, or reinitialize anything.

## 4. Approved objective — S1 only

Implement the database foundation required by M3:
- optional `DATABASE_URL` application setting;
- lazy synchronous SQLAlchemy engine and session lifecycle;
- declarative ORM base and M3 Conversation/Message models;
- Alembic configuration and initial migration;
- safe local migration instructions;
- PostgreSQL integration-test configuration for later M3 stages.

Keep the existing synchronous FastAPI and M2 `ModelService.generate_single_turn(current_message)` architecture. Use SQLAlchemy 2.x sync APIs and Psycopg 3. Do not introduce async SQLAlchemy.

## 5. Required implementation details

### 5.1 Configuration and engine/session lifecycle
- Extend existing `backend/app/config.py` Settings/load_settings convention; do not create a competing settings system.
- Add optional `DATABASE_URL`. Missing URL must not prevent app import/startup or the existing `GET /api/v1/health` from working.
- Database engine/session creation must be lazy. No connection attempt during module import, app construction, or health checks.
- Use SQLAlchemy `create_engine` with `hide_parameters=True`; use a synchronous `sessionmaker` with explicit lifecycle/close behavior.
- Do not expose credentials or URL in logs, exceptions, API responses, or diagnostics.
- Keep DB dependencies injectable/testable. Do not create a global live connection.
- Do not add schema auto-creation at startup. Migrations are explicit.
- Database-backed dependency behavior for missing/unavailable DB must be safe and normalized (HTTP 503 when routes are introduced in later stages); do not add those APIs in this task.
- Preserve all M1/M2 settings and existing health/dev-route behavior.

### 5.2 ORM models and constraints
Implement the schema in the approved M3 plan:
- `conversations`: UUID primary key, timezone-aware `created_at`, timezone-aware `updated_at`.
- `messages`: UUID primary key; non-null conversation FK; role; text content; status; nullable self-FK `in_reply_to_message_id`; nullable UUID `generation_attempt_id`; nullable timezone-aware `processing_started_at`; timezone-aware `created_at`.
- Use portable, explicit types/constraints consistent with PostgreSQL 19 and SQLAlchemy 2.x.
- Enforce valid roles (`user`, `assistant`) and allowed statuses. User lifecycle: PENDING, PROCESSING, COMPLETED, FAILED. Assistant rows are COMPLETED.
- Enforce response association rules: assistant response references its user message; user rows do not point to a parent response. Add a unique partial index on `in_reply_to_message_id` for assistant rows so at most one persisted assistant response can exist per user message.
- Add FK constraints and the indexes required by the approved plan, including conversation/message deterministic-order lookups and state/processing lookups.
- Use database constraints for invariants; do not rely only on Python validation.
- Keep schema names, constraint names, and migration operations deterministic and reviewable.
- Do not add deletion/soft-deletion, title/summary, user/auth ownership, preview, or unrelated columns.

### 5.3 Alembic
- Initialize/configure Alembic under `backend` using the actual repository layout.
- Ensure Alembic metadata imports all ORM models.
- Read the migration URL from the same safe backend configuration without logging it. Do not hardcode credentials in `alembic.ini`.
- Generate/review a deterministic initial migration. Do not rely blindly on autogenerate; inspect every operation and constraint.
- Migration must create the approved tables, FKs, checks, partial unique index, and supporting indexes.
- Do not run migrations automatically at app startup.
- Provide exact local commands for `alembic upgrade head`, `alembic current`, and fresh-database verification.

### 5.4 PostgreSQL integration-test configuration
- Use PostgreSQL for integration tests; SQLite is not an acceptable substitute for PostgreSQL-specific constraints/indexes/transaction behavior.
- Keep unit tests fast and independent of a live DB.
- Configure integration tests to use an explicit dedicated test database URL (for example `TEST_DATABASE_URL`), not the normal development database by default.
- Never drop, truncate, recreate, or migrate an arbitrary database. Require an explicit dedicated test DB name/guard before any destructive test fixture operation.
- If no dedicated test database exists, do not create/drop one or repurpose `personal_ai_brain` without Ayush's explicit approval. Instead, implement safe configuration/guardrails and report the exact manual provisioning step needed.
- Do not run the full integration suite against a database containing unknown data.
- Add focused tests for optional DB config, lazy engine creation (no connect on import/health), session lifecycle, model metadata/constraints, and Alembic metadata discovery. Add PostgreSQL integration tests for actual migration/DDL only when a dedicated safe test DB is available.
- No SQLite fallback for acceptance evidence.

## 6. Explicitly out of scope — do not implement

Do not add:
- conversation/message repositories or CRUD services;
- conversation APIs or chat/retry APIs;
- persistence-first generation lifecycle;
- model calls from DB layer;
- retry/recovery/concurrency orchestration;
- frontend/chat UI;
- authentication, multi-user, deletion, message previews;
- RAG, memory, agents, tools, LangChain/LangGraph;
- streaming, WebSockets, background workers;
- Docker/Compose, hosted database, deployment, CI/CD;
- new provider/model routing or changes to M2 Groq/model behavior;
- unrelated refactors or dependency upgrades.

Do not alter the already approved dependency pins. No additional dependency unless the plan requires it and you report the reason before adding it.

## 7. Verification required

Use the project interpreter explicitly:
```powershell
.\.venv\Scripts\python.exe
```

Run and report exact commands/results:
1. Existing backend unit/regression tests (including M1 health and M2 tests).
2. New DB configuration/session/model tests.
3. Alembic configuration check and migration history inspection.
4. If a dedicated test DB is safely available: migrate it from empty to head, inspect current revision, inspect tables/constraints/indexes in PostgreSQL, and test downgrade only if explicitly safe and non-destructive to user data.
5. Verify application startup and `GET /api/v1/health` with `DATABASE_URL` absent; health must still work and no DB connection should be attempted.
6. Verify application startup and health with valid `DATABASE_URL`; still no DB connection should occur until a DB-backed session is requested.
7. Verify no secrets/URL values appear in logs, test output, generated migration, `.env.example`, or git diff.
8. Run `git diff --check`, inspect `git diff --stat`, list untracked files separately, and capture final `git status --short`.
9. Report any checks not run and why. Never invent success.

If a dedicated test DB is not available, do not silently skip that fact: mark PostgreSQL migration execution as BLOCKED/NOT RUN pending safe test DB provisioning. Do not run a destructive migration against the only local database just to get a green result; ask Ayush before any irreversible or uncertain DB operation.

## 8. Required Antigravity report

Save a concise implementation report in the records repo at:
`03_IMPLEMENTATION/implementation_reports/Chat2_Node1_M3S1_DatabaseFoundationAndInitialMigration_Report.md`

The report must include:
- preflight: project root, Git root, branch, initial worktree, repository identity, DB schema baseline;
- design summary and actual files created/modified/deleted;
- configuration/engine/session behavior;
- model tables/columns/constraints/indexes;
- Alembic revision ID and migration contents;
- exact test/migration/health commands and actual results;
- PostgreSQL test DB identity (never credentials) or reason migration tests were blocked;
- security/scope review;
- final Git status, untracked files, and confirmation no commit/push/merge/deploy occurred;
- blockers and recommendation: READY FOR CHATGPT REVIEW or BLOCKED.

Antigravity must not modify the records repo as a substitute for source implementation. The report belongs in records only after source implementation/evidence is available. Do not create extra reports or handoffs unless necessary.

## 9. Stop condition and authority

Stop after S1 database foundation and initial migration. Do not start M3-S2 conversation persistence.

Do not commit or push source changes, create/push branches, open/merge PRs, or deploy. Ayush will manually inspect and test the local implementation and remains the final authority. Do not declare S1 or M3 accepted; report readiness for review only.
