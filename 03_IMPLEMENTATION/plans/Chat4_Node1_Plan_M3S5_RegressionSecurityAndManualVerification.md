# M3-S5 — Final regression, security review, and manual verification

Chat 4 / Node 1 / Day 5 / 30 December 2026 (IST).
Status: planning and read-only security review explicitly approved by Ayush; proposed execution scope awaiting separate approval. No S5 automated test, source edit, migration, or live provider call executed during planning.

## 1. Verified baseline and objective

Local main, origin/main, and GitHub main independently confirmed identical at c3f662f9da9e863d4070b9828b908c64abe49664; clean local tree. PR #4 merged. Ayush's screenshot confirms fast-forward of five files (+524/-24), matching hashes, no remaining changes. M3-S1 through S4 accepted and closed; S4 review evidence and formal acceptance remain authoritative. Prior Codex full suite 108 passed and Ayush S4 focused 17 passed; these are pre-merge evidence, not a new S5 run.

S5 is the final verification stage of M3 (PostgreSQL persistent chat backend), not completion of Step 1 or the whole product. Follow approved M3 implementation plan section 8 S5, sections 9–12, and M3-AC1..AC12. Use the existing General Project Setup governance: ChatGPT plans/reviews, Codex executes scoped investigation, Ayush manually verifies and accepts. No implementation fixes bundled into the investigation.

## 2. Preliminary security/documentation review (read-only)

Confirmed source observations at the verified commit:
- .gitignore ignores local .env and .env.* except example templates; git ls-files returned only backend/.env.example and frontend/.env.example among env paths. git check-ignore verified backend/.env and frontend/.env.local ignored. No real environment file contents read. A limited filename/content-pattern scan of tracked production files found no matches for the targeted long Groq-key or credential-bearing PostgreSQL URL patterns; this is not a complete secret-history audit.
- backend/.env.example contains empty GROQ_API_KEY, DATABASE_URL, TEST_DATABASE_URL and a placeholder URL comment; frontend template contains only the local public API base URL. Settings marks API key and database URL repr=False.
- DatabaseManager uses lazy engine creation, hide_parameters=True, bounded session lifetime. Alembic uses explicit migration commands and parameter hiding. Health does not require DB connection; chat/conv validation/error handlers use safe envelopes and database logging emits classification and validated SQLSTATE only. ORM uses parameterized queries. Message length and pagination bounds, attempt fencing and unique response index are present. The M2 dev router is registered only for development. These are static observations; final regression/runtime evidence pending.
- CONFIRMED documentation gap (in scope AC1/AC3/AC6): README still describes only Milestone 1 and incorrectly says no database or model SDK; lack of current persistent-chat, migration, test and security instructions. Existing Copy-Item commands can overwrite local env files if used unconditionally. Correct docs only after Ayush approves the scoped fix.
- CONFIRMED documentation mismatch: backend/.env.example comment says test DB name merely must contain 'test'. The actual fixture requires PostgreSQL 19 on localhost/127.0.0.1:5433, personal_ai_brain_test, personal_ai_app, postgresql+psycopg with no query parameters, and exact schema/revision/empty tables. Update comment after approval; never weaken fixture.
- NEEDS RUNTIME EVIDENCE (privacy/AC10): the shared validation-error handler sanitizes persistent chat/conversation routes, but falls back to default FastAPI validation for the development-only /api/v1/dev/model-check route. Verify whether malformed/oversized synthetic input is reflected in the response; if confirmed, propose minimal safe normalization preserving accepted M2 behavior, no raw input, with targeted regression test. Do not auto-fix.
- INVESTIGATE: actual provider failure/log sanitization and startup/config failure paths, bounded model duration/retries, configured model allowlist according to approved M2 decision, no credential or private-input exposure; use synthetic sentinels and injected fakes only. Review dependency integrity and advisory evidence if tooling/network access is approved; no assumption that dependencies are vulnerability-free. Do not upgrade automatically.
- KNOWN SCOPE LIMITATION: persistent endpoints have no authentication or multi-user ownership (explicit M3 exclusion). Keep server bound to 127.0.0.1; do not expose publicly or treat the application as production-ready. Public deployment/auth, ingress body limits, broader abuse/rate controls and backup/restore are later matters. No schema/model-routing/agent/history/UI changes.

Read-only planning did not access real .env content, database, or Groq, and did not change source.

## 3. Proposed S5-A execution: Codex investigation and regression (separate approval)

