# M4-S1B — F4 installed database constraint inspection (completed evidence)

**Chat 5 / Node 1 | Instruction issued Day 5, 30 December 2026 IST; inspection evidence completed 31 December 2026 IST (Day 6).**  
**Status: read-only inspection PASS; F4 naming discrepancy confirmed. Await ChatGPT review and Ayush's separate approval of the rename-only source/migration task.** M1–M3 remain accepted and closed. No migration or implementation authorized by this report. This updates the existing [partial/HOLD report](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/c65f21de58e7c531eb9ab1ca0e6cf875fce43a73/03_IMPLEMENTATION/implementation_reports/Chat5_Node1_M4S1B_F4_ConstraintInspection_Report.md), not a new report.

## Authority and baseline

[Approved F4 inspection instruction and controlling S1A reconciliation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/0ea422bc4c35f15de2a2c11c88a1da5a8f0a971a/03_IMPLEMENTATION/prompts/Chat5_Node1_Instruction_M4S1B_F4_ConstraintInspection.md). Ayush subsequently explicitly authorized loading only TEST_DATABASE_URL from backend/.env without displaying it or using DATABASE_URL, then approved correcting the temporary read-only inspection guard to explicitly verify PostgreSQL 19 NOT NULL constraints without weakening checks, manually execute it and update this same report. Follow the approved M4 plan, S1A design and controlling reconciliation: one supported local backend process with two fixed workers (no age-based global fresh-claim budget); fail closed for new admission if worker cohort unavailable; known-key/no-op reconciliation remains available; uncertain Retry requires history reconciliation and never blind retransmission; S2/S3 consolidated stage organization, not execution approval. F4 naming alignment remains a separate checkpoint before additive queue schema.

**VERIFIED by Codex:** workspace `C:\Users\ayush\Desktop\personal_ai_second_engineering_brain`, origin `ayush22cp008/Personal-AI-second-Engineering-Brain`, local branch main, HEAD, origin/main and live GitHub main all at `d8901497ef5e81d40d0797dfe576e7af99d5ecc3`. Preflight and renewed final postflight porcelain status empty (including untracked), working/index diff --check exit 0, accepted tested tree `f1dd29c93648a9831299353681f6e4e4ab6359bc` comparison exit 0. No source drift. References are relative to [accepted immutable source](https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/tree/d8901497ef5e81d40d0797dfe576e7af99d5ecc3).

## Execution and attribution

1. Codex found TEST_DATABASE_URL absent from process environment and stopped before connection. After Ayush's targeted authorization, Codex parsed only the authorized entry in memory, no interpolation, validated driver postgresql+psycopg, localhost, port 5433, personal_ai_brain_test, personal_ai_app, no query parameters and password present. No credential output.
2. Codex's approved connection attempt failed with sanitized OperationalError, SQLSTATE None. Cause UNKNOWN; sandbox socket restriction plausible but not verified. Outside-sandbox approval unavailable in session. No live database identity/metadata acquired by Codex.
3. At Ayush's request Codex provided a guarded PowerShell/Python manual command. Ayush executed it locally and reported output verifying the identity and four F4 CHECKs, but an exact raw catalog guard omitted PostgreSQL 19 type n (NOT NULL) entries and correctly stopped before index/count inspection. Read-only rollback and closure PASS. Codex recorded the partial evidence and its own guard limitation in the preceding report version.
4. Ayush approved a temporary command correction only. Codex supplied a revised strict command: enforce exact column definitions including nullability/types/defaults, verify each expected NOT NULL column has exactly one validated type n constraint mapped by table/conkey/attribute and matching definition, preserve exact separate PK/FK/CHECK inventory and flags, F4 target collisions, index names/unique/primary/valid/ready and assistant reply predicate, exact zero counts, compare full before/after snapshots. Ayush manually executed it and supplied the complete terminal output; **all guards and pre/post comparison PASS**. The corrected inspection, not the application source or database, changed. Database evidence below is VERIFIED from Ayush-reported manual output, not independently reproduced by Codex. Connection used explicit read-only default option and psycopg read_only=True; actual transaction_read_only on before/after. SELECT/catalog and aggregate count queries only; no content read, writes, lock-for-update, or migration.

