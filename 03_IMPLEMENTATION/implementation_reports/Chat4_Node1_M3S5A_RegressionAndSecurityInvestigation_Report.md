# M3-S5 Stage A — Regression and Security Investigation

Chat 4 / Node 1 / Day 5 / 30 December 2026 (IST)  
Executor: Codex  
Disposition: Ready for ChatGPT and Claude independent review. Hold M3 acceptance pending disposition of the findings and the remaining verification gates.

## Baseline and execution

Reviewed the approved Stage A instruction, updated S5 plan including §3A and AC mapping, General Project Setup, current state/status, approved M3 plan/criteria and S1–S4 reports. Reviewed actual source and tests. The source was C:\Users\ayush\Desktop\personal_ai_second_engineering_brain with origin ayush22cp008/Personal-AI-second-Engineering-Brain. Local main, origin/main and GitHub main matched c3f662f9da9e863d4070b9828b908c64abe49664. The tree was clean at preflight and postflight. Tracked files changed: none.

From backend using the existing Python 3.11.7 venv:

- `.\.venv\Scripts\python.exe -m pytest -q -ra --tb=short --no-showlocals` ran once with command-specific outside-sandbox approval and returned **108 passed, 0 skipped, 1 warning in 7.73s**. The warning was the existing Starlette TestClient/httpx deprecation.
- `.\.venv\Scripts\python.exe -m pip check` returned No broken requirements found. `git diff --check` produced no findings. `git status --short --branch` showed clean main tracking origin/main.
- Before and after the suite, a read-only preflight using the existing isolated_database fixture verified PostgreSQL 19.0 on localhost:5433, database personal_ai_brain_test, role personal_ai_app, revision 0001_initial, expected public tables and columns, constraint and index names, and zero conversation and message rows. Explicit TEST_DATABASE_URL and fixture-owned cleanup were used. No migration, schema change, main database or PostgreSQL 16 activity occurred.
- Additional probes used the same interpreter via stdin, TestClient and synthetic inputs/injected faults. Models and provider SDK calls used fakes. No live Groq calls were made.

## Findings at the verified source SHA

1. **Medium, confirmed, AC10 review blocker. Development validation reflects rejected input.** The guard in backend/app/main.py:58–60 kept the route absent in production (404). In development both an oversized synthetic string and an invalid object returned 422 and reflected their markers in the response, with zero fake provider calls and no body marker in captured logs. backend/app/api/dev_routes.py:10–11 declares the validation and backend/app/api/conversation_errors.py:67–74 falls through to the default FastAPI handler. Request content can be copied into client error captures. Proposed correction: sanitize validation errors for the dev endpoint while preserving its 422 status, documented error shape as agreed, successful responses and normalized model-error behavior. Verify both probe shapes, no body-marker exposure, no model call on validation, and the production route guard.

2. **Medium, confirmed documentation gap, AC1/AC3/AC6 closure blocker.** README.md:3–6 and :80–82 still describe M1 and say there is no DB or model SDK, while the code has persistent conversation/chat/retry routes and an Alembic revision. README.md:48 and :67 unconditionally copy env files and can overwrite local configuration when followed on an existing install. README.md:37–71 lacks current PostgreSQL configuration, deliberate migration targeting, guarded integration-test setup and the API summary. The Alembic target resolves explicit sqlalchemy.url first, then DATABASE_URL (backend/alembic/env.py:18–25). Proposed correction: document current scope and routes, preserve existing env files, and add deliberate isolated DB, migration and test instructions. Verify the commands and descriptions against the approved local setup and test guard before publication.

3. **Low, confirmed documentation mismatch, AC1/AC11.** backend/.env.example:20 says the DB name merely needs to contain “test”. backend/tests/conftest.py:15–32 requires an explicit postgresql+psycopg URL with localhost or 127.0.0.1, port 5433, personal_ai_brain_test, personal_ai_app and no URL query fields. Lines 34–94 require the appropriate schema, revision and empty application tables. Proposed correction: update the comment and verify it matches the fixture. The guard remains in force.

4. **Medium, confirmed adapter behavior with a fake clock, AC10/M2 budget contract requires review.** backend/app/llm/groq_adapter.py:157–182 clips the attempt timeout to the remaining budget and checks the clock before dispatch; the successful return path does not check the deadline again. An injected SDK returned a successful result at simulated elapsed 121 seconds against a 120-second budget, and the adapter accepted it. Runtime duration with Groq was not measured. The existing retry scheduling and sleep budget tests passed, and database attempt fencing limits stale persistence. Proposed minimal correction for review: reject success received after the deadline with normalized TIMEOUT/504 and cover it with an injected-clock test. Separately decide whether the contract requires cancellation at the deadline while the SDK is still in flight, since a post-return check alone cannot enforce a hard wall-clock stop.

