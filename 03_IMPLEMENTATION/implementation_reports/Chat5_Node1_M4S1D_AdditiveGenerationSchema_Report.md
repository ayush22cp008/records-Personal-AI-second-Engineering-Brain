# M4-S1D — Additive generation schema source preparation report

**Chat 5 / Node 1 / Day 6 / 31 December 2026 IST | Codex**  
**Status: PASS for scoped local preparation/offline verification only; pending ChatGPT review.** Not migrated, not operational, not published in source repo. M4-S1 remains open; S2/S3 and migration require separate authorization.

## Authority and baseline

[Approved S1D instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/a6c5314b19870356134125868ac741400a6dd19d/03_IMPLEMENTATION/prompts/Chat5_Node1_Instruction_M4S1D_AdditiveGenerationSchema.md); [closed F4 checkpoint](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/b4932acac9b60bbeaea87b0b547263661a018224/03_IMPLEMENTATION/implementation_reports/Chat5_Node1_M4S1C_F4_Closure.md); [S1A section 2](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/deaac05a4c70f53a96f8a04cfc0561d1259520ea/03_IMPLEMENTATION/implementation_reports/Chat5_Node1_M4S1A_BackendAndDatabaseDesign_Report.md), final S1B reconciliation, M4 plan/AC1–AC7, General Project Setup and current authoritative controls read. M1–M3 and F4 source checkpoint closed; Ayush final authority, ChatGPT planning/review, Codex primary implementation, Antigravity backup.

**VERIFIED:** Correct source root C:\Users\ayush\Desktop\personal_ai_second_engineering_brain, origin ayush22cp008/Personal-AI-second-Engineering-Brain, local main HEAD/origin/main and live GitHub main all `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`, clean tracked/staged/untracked status at start, whitespace checks pass, accepted tested head `a9d14ebf6d14a03983248556e3799922997c305f` tree diff exit 0. Actual models/base, 0001/0002, Alembic env, strict guard, enum/test/docs inspected. Historical accepted user-manual PG19 test DB evidence at 0002_align_check_names, 170 passed/0 failed/0 skipped/1 warning, zero app rows, is not a new run.

## Prepared additive schema

Sole new revision `0003_generation_queue`, down_revision `0002_align_check_names`. Immutable 0001 and 0002 unchanged. Existing tables, identifiers, text, timestamps, audit fields, foreign keys, status values and indexes unchanged. Literal schema-qualified ALTER TABLE / CREATE INDEX statements avoid F4 double-prefix expansion; ORM uses unprefixed CHECK logical names with existing convention. No separate work/status table or row backfill.

| Field | Type, default, nullability |
|---|---|
| conversations.last_generation_sequence | BIGINT NOT NULL DEFAULT 0 |
| messages.idempotency_key | UUID NULL, ordinary UNIQUE; globally unique non-null; multiple NULL allowed |
| messages.generation_sequence | BIGINT NULL |
| messages.generation_admitted_at | TIMESTAMPTZ NULL |
| messages.failure_code | VARCHAR(32) NULL |
| messages.failure_retryable | BOOLEAN NULL |

**Checks:** literal expressions in revision and ORM compared offline; summary of exact logic:

- `ck_conversations_last_generation_sequence`: counter >= 0.
- `ck_messages_generation_admission`: (sequence NULL AND admitted_at NULL) OR (sequence IS NOT NULL AND sequence > 0 AND admitted_at IS NOT NULL AND isfinite(admitted_at)); AND user PENDING/PROCESSING requires sequence IS NOT NULL; AND assistant requires all five new fields null; AND key nonnull requires user with nonnull sequence. Nonnullable existing role/status are prerequisites. Legacy terminal may keep null new fields; keyless legacy FAILED may later be admitted. New Send key requirement is API-level later.
- `ck_messages_active_fields`: PENDING requires token/time both NULL; PROCESSING requires both NULL (explicit recovery reservation) OR both nonnull and isfinite(processing_started_at). Other statuses unrestricted by this check to preserve terminal audit. No auto-recovery for expired token-bearing PROCESSING.
- `ck_messages_failure_metadata`: failure code/retryable both NULL OR user FAILED with nonnull code in the frozen enum and nonnull boolean; AND user FAILED with nonnull sequence requires both fields nonnull. Enum exactly CONFIGURATION_ERROR, AUTH_ERROR, INVALID_REQUEST, RATE_LIMITED, TIMEOUT, TRANSIENT_FAILURE, EMPTY_OUTPUT, TRUNCATED_OUTPUT, PROVIDER_ERROR. Compared with runtime enum offline; migration has no mutable imports. Explicit positive branches avoid CHECK UNKNOWN accepting half-null invalid combinations.

