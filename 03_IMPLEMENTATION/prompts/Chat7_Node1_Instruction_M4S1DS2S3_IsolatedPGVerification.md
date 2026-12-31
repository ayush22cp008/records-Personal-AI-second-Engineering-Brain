# Chat 7 / Node 1 — M4-S1D/S2/S3 isolated PostgreSQL verification

**Status: prepared for ChatGPT review and Ayush's execution approval.** The Chat 7 approval covers this preparation. The exact-target live run remains gated. This instruction supersedes the proposed reuse of Procedures A and B only once approved for execution.

## Scope and checkpoint

Codex executes the existing patch. ChatGPT reviews the evidence. Ayush is the final authority. Work from source `main` at `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`. Before credential entry, match repo, branch, local HEAD, origin/main and live main, empty index, 24 modified and 10 untracked paths, and all 34 SHA-256 values against §5 of the [pinned Codex handoff](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/89f61cb293d004f6fe65b3c29d4335d27aea953a/01_BRAIN_HANDOFFS/Antigravity/Codex_Chat3_Node1_Day6_End_Handoff.md). Stop on unexplained drift. Preserve the patch throughout.

The only persistent target for the cutover and regression is **PostgreSQL 19, 127.0.0.1:5433, database personal_ai_brain_test, login personal_ai_app**. Ayush confirms the application, background workers, pytest runs and other test DB writers are quiesced. Keep that target exclusive to the approved work through postflight. Main DB, PG16, live Groq, broader privileges, deployment, source edits, commit/push/merge, and automatic repair are outside this instruction.

## 1. Read-only gate

Use local PG19 `psql` with `-X -W -v ON_ERROR_STOP=1 -h 127.0.0.1 -p 5433 -U personal_ai_app -d personal_ai_brain_test`. Use a clean child environment, with ambient connection/service overrides and credential files excluded. Set startup `PGCONNECT_TIMEOUT=5` and `PGOPTIONS=-c default_transaction_read_only=on -c search_path=pg_catalog -c lock_timeout=1000 -c statement_timeout=3000`. Bound the whole invocation, including credential entry. Enter the DB password only at the hidden local prompt. Use a single `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` transaction and finish with `ROLLBACK`.

First verify the actual database, session and current role, server address and port, PG19 version, read-only status, effective search path and absence of competing sessions on this database. Verify the first read returns the expected single row before reading any application relation. Use the catalog reads in `backend/tests/schema_guard.py::_verify` and the pinned baseline in `0003_generation_queue.py` as the exact inventory. Read identity, ordinary public relations, columns/defaults, revision, constraints (including validation and deferral), index keys/predicates/readiness, and row counts. Qualify application relations and catalog functions. Under the catalog-only path, compare FK target schema, relation and ordered key columns by catalog identity (`confrelid`, `conkey`, `confkey`, joined through `pg_class`, `pg_namespace`, `pg_attribute`), including match, action, validation and deferral flags. This avoids relying on search-path-dependent FK text. Keep the other definition comparisons exact. Stop on any unaccounted spelling or catalog difference.

Before row reads, confirm expected tables are ordinary application heap tables without row security, unexpected triggers, rules or policies. For the later Alembic/pytest phases that need public resolution, use this same catalog-only transaction to rule out user-defined functions, operators and types in the effective application path, unexpected namespace exposure and unauthorized schema creation grants. Review that both clients use the same locked-down path and that no concurrent DDL can enter it. If these conditions cannot be verified, stop. Do not reuse the held verifier or remove its hold.

Continue only for the exact empty `0002_align_check_names` baseline and no name collisions with 0003. If strict 0003 is already present, stop and report current evidence without rerunning the upgrade or attributing its provenance. Any other revision, nonzero row count, wrong target, competing session, timeout or uncertainty also stops the package.

## 2. One conditional upgrade

After §1 passes, use the existing backend venv in ordinary PowerShell from `backend`. Review that `alembic.ini` has no static URL override. In a clean scoped child process, disable dotenv loading, scrub inherited provider/DB settings, and verify that the installed dotenv version honors the disable switch before proceeding. Supply only a credential-safe, correctly encoded process-local `DATABASE_URL` for the exact target with the `postgresql+psycopg` driver. Set a synthetic Groq key and keep the provider offline. Use explicit connect, lock and statement timeouts and a finite process deadline. Do not expose the URL or password through command-line arguments, terminal history, tracebacks or records. Confirm Alembic resolves that exact target and the same verified application path before writing.

Execute once from `backend`:

```powershell
.\.venv\Scripts\python.exe -m alembic upgrade 0003_generation_queue
```

Continue only after successful exit and an independent read-only postflight with the §1 guardrails confirms exact `0003_generation_queue` schema, valid constraints and indexes, and zero rows. A failed or indeterminate result ends the attempt. Report the failed checkpoint and sanitized diagnostics.

## 3. One consolidated backend regression

In the same verified environment use explicit `TEST_DATABASE_URL` for that target, without URL query parameters as required by `tests/conftest.py`. Clear the migration URL, keep dotenv disabled, scrub real provider credentials and verify the test paths use fake or mocked providers. Preserve local in-process HTTP testing and restrict network access to the approved isolated PostgreSQL endpoint and loopback required by the tests. Review session startup options for the fixture and worker connections so they retain the verified path and bounds. Keep pytest serial because the fixture expects zero rows when it starts.

```powershell
.\.venv\Scripts\python.exe -m pytest -q -x tests
```

Use the existing strict schema and owned-ID cleanup checks. After success, independently confirm exact 0003, zero application rows, worker quiescence, unchanged source checkpoint and no staged changes. On failure, stop and capture the failing test and sanitized evidence. Do not issue a cleanup command against unknown rows or rerun automatically.

## 4. Acceptance evidence and report

Send one report with source identity, preflight outcome, migration exit and exact postflight, pytest collected/passed/failed/skipped counts and warnings, and final schema, row counts and worker state. The 210 historical offline passes and 96 expected real PG cases are reference points. Acceptance relies on the actual current-patch results, including real concurrency, ordering, restart/retry and fencing, HTTP/error privacy, and zero required skips. Summarize evidence against AC1–AC5 in the [approved M4 plan](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/main/03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md).

AC1 additionally needs a fresh migration chain, a 0001-origin upgrade with synthetic legacy rows preserving IDs/content/replies, and fail-closed handling of unresolved legacy rows with rollback evidence. The empty shared test target cannot prove these. Include them in the same review package if separately approved exact disposable targets are available. Otherwise record the specific evidence as pending and keep S1D/S2/S3 open. Do not create, repurpose or drop a database under this instruction.

For review before a live run, pin the short read-only SQL batches, exact scoped environment and timeout settings, and provider isolation mechanism. Use the pinned source inventory to prepare these offline. Once approved, a strict 0002 preflight authorizes proceeding through §§2–3 under this single scoped approval. A material mismatch returns to Ayush for a decision.