5. **Low, confirmed configuration traceback hygiene, AC10.** backend/app/config.py:64–81 raises safe top-level parse messages but chains conversion exceptions. Offline probes of the timeout and retry-count fields showed the synthetic invalid value in formatted chained tracebacks. This is local startup diagnostics and does not establish a credential leak. If a sensitive value is accidentally pasted into one of these variables, its text can reach startup diagnostics. Proposed correction: suppress the conversion exception chain while retaining the field-name diagnostic and fail-fast startup. Verify with synthetic invalid int and float values.

6. **Low, confirmed configuration behavior, policy decision pending.** The effective local model selection matched openai/gpt-oss-120b and the env template/default agree with approved M2. backend/app/config.py:8, :33–35 and :84–95 allow any non-empty operator-supplied model ID, passed to the provider by backend/app/llm/service.py:25–33. An offline configuration probe accepted a synthetic alternative. M2 requires one approved initial model and controlled backend configuration. No request-supplied model override or live provider policy check was demonstrated. Confirm whether the provider project allowlist alone is the agreed control. If local enforcement is required, validate the approved ID at startup and add a test for a rejected alternative. No unapproved model was called.

## Security evidence and limits

- `git ls-files`, `git check-ignore` and a redacted pattern scan of 19 commits across local refs and 92 unique tracked blobs found only the two tracked env examples and no historical non-example env path. Candidate URL/literal assignments were in backend/.env.example:17 and synthetic fixtures in backend/tests/test_db_foundation.py:42,63, test_dev_route.py:13, test_groq_adapter.py (for example :45) and test_prompts_service.py:22. No provider-key, private-key or AWS ID matches and no real credential was identified by the targeted scan. The scan emitted candidate paths, line numbers, abbreviated commits and counts only. It does not cover every secret format, unreferenced commits or other repositories.
- Settings excludes API key and DB URL from its repr (backend/app/config.py:23,31). Lazy initialization and parameter hiding are explicit in backend/app/db/session.py:18–52. Health returned 200 with malformed DB configuration. The conversation endpoint returned normalized 503. A synthetic database failure logged exception classification and SQLSTATE 08001 with no input marker; database response and captured database log did not contain the marker (backend/app/api/conversation_errors.py:35–47). Passing regressions covered safe 500/503 and SQLSTATE 23502 on insert rollback.
- Production dev-route probes returned 404. A fake SDK auth failure returned the development route's accepted normalized 401 without reflecting the injected provider body. Chat and retry validation returned safe 422 responses. The retry path segment marker appeared in the HTTPX INFO request URL log; it did not appear in the response or an application validation diagnostic. No real server access-log configuration was verified. Use UUID-only path parameters and avoid putting private content in URLs.
- Existing tests confirm configuration bounds, SDK automatic retries disabled, M2 normalization and Retry-After handling, session closure before generation, and current user text only. Token predicates, partial unique assistant index and real PostgreSQL rollback/contender tests protect at most one persisted reply; the provider can be invoked again on takeover.
- Installed backend versions were FastAPI 0.168.5, Starlette 1.11.2, Pydantic 2.14.4, Uvicorn 0.58.0, python-dotenv 1.2.5, Groq 0.37.1, pytest 8.4.2, httpx 0.29.0, SQLAlchemy 2.0.59, Alembic 1.20.1 and Psycopg/binary 3.3.11. pip check establishes declared dependency consistency. No dependency advisory freshness scan or frontend build was performed in this stage. No comprehensive vulnerability assurance.
- Authentication, public exposure, broader request limits and operational controls remain outside M3. The local loopback run posture still applies.

## Acceptance evidence map

| Criterion | Evidence and gaps |
|---|---|
| AC1 DB config | S1 setup, optional/lazy DB, safe 503 and guarded PostgreSQL regression. Setup docs and test URL comment need correction. |
| AC2 separation | Actual API/service/repository/DB/ModelClient code and passing integration suite. |
| AC3 migrations | S1 records cover the successful initial migration. Stage A verified revision and schema without migrating. README migration instructions are pending. |
| AC4 conversation durability | S2 API/recreation regression and prior Ayush full process restart. S5 live end-to-end restart remains pending. |
| AC5 integrity | PostgreSQL schema, linked messages, constraint and duplicate-assistant checks. |
| AC6 API contracts | Passing conversation/send/retry tests. Current usage docs and live sequence remain pending. |
| AC7 persistence-first generation | S3 tests observe committed pending/processing rows, preserve terminal failures and pass only current text. S5 live success and controlled failure remain pending. |
| AC8 retry/recovery | S4 real PG tests and Ayush prior manual fake evidence. Live retry remains pending. |
| AC9 concurrency | Independent PostgreSQL sessions, contention, stale fencing, unique index and rollback tests passed. |
| AC10 privacy/regression | Full suite passed and normalized paths verified. Development validation and deadline findings require review. Startup traceback hygiene and model-control clarification are follow-ups. |
| AC11 verification | Regression, dependency consistency and cleanup verified. Claude review, ChatGPT reconciliation, any authorized correction/regression and Ayush’s live verification remain pending. |
| AC12 scope | S1–S4 application boundaries preserved. Stage A changed no tracked files. |

Stop for ChatGPT and Claude’s sequential review. Any corrections, live verification and final acceptance require separate decisions.
