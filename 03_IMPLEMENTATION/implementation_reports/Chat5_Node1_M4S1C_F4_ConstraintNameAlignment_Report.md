# M4-S1C — F4 CHECK constraint name alignment: implementation report

**Chat 5 / Node 1 / Day 6 / 31 December 2026 IST**  
**Execution agent:** Codex (primary implementation); ChatGPT leads planning/review; Ayush is final authority.  
**Status:** Local preparation and offline verification completed; awaiting ChatGPT review and Ayush's separate exact-target migration authorization. **Not applied to a database, not accepted, not published to the source repository.**

## 1. Authority and evidence

- Approved [M4-S1C instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/94a730305ecd7f2dc4282ac07429acc230a31c9c/03_IMPLEMENTATION/prompts/Chat5_Node1_Instruction_M4S1C_F4_ConstraintNameAlignment.md).
- Accepted [M4-S1B F4 inspection](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/d09965d05076e97af9a3d098cb83cd3babcf1811/03_IMPLEMENTATION/implementation_reports/Chat5_Node1_M4S1B_F4_ConstraintInspection_Report.md).
- M1–M3 remain accepted and closed; M4-S1A reconciliation and M4 acceptance criteria remain controlling. STEP1-027 submission idempotency and STEP1-028 per-conversation sequencing remain prerequisites to the send UI. Neither prerequisite is implemented by this F4 preparation.

**VERIFIED (records/manual evidence, not a new agent DB connection):** Ayush supplied the completed PostgreSQL 19.0 read-only F4 inspection: localhost:5433, database personal_ai_brain_test, role personal_ai_app, read-only on, revision 0001_initial, three public tables, 13 columns, 19 catalog constraints (10 NOT NULL, 3 PK, 2 FK, 4 CHECK), 7 valid/ready indexes, zero conversations and messages, no four target-name collisions, matching preflight/postflight, rollback and connection closure. The earlier inventory stop was addressed with an explicitly verified PostgreSQL 19 NOT NULL inventory; do not treat those constraints as unexpected CHECK/FK drift. No independent agent DB execution occurred in S1C.

## 2. Verified source baseline

- Repository root: C:\Users\ayush\Desktop\personal_ai_second_engineering_brain.
- Origin: ayush22cp008/Personal-AI-second-Engineering-Brain; local branch main.
- Local HEAD, origin/main and live GitHub main: `d8901497ef5e81d40d0797dfe576e7af99d5ecc3` before changes; the same HEAD/origin/main and live GitHub main were verified at completion.
- Accepted tested source head `f1dd29c93648a9831299353681f6e4e4ab6359bc` has no tree delta versus baseline (git diff exit 0). Starting tracked/staged/untracked status clean; tracked and staged whitespace checks passed.
- Inspected actual base/model naming convention, applied 0001 revision, Alembic configuration and environment, isolated fixture, metadata/revision tests, README and example environment file. ORM already has the four intended single-prefix names. No model, convention, applied 0001 or Alembic env/config edit was necessary.

## 3. Exact local patch

| File | State | Purpose |
|---|---|---|
| backend/alembic/versions/0002_align_check_names.py | New | Additive transactional rename-only revision, with guarded reverse mapping |
| backend/tests/schema_guard.py | New | Exact PostgreSQL 19 catalog/identity/revision/empty-row verification |
| backend/tests/test_f4_constraint_alignment.py | New | Wholly fake migration and schema-guard tests; static revision/ORM verification |
| backend/tests/conftest.py | Modified | Delegate read-only schema verification to the precise guard; retain URL and cleanup isolation |
| backend/tests/test_db_foundation.py | Modified | Exact CHECK name set and 0001 -> 0002 revision linkage expectation |
| README.md | Modified | Expected head/catalog guidance, separate fresh/upgrade/regression approval, explicit test Alembic URL and target |
| backend/.env.example | Modified | Expected head comment only (no credential or actual environment change) |

Tracked diff: 4 files, 14 insertions, 61 deletions. Three new untracked files: 110, 182 and 232 lines respectively (524 total). Four modified tracked and three new untracked files; no staging. No other changed files. Whitespace check passed for tracked/staged files and separate newline/trailing-whitespace checks covered all seven files, including untracked additions. Git emitted ordinary LF-to-CRLF working-copy warnings for the two modified Python files; no whitespace errors. Applied 0001, models, base convention and Alembic environment verified unchanged.

### Revision and safeguards

`0002_align_check_names` has `down_revision = "0001_initial"`; it is the sole head. Only the following in-place, schema-qualified CHECK names are changed:

