# M3-S4 Implementation Report

Chat 4 / Node 1 / Day 5 / 30 December 2026 (IST)  
Executor: Codex  
Status: Ready for ChatGPT review. Ayush’s manual verification and acceptance remain pending.

## Preflight

Reviewed the scoped approval, official Chat 3 handoff, General Project Setup, project state/status and decisions, and applicable M3 plan and acceptance criteria. The source root was C:\Users\ayush\Desktop\personal_ai_second_engineering_brain. The origin was ayush22cp008/Personal-AI-second-Engineering-Brain. The working tree was clean on main and local HEAD, origin/main and GitHub main matched 60c4a4052f4cd185d669c9024463408b717e4bfa. Used backend/.venv with Python 3.11.7 and the existing dependencies.

## Implementation

POST /api/v1/messages/{message_id}/retry is available in development and production. It validates the UUID and uses the stored user message. A single conditional UPDATE RETURNING claims FAILED immediately, PENDING after 30 seconds, or PROCESSING after 150 seconds. PostgreSQL statement time controls eligibility. Processing timestamps must be finite and non-null. A successful claim sets a new attempt UUID and processing start time and commits the conversation timestamp update before model generation. The attempt retains the original user message and adds a reply only through the existing fenced completion transaction.

Unknown IDs return 404 MESSAGE_NOT_FOUND. Ineligible messages, including assistant rows, return 409 MESSAGE_STATE_CONFLICT with the existing message ID and observed status. Malformed UUIDs return a safe 422. Send and retry share generation and finalization. Both use the existing M2 model factory, normalized provider errors, safe database errors and the five-field error envelope. A conditional terminal write that loses ownership cannot overwrite the newer attempt. The existing unique assistant index supplies a second persistence safeguard. A lease takeover may cause another model invocation. The persistence guarantee is at most one assistant reply per user message.

## Automated evidence

From backend with command-specific outside-sandbox approval:

- `.\.venv\Scripts\python.exe -m pytest -q -ra --tb=short --no-showlocals tests/test_chat_retry.py` passed 17 tests, zero skips and one warning in 4.08 seconds.
- `.\.venv\Scripts\python.exe -m pytest -q -ra --tb=no --no-showlocals` passed 108 tests, zero skips and one warning in 7.37 seconds. This includes existing M1, M2, S2 and S3 tests.
- Both runs reported the existing Starlette TestClient/httpx deprecation. The project interpreter's pip check found no broken requirements. Git diff --check passed. Targeted credential and whitespace checks passed across all five files, including the untracked test.

Read-only preflight and postflight both verified PostgreSQL 19.0, localhost:5433, personal_ai_brain_test, role personal_ai_app, revision 0001_initial and zero conversation/message rows. The existing fixture uses only explicit TEST_DATABASE_URL, checks schema, columns, constraints, indexes and row counts before writes, and cleans by owned conversation IDs. The tests used only injected model fakes. The main development database, PostgreSQL 16 and schema were untouched.

Independent sessions observed committed claims with fresh tokens and checked that the application had zero checked-out connections inside the fake model call. Tests covered the exact original user ID and text, associated assistant, listing/history, timestamp updates, no new user rows, validation, safe errors and a normalized model failure. Controlled timestamps exercised PENDING and PROCESSING on both sides of the thresholds and tested missing and non-finite processing timestamps.

Three simultaneous-request cases made distinct PostgreSQL sessions contend on the same eligible row. An observer checked pg_blocking_pids before releasing the winner's transaction. In each case the losing request received 409 and called the fake model zero times. The winner generated once and saved exactly one linked reply. Bounded events also delayed an initial send claim while retry recovered its PENDING row, and delayed old model success and failure during actual lease takeovers. The old worker returned 409 in both cases. Other tests covered recovery after simulated initial claim database failure, retry claim database failure, a real PostgreSQL assistant insert failure rolling back completion, recovery of the same user ID, and the unique index rejecting a duplicate reply.

## Changed files and Git status

Modified:
- backend/app/api/chat_routes.py
- backend/app/api/conversation_errors.py
- backend/app/repositories/chat.py
- backend/app/services/chat.py

Untracked:
- backend/tests/test_chat_retry.py

The local main branch and origin/main remained at 60c4a4052f4cd185d669c9024463408b717e4bfa with an empty staged diff. No source commit, push, branch or PR was created. S5 remains separate.

## Manual verification

Ayush can use the guarded isolated database and a fake model to confirm a failed send can be retried on the same ID, fresh or active messages receive 409, and a simulated expired lease recovers with one linked assistant. Review the persisted history and metadata count and verify targeted cleanup. Live provider verification and milestone acceptance remain separate.