| Addition | Exact key and predicate |
|---|---|
| uq_messages_idempotency_key | UNIQUE constraint (idempotency_key), default NULLS DISTINCT |
| uq_messages_generation_sequence | UNIQUE index (conversation_id, generation_sequence) WHERE generation_sequence IS NOT NULL |
| uq_messages_conversation_processing | UNIQUE index (conversation_id) WHERE role = 'user' AND status = 'PROCESSING'; reserved head included |
| ix_messages_generation_head | nonunique index (conversation_id, generation_sequence) WHERE role = 'user' AND status IN ('PENDING', 'PROCESSING') |

Preserve uq_messages_assistant_in_reply_to, all original PK/FK/check/indexes. No uniqueness on text. Counter allocation/overflow/monotonicity, cap of five PENDING including idle head, admission/ownership/fencing, fair dispatch and explicit Retry remain application-level S2/S3 rules, not enforced by schema alone. Final S1A reconciliation controlling: one supported local backend with two fixed workers, no age-based global fresh-claim budget, unavailable-worker admission guard, uncertain Retry reconcile before new user-selected retry. No worker/API work in S1D.

## Migration preconditions and safety

Revision is self-contained: frozen exact accepted 0002 catalog definitions and queries, no imports from application or tests. Reject offline SQL mode; query PostgreSQL major 19, acquire transaction-scoped ACCESS EXCLUSIVE lock on public.alembic_version/conversations/messages to exclude concurrent writes/schema changes, then require exact 0002 public table inventory (3), columns including types/defaults/nullability (13), one revision 0002, all 19 constraints (10 matched validated NOT NULL, 3 PK, 2 FK, 4 CHECK) with definitions/flags, seven exact valid/ready indexes including assistant partial predicate. Reject extra columns/constraints/indexes; explicitly query public pg_class for collisions with four new index/relation names. Finally require SELECT EXISTS on legacy PENDING/PROCESSING = false, before any schema-changing DDL. Any mismatch raises, no repair. No DML, no stamp or destructive backfill. Outer reviewed Alembic transaction retains transactional DDL; bounded waiting (5s/30s recommended by prior execution runbook) and exact target identity belong to later approved isolated runner. Existing terminal rows (including assistant and keyless legacy FAILED), IDs, content, replies, statuses, timestamps and audit remain unchanged by intended DDL; new message fields NULL, conversation counters 0. A live rollback/legacy fixture proof is pending. Downgrade always raises before bind/DDL because dropping admission/failure/key state could discard durable data; separate reviewed recovery required. Offline SQL emission likewise intentionally not supported. No live migration or downgrade.

## Isolated schema guard and docs