| Existing name | Final name |
|---|---|
| ck_messages_ck_messages_role | ck_messages_role |
| ck_messages_ck_messages_status | ck_messages_status |
| ck_messages_ck_messages_assistant_status | ck_messages_assistant_status |
| ck_messages_ck_messages_reply_association | ck_messages_reply_association |

The four frozen PostgreSQL 19 catalog definitions match the manual evidence: allowed user/assistant roles; allowed PENDING/PROCESSING/COMPLETED/FAILED states; assistant requires COMPLETED; assistant requires reply association and user requires no association. All must be validated, nondeferrable, not initially deferred. Future ORM edits cannot change the frozen migration expectations.

The online revision requires a transactional catalog connection. It takes a transaction-scoped ACCESS EXCLUSIVE lock on public.messages, snapshots its complete constraint inventory (including OIDs), rejects duplicate names, checks the exact four expected CHECK names, verifies all four definitions/types/flags and all four target names absent before any rename. Uses literal ALTER TABLE public.messages RENAME CONSTRAINT with quoted frozen identifiers, never drop/create or naming convention expansion. Postcondition requires the complete constraint snapshot to equal the original with only the four names changed (same OIDs, definitions, flags and unrelated constraints). A mismatch raises to fail the enclosing transactional migration; no silent skip/repair. Downgrade uses the same mechanism with inverse mapping. No actual downgrade or upgrade was executed. Offline Alembic SQL generation intentionally fails closed because it cannot check a live catalog; tested via a fake offline context.

The revision does not contain a database URL or credentials. Target database identity, existing Alembic revision and absence of test data must be verified separately by the execution runbook. The fixture uses only explicit TEST_DATABASE_URL (process or local .env entry), validates driver, loopback host, port 5433, test database, role and no URL query before engine creation, sets transaction read-only and checks actual identity and PostgreSQL major 19. It requires exactly the three public tables, 13 columns with name/type/nullability/default, revision 0002, all nine expected PK/FK/CHECK constraints by table/type/definition and flags, all ten expected NOT NULL entries each matched to its own single column and flags, all seven ready/valid indexes with exact unique/primary status, index definitions and assistant partial predicate, and zero app rows. Drift short-circuits before app counts except the counts guard itself. Test-owned ID cleanup and connection disposal are preserved. No fallback to DATABASE_URL. README's separately gated fresh-chain command now sets an explicit Alembic URL with percent escaping and targets 0002; it is not a command to migrate the existing 0001 test database.

## 4. Actual offline verification

**VERIFIED:** `backend/.venv/Scripts/python.exe -B -m pytest -q -p no:cacheprovider tests/test_f4_constraint_alignment.py` executed from backend with PYTEST_DISABLE_PLUGIN_AUTOLOAD=1. **32 passed in 0.48s**, exit 0, no skips. No runtime application import/startup, connection, .env load, real database operation or provider call; fake catalog and fake SELECT connection only.

- Fake upgrade: four exact literal renames in order, preserving all simulated constraint identities and attributes; inverse mapping restores fake rows exactly. No actual downgrade.
- Precondition failures before any fake rename: missing name, wrong type, definition, validation or deferrability/deferred flag, target collision, extra CHECK, duplicate inventory. Fake postcondition failure raises; offline context fails before requesting a bind.
- Exact schema mock passes; rejects identity/read-only/version drift, extra table, missing column, old revision, NOT NULL absence/duplicate/wrong column/definition/cardinality/unvalidated, old CHECK name or altered definition, wrong or invalid assistant index/predicate, nonempty app row counts. Fake guard's successful fixture derives from expected constants; it verifies guard logic, not a second independent PostgreSQL catalog oracle.
- ScriptDirectory chain and actual ORM CHECK name set verified without running Alembic env.py.
- Python syntax via AST parse and compile-without-writing: all five changed Python files passed. All seven changed files newline/trailing-whitespace checks passed; git diff --check, git diff --cached --check passed; exact scope and unchanged 0001/model/base/env verified.

**INFERRED:** Based on PostgreSQL's in-place rename operation and guarded transactional code, the intended catalog delta is four names only; this is not live proof. The fake postcondition failure proves an exception is raised, not that real PostgreSQL rollback has been observed.

**UNKNOWN / pending:** Actual online 0001 -> 0002 upgrade, actual PG19 deparser/catalog compatibility of new queries, transaction lock/rollback behavior, integration fixture against the aligned schema, full regression and absence of skips, fresh chain and downgrade compatibility. Existing reported M3 138 passed / 0 skipped / 1 warning is historical, not this run. No full suite, application runtime, install, migration or live generation now. No new confirmed blocker or baseline drift. The database remains recorded at 0001 on the strength of the prior manual inspection and no S1C DB access; its current live state was not independently rechecked. Main personal_ai_brain remains recorded unmigrated; PostgreSQL 16 untouched.