1. Confirm source root, origin, clean main, expected head and actual Python project venv. Stop on drift; never discard local work. Read existing M3 plans, S1–S4 reports, current state, and this plan.
2. Confirm guarded isolated PostgreSQL test target via existing fixture: explicit TEST_DATABASE_URL, exact identity/version/schema/indexes/constraints/revision 0001_initial and zero app rows before writes. Do not silently substitute DATABASE_URL, recreate/migrate main or test DB, access PostgreSQL 16, truncate or blanket-delete. If mismatch, stop. Only clean owned fixture rows and verify zero app rows/revision after tests. Existing S1 evidence covers fresh migration; fresh DB re-creation not required for this final regression unless evidence is insufficient and Ayush separately approves a dedicated disposable DB.
3. Run full backend regression once from backend using the project interpreter: .\.venv\Scripts\python.exe -m pytest -q -ra --tb=short --no-showlocals. All integration tests must execute (zero skips); 108 tests is the current baseline, record actual count/timing/warnings. This includes M1 health, M2 config/provider/retry/errors, S1 database, S2 APIs/restart, S3/S4 persistence and real PostgreSQL contention. Run focused subsets only where new evidence is needed. Use injected fakes; no live provider calls. Run pip check and git diff --check / git status. Use command-specific approval for local PostgreSQL access if sandbox blocks it.
4. Review tracked files and ignore rules, placeholder examples, README/migration instructions, logs/error responses and isolation guard. Check tracked and relevant Git history for credential candidates without printing matching values (redacted file/commit references only; distinguish synthetic test values/placeholders; no real secrets to records). Verify sentinel privacy with safe local synthetic requests and injected faults; no real keys, messages, URLs or user data printed. Check missing/invalid DB, SQLSTATE-only error logging, actual status mappings, dev route absent outside development, bad/malformed chat/retry validation, provider error normalization and prompt scope. Assess dependency versions/integrity with existing tools; current advisory scan only if explicitly approved/available, otherwise report not checked. No installs or upgrades.
5. Report evidence, severity, confirmed vs unverified findings, exact commands/results and limitations, changed files (none expected), and AC1..AC12 coverage. Stop for ChatGPT review. No fixes during investigation. If genuine gaps exist, prepare a separate narrowly scoped proposed fix (anticipated README and env.example only, plus privacy fix/tests if confirmed), obtain approval, run targeted/full regression after changes, then separately approve source publication and PR if needed. If no code changes necessary, do not create an empty PR.

## 4. Proposed S5-B manual live end-to-end (Ayush, separate explicit authorization)

After regression/security findings addressed, use real Uvicorn with the existing Groq provider and isolated test DB; no main database migration. Provide one complete PowerShell/manual harness with expected checkpoints and guarded exact cleanup, as Ayush prefers.
- Read-only test DB preflight as above. Use process-local DATABASE_URL override pointing only to verified TEST_DATABASE_URL; keep backend/.env unchanged; do not display it or Groq key. Verify approved configured model openai/gpt-oss-120b, without credentials in logs. Bind 127.0.0.1 only; use production mode to prove dev endpoint disabled, not a deployment.
- Real HTTP create (201), metadata list (200), retrieve (200); send short synthetic non-private prompt (200, linked COMPLETED messages). Record only necessary non-sensitive output.
- Stop/start the server and confirm persisted UUIDs, contents/statuses, metadata. Control terminal failure safely using a temporary process-local empty GROQ_API_KEY override (configuration error HTTP 500, original user FAILED, no assistant; no external request). Restore normal configured key in a fresh process without modifying .env; retry existing failed ID (200, same ID and one linked assistant). Confirm retry of completed ID returns 409, no extra provider call. Stale-state/concurrency evidence is covered by isolated regression and S4 manual tests; no need for real lease waits or deliberate provider outage.
- Use only necessary live requests: two successful logical generation operations; existing bounded provider retries can result in additional attempts. Stop if provider quota/model is unavailable; no paid credits, quota stress or API key sharing. No guarantee of exactly-once external execution.
- Verify history and metadata after actual server restart, exact test-owned fixture cleanup after stopping server, zero app rows/revision unchanged. Never delete unknown data. Do not treat fake test as a live call or main DB migration. Any real provider failure that prevents completion remains an open manual gate.

## 5. Final acceptance mapping

| Criterion | Required evidence |
|---|---|
| AC1 DB configuration | S1 setup, S5 config/lazy DB checks, corrected local docs |
| AC2 separation | S1–S4 source review and regression |
| AC3 migration | S1 fresh test DB migration evidence, S5 current revision and correct migration instructions |
| AC4 conversation API/durability | S2 tests and actual restart; S5 live HTTP restart |
| AC5 message integrity | S1 schema, S2–S4 DB constraints and regression |
| AC6 API contract | S2–S4 tests, docs and S5 live API |
| AC7 persistence-first | S3 tests/review, S5 live success and controlled failure |
| AC8 retry/recovery | S4 real PG and manual evidence, S5 live retry |
| AC9 concurrency | S4 real PostgreSQL tests and S5 full regression |
| AC10 privacy/regression | S5 findings, normalized error/log sentinels, environment/ignore/credential review, resolved blockers |
| AC11 verification | Exact automated and manual evidence incl. actual PostgreSQL/Groq, cleanup and restart |
| AC12 scope | No auth, frontend, RAG/memory, agents, history-context, deletion, background workers or deployment |

Final gate: no unresolved blocking findings, evidence AC1–AC12 reviewed, Ayush explicitly accepts M3. Any fix-source commit, push or merge needs separate approval. Step 1 remains in progress; S5 is not started merely by this planning approval.

Record findings in records repo only (03_IMPLEMENTATION/implementation_reports/Chat4_Node1_M3S5_RegressionSecurityAndManualVerification_Report.md or a dedicated investigation record if findings require fixes). Do not publish secrets/raw logs. ChatGPT independently reviews; Ayush verifies and accepts. Proposed settings: Codex GPT-6.2 Sol High (or appropriate available equivalent) for investigation/security; ChatGPT GPT-6.2 Sol High for final review, medium for routine records/manual guidance. No additional spending.