Retained strict 0002 read-only empty schema verifier `verify_0002_schema`; original F4 fake rejection and snapshot expectations retained. Prepared `verify_isolated_schema` expects 0003 (3 tables, 19 columns, 25 constraints: 11 NOT NULL, 3 PK, 2 FK, 8 CHECK, 1 unique; 11 indexes with exact validity/readiness, key order and partial predicates), exact type/default/nullability, validated/nondeferrable flags including NOT NULL single-column association, exact revision, zero app rows. Existing conftest unchanged: preconnection explicit test URL, target/driver/host/role/port/no query guard, read-only transaction, actual identity/PG19 check, no DATABASE_URL fallback, owned-ID cleanup. **New PG19 catalog deparser spellings are exact anticipated literals, not observed from a 0003 catalog.** Strict mismatch fails closed; review actual catalog at authorized cutover, report any spelling mismatch before a separate review/correction rather than weaken comparisons. README and .env.example mark 0003 prepared-only; removed previous runnable fresh-chain and regression instructions from partial source and explicitly warn no runtime/migration/mixed writers until coherent cutover. Old M3 send cannot populate new admission fields; even old 0002 runtime against new ORM source is not a supported checkpoint.

## Actual offline verification

**VERIFIED:** From backend, command `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` (process-local), ` .venv/Scripts/python.exe -B -m pytest -q -p no:cacheprovider tests/test_f4_constraint_alignment.py tests/test_generation_schema.py ` — first 91 passed, final **95 passed in 0.50s**, 0 failed/skipped/warnings, exit 0. Only these two safe modules; no app.main import, runtime, provider or database connection. Static PostgreSQL dialect DDL compile, exact ORM/check/index expression/name/predicate agreement, normal unique NULL semantics, type/default/nullability, enum equality, sole 0003 head 0001 -> 0002 -> 0003. Fake migration verifies frozen 0002 snapshot, lock before DDL, only 10 additive statements, no DML, mismatch rejection before DDL (wrong version, tables, column collision, revision, constraint/flags, NOT NULL, indexes, relation collision, legacy unresolved), offline and downgrade reject. Fake 0003 guard positive and rejection tests. Limited offline SQL boolean interpreter evaluates actual literal expressions using three-valued logic, including illegal half-null active/admission/failure, invalid admission/timestamps/assistant fields, FAILED with sequence requiring metadata, allowed reserved head, allowed legacy terminal/audit/keyless case. Simulated global nonnull key collisions across conversations, multiple NULLs, distinct keys, per-conversation sequence and one PROCESSING/reserved slot, head predicate. These are logic/DDL/fake checks, not real PostgreSQL insert, index, lock, transaction or race evidence. Fake positive catalog generated from expected constants, not independent DB oracle.

All six modified tracked + two untracked files passed UTF-8, final newline/trailing whitespace checks; six Python files passed AST/compile without bytecode. git diff --check/cached --check pass; ordinary LF->CRLF warnings only. Protected 0001/0002, base, Alembic env, conftest, LLM/API/services/repositories/app.main/frontend unchanged by diff exit 0. No new confirmed blocker; actual deparser compatibility and real DB behavior remain pending.

## Exact local patch and fingerprints

Tracked diff 6 files, 169 insertions/80 deletions; two new files 266 and 419 lines respectively. SHA256 of exact working-copy bytes:

```
310ce3261ead8333c06a18b1439abf2fc6f96b5ec82c1549be29dbc82787d667 README.md
adba59d24d9e950487da85e682865cb0fa9b7ca4e7bbdefbfe9e26f64ce68c13 backend/.env.example
7a401eeac2763d4d7591716fdb6ff89f5ccd3c017a8fa210bf8b9eac8e908795 backend/app/db/models.py
65fb2c0eee7f2e490c7662724ee48f2d08400d65909777998b77970a48cdfec3 backend/tests/schema_guard.py
f5fa56d8ef59cb2bcfb38b40563828b7472001138cdcc4fe3da23481a40ff810 backend/tests/test_db_foundation.py
7497f030d8fd00819cd907a567b9d22dfca9509986d777181c3710afc2fcc708 backend/tests/test_f4_constraint_alignment.py
bb901c51093e01b4445330ea39b24c14c5c108dbed300700bc3ed0271e781a81 backend/alembic/versions/0003_generation_queue.py
a8a06e5233af958ce80e215b941647d3f3c8832446a6ca268e5d20d9d84020f9 backend/tests/test_generation_schema.py
```