## 5. Proposed standalone execution runbook — NOT RUN; approval required

This is a plan for the separate exact-target migration gate, not authorization or an executed command. Ayush must approve only `0001_initial -> 0002_align_check_names` on the isolated existing test database; do not reuse the README fresh-chain command. ChatGPT reviews the local patch first. A full database-backed regression additionally requires explicit approval.

1. Confirm reviewed local source SHA/patch and approved files remain exactly in scope; single revision head 0002, 0001 unchanged, no other migrations; stop all app/test processes using the test database to avoid concurrent workloads. No main database, PG16 or remote DB access. If local sandbox prevents connection, ask for approved manual execution, not a protection bypass.
2. Load only TEST_DATABASE_URL from the approved explicit test entry (local backend/.env for the manual path, or separately authorized explicit process value); no fallback, no URL output, no .env modification. Reject absent/ambiguous value. Parse with SQLAlchemy make_url before connecting. Require driver postgresql+psycopg, localhost or 127.0.0.1, port 5433, database personal_ai_brain_test, username personal_ai_app, no query parameters. Reject any URL override or malformed value. Never use DATABASE_URL.
3. Independent, read-only connection preflight: require transaction_read_only on, current_database personal_ai_brain_test, current_user personal_ai_app, inet_server_port 5433 and PostgreSQL 19 (observed 19.0/190000). Require exactly the public tables alembic_version, conversations, messages; all 13 exact columns/definitions; one revision row 0001_initial; exact inspected 19 constraints including all 10 single-column validated NOT NULLs, exact 3 PK, 2 FK and 4 old CHECK names with definitions and flags, every target name absent across messages constraints, exact 7 valid/ready indexes with assistant unique partial predicate, zero conversation and message rows. Capture structured snapshot (including constraint OIDs where practical) for comparison; rollback and close. Stop on ANY mismatch, connection or guard error; no automatic remediation. Use the completed S1B evidence as exact expected catalog. Quiescent DB is required; in-revision lock and catalog recheck guard the four renames.
4. Only after successful preflight and explicit authorization: create Alembic Config from the reviewed backend/alembic.ini; reject a pre-existing sqlalchemy.url override; explicitly set sqlalchemy.url to the same verified test URL (escape percent as %% for Config interpolation). This makes reviewed env.py use the explicit URL, not load_settings fallback. Invoke `command.upgrade(config, "0002_align_check_names")` only, not generic head or a downgrade. Preserve normal transaction behavior; no command logging of secrets or raw exception with credentials. Stop on failure, close resources and report; do not retry blindly, stamp, repair, reset, or migrate another database.
5. Independent read-only postflight with the very same identity/revision/catalog/row-count guards as preflight, now expect a single 0002_align_check_names revision. Exact delta: four specified old names absent and four target names present; same associated OIDs, definitions and flags, 19 constraints (10 n/3 p/2 f/4 c), same 7 ready/valid indexes with exact definitions/predicate, all 13 unchanged columns, same three tables and zero rows. No other differences. Rollback read-only inspection and close; if any mismatch, report and stop; no downgrade.
6. Only after separate regression approval and successful postflight, run the guarded backend suite against only the confirmed TEST_DATABASE_URL and fake model providers (`python -m pytest -q -ra --tb=short --no-showlocals` using existing backend virtual environment, plus pip check if approved). Require all tests pass, zero skips, report counts/warnings; preserve exact owned-fixture cleanup. Repeat read-only postflight and confirm zero application rows. Never run live model calls. Fresh-chain test and actual downgrade each require a distinct approval and suitable separately approved isolated target. Main remains excluded.
7. Publish evidence to records for ChatGPT review and Ayush's acceptance. No source staging, commit, push, PR, or merge until separately approved.

## 6. Final local Git status

```
 M README.md
 M backend/.env.example
 M backend/tests/conftest.py
 M backend/tests/test_db_foundation.py
?? backend/alembic/versions/0002_align_check_names.py
?? backend/tests/schema_guard.py
?? backend/tests/test_f4_constraint_alignment.py
```

HEAD and origin/main: d8901497ef5e81d40d0797dfe576e7af99d5ecc3; live GitHub main same. No source changes staged or published. No credentials/.env access, no database connection or mutation, no model calls, no dependency change, no source commit/PR/deployment. Only this records report is being published.

**Stop:** Await ChatGPT's review and Ayush's exact-target migration authorization. Do not start 0003, M4-S2/S3, frontend/send UI, or access main DB. F4 not applied; M4-S1C not accepted; M4 not implemented.