## Final actual preflight/postflight evidence

| Check | Observed |
|---|---|
| URL target guard | PASS |
| transaction_read_only | on |
| current_database() | personal_ai_brain_test |
| current_user | personal_ai_app |
| inet_server_port() | 5433 |
| server_version_num / server_version | 190000 / 19.0 |
| Public relations | alembic_version, conversations, messages; ordinary tables (r), exact schema guard passed |
| Alembic revision | 0001_initial |
| Exact column definitions guard | PASS |
| NOT NULL constraints | 10, exact column/definition/flags guard PASS |
| PK/FK/CHECK constraints | 9 (3 PK, 2 FK, 4 CHECK), guard PASS |
| F4 rename-target guard | PASS; zero collisions |
| Index inventory and validity | 7, all valid/ready, guard PASS |
| Assistant reply unique partial index | PASS |
| Conversation/message counts | (0, 0), both preflight and postflight |
| Empty test database guard | PASS |
| Full preflight/postflight snapshot match | PASS |
| F4 read-only inspection | PASS |
| Read-only transaction rolled back; connection closed | PASS / PASS |

Columns confirmed: alembic_version.version_num VARCHAR(32) NOT NULL; conversations.id UUID NOT NULL, created_at and updated_at TIMESTAMPTZ NOT NULL DEFAULT now(); messages.id and conversation_id UUID NOT NULL, role/status VARCHAR(16) NOT NULL, content TEXT NOT NULL, in_reply_to_message_id/generation_attempt_id UUID nullable, processing_started_at TIMESTAMPTZ nullable, created_at TIMESTAMPTZ NOT NULL DEFAULT now(). Matches accepted migration's application column definitions (0001 lines 20–84) and models.py:21–78. Alembic version table separately managed.

## F4 finding — four exact CHECK definitions verified

Source evidence: `backend/app/db/base.py:4–16` includes ck_<table>_<constraint_name>; `backend/app/db/models.py:81–94` ORM uses unprefixed names; `backend/alembic/versions/0001_initial_conversations_messages.py:60–73` already-prefixed check names; `backend/tests/conftest.py:77–84` explicitly expects doubled names when checking CHECK and FK constraints. Manual pg_get_constraintdef output confirms the naming discrepancy, not a failing CHECK definition.

| Installed name | Intended final name | Validated | Target collision |
|---|---|---|---|
| ck_messages_ck_messages_role | ck_messages_role | true | false |
| ck_messages_ck_messages_status | ck_messages_status | true | false |
| ck_messages_ck_messages_assistant_status | ck_messages_assistant_status | true | false |
| ck_messages_ck_messages_reply_association | ck_messages_reply_association | true | false |

Verbatim safe catalog definitions, all type c, validated true, deferrable false, deferred false:

- role: `CHECK (role::text = ANY (ARRAY['user'::character varying, 'assistant'::character varying]::text[]))`
- status: `CHECK (status::text = ANY (ARRAY['PENDING'::character varying, 'PROCESSING'::character varying, 'COMPLETED'::character varying, 'FAILED'::character varying]::text[]))`
- assistant_status: `CHECK (role::text <> 'assistant'::text OR status::text = 'COMPLETED'::text)`
- reply_association: `CHECK (role::text = 'assistant'::text AND in_reply_to_message_id IS NOT NULL OR role::text = 'user'::text AND in_reply_to_message_id IS NULL)`

All four match semantic rules in ORM/0001. Other constraints reported: alembic_version_pkc PRIMARY KEY (version_num), pk_conversations PRIMARY KEY (id), pk_messages PRIMARY KEY (id); fk_messages_conversation_id_conversations FOREIGN KEY (conversation_id) REFERENCES conversations(id), fk_messages_in_reply_to_message_id_messages FOREIGN KEY (in_reply_to_message_id) REFERENCES messages(id). All validated true, not deferrable/deferred.