```
 M README.md
 M backend/.env.example
 M backend/app/db/models.py
 M backend/tests/schema_guard.py
 M backend/tests/test_db_foundation.py
 M backend/tests/test_f4_constraint_alignment.py
?? backend/alembic/versions/0003_generation_queue.py
?? backend/tests/test_generation_schema.py
```

HEAD/origin/main/live main all 59360390e4dcdbe8559b9c7afa7fb4d52cf3be88. No staging/commit/branch/push/PR. No source publication. No .env access, connection, migration, model call, install, runtime, dependency change or further implementation.

## Proposed coherent cutover (NOT RUN)

1. Review S1D exact patch and fingerprints; Ayush separately authorizes consolidated S2/S3 source implementation atop these local changes, with reviewed transactional idempotency, one authoritative per-conversation owner, tail/stale recovery, fixed two worker lifecycle/availability, safe asynchronous 202/history/retry and fake provider tests. Preserve M3 semantics except approved changes. Do not publish 0003 separately or run old writers/0003-only guard on live 0002. Maintain F4 as usable remote checkpoint. Run only safe offline tests until coherent source review.
2. Separately approve exact test target migration and controlled verification. Quiesce all old/new writers and test sessions. Use explicit TEST_DATABASE_URL only; validate exact driver/loopback/5433/test DB/role/no query before connection. Read-only actual identity, major version 19, 0002 revision/schema/zero app rows (strict previous guard), all new names absent; verify unresolved count 0, snapshot constraint OIDs/index definitions and column/row metadata, rollback/close. No main/PG16, no blind retry or repair. Bound migration connection lock and statement timeouts and verify actual settings; explicit Alembic test URL, only 0003 target, precondition recheck within transaction. Independently confirm postflight expected exact additions, preserved old constraints/indexes/OIDs/definitions and columns, 0003 revision, zero app rows; rollback/close. Strict 0003 guard exact deparse mismatch stops for review, no normalization or guessed repair.
3. With separately approved integration tests on aligned isolated 0003, prove valid PENDING, owned PROCESSING, reserved PROCESSING, COMPLETED, admitted FAILED with every normalized code/boolean, legacy terminal/keyless retry, assistant nulls, default counter; reject zero/negative sequence, negative counter, sequence/time and token/time half-null, infinite timestamps, assigned FAILED missing metadata, invalid enum, non-FAILED or assistant leakage, idempotency key without admission. Verify global key collision across conversations/independent sessions, multiple NULL keys, distinct keys same content, same nonnull ticket within conversation rejected, same ticket other conversation allowed, one PROCESSING including reserved head and head index predicate. Use independent sessions and controlled barriers for uniqueness/lock/fencing races. Verify atomic rollback and no partial DDL in separately approved disposable legacy 0002 fixture: terminal rows with content/status/reply/IDs/timestamps/audit preserved; seed PENDING and PROCESSING separately and confirm 0003 preflight refusal, revision/schema/rows unchanged. Such fixture/fresh-chain verification needs its own approval; no destructive downgrade or main DB. Run coherent full fake-provider regression with guarded owned-ID cleanup; require zero skips/failures and final exact empty postflight. F9/F10, main migration and any live provider call remain separate.
4. Only after review/acceptance of coherent backend and real test evidence, separately authorize source publication/checkpoint; no incomplete 202 route or schema-only publication. Then frontend work at next approved milestone stage.

**INFERRED:** additive DDL should preserve terminal data and enforce the row/uniqueness rules on PG19; actual write/rollback/concurrency evidence unavailable. **UNKNOWN:** live 0003 deparser/default spelling, real catalog and DDL/locking/rollback behavior, legacy fixture, real independent-session race, coherent backend/worker behavior and full regression. Main personal_ai_brain remains recorded unmigrated/not accessed, PG16 untouched. Stop for ChatGPT review/Ayush's separate coherent S2/S3 and actual migration approvals; no M4 acceptance or S1 closure implied.