### PostgreSQL 19 NOT NULL catalog — guard limitation resolved

First manual command stopped because its exact raw constraint-name set omitted type n. Existing ORM fixture scopes its names to reflected CHECK/FK (conftest.py:50–57), not the complete pg_constraint catalog. Corrected temporary command independently validated 10 type n entries (single attribute/conkey, exact expected NOT NULL columns, definition NOT NULL <column>, validated true, deferrable/deferred false); no unexpected type or duplicate entries. The incomplete messages entry in first pasted output is now fully verified as messages_id_not_null.

| Table | Exact NOT NULL constraint names |
|---|---|
| alembic_version | alembic_version_version_num_not_null |
| conversations | conversations_id_not_null; conversations_created_at_not_null; conversations_updated_at_not_null |
| messages | messages_id_not_null; messages_conversation_id_not_null; messages_role_not_null; messages_content_not_null; messages_status_not_null; messages_created_at_not_null |

Total 19 catalog constraints = 10 NOT NULL + 3 PK + 2 FK + 4 CHECK. No schema defect found beyond historical naming discrepancy. The NOT NULL constraints require no changes in F4.

### Actual index inventory

All seven are valid and ready; each btree key and uniqueness observed in supplied pg_get_indexdef output. Only assistant reply index partial. Compare 0001:37–42,86–104 and models.py:40–42,95–111; they match the accepted application indexes.

| Index | Table / key | Unique | Primary | Predicate |
|---|---|---|---|---|
| alembic_version_pkc | alembic_version (version_num) | true | true | none |
| ix_conversations_updated_at | conversations (updated_at) | false | false | none |
| pk_conversations | conversations (id) | true | true | none |
| ix_messages_conversation_created_at_id | messages (conversation_id, created_at, id) | false | false | none |
| ix_messages_status_processing_started_at | messages (status, processing_started_at) | false | false | none |
| pk_messages | messages (id) | true | true | none |
| uq_messages_assistant_in_reply_to | messages (in_reply_to_message_id) | true | false | ((role)::text = 'assistant'::text) |

Verb­atim assistant-index definition: `CREATE UNIQUE INDEX uq_messages_assistant_in_reply_to ON public.messages USING btree (in_reply_to_message_id) WHERE ((role)::text = 'assistant'::text)`. Guard checked uniqueness, valid/ready, association column and normalized exact predicate. Preserve this constraint/index and all other indexes.

## Proposed migration — not implementation or execution permission

Recommend smallest additive revision `0002_align_check_names` (down_revision `0001_initial`): verify exact installed definitions and target absence again at authorized execution preflight; rename only four CHECK constraints in place to final names above using literal finalized names (avoid convention re-prefixing). No drop/recreate, rewriting 0001, data changes, NOT NULL changes or index changes. Preserve definitions and validation flags. Update existing guard and revision/metadata tests to revised names/revision; check definition and actual schema invariants. Separate scoped source task, review and exact-target migration execution authorization required. Reverify isolated target, preflight and postflight schema/revision/counts, exact index preservation and no unknown rows; stop on mismatch. No main DB migration authorization implied.

## Postflight and disposition

Codex repeated read-only local and live GitHub source verification; both remained at accepted SHA, clean tree. Ayush's corrected command reported matching complete read-only pre/post snapshots, identity unchanged, revision 0001_initial, zero rows, rollback/connection closure PASS. No source edits, .env modification, database writes, migration, application test/build, dependency change, model call, main DB/PG16 access, source publication, or deployment performed. Main personal_ai_brain remains recorded unmigrated; actual live status not inspected. Historical 138 passed/0 skipped/1 warning not rerun. No remaining inspection blocker demonstrated; no independent live DB rerun by Codex. This is inspection evidence completion, not Ayush's formal acceptance or migration approval.

**STOP:** ChatGPT reviews the completed M4-S1B evidence; Ayush separately decides acceptance and authorizes scoped F4 rename-only source/migration design/implementation and any execution. No other records modified.