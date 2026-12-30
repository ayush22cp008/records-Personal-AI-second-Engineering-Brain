# M4-S1B — F4 installed database constraint inspection (partial evidence / HOLD)

**Chat 5 / Node 1 | Instruction issued Day 5, 30 December 2026 IST; partial evidence recorded 31 December 2026 IST (Day 6).**  
**Status: HOLD — F4 naming discrepancy verified, full read-only inspection not yet complete.** This report is published at Ayush's direction for ChatGPT review/decision. M1–M3 remain accepted and closed. No migration or implementation authorized by this report.

## Authority and baseline

[Approved F4 inspection instruction and controlling S1A reconciliation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/0ea422bc4c35f15de2a2c11c88a1da5a8f0a971a/03_IMPLEMENTATION/prompts/Chat5_Node1_Instruction_M4S1B_F4_ConstraintInspection.md). Follow the approved M4 plan, S1A design and the reconciliation in this instruction: single local backend process with two fixed workers (no age-based global fresh-claim budget); fail closed for new admission if worker cohort unavailable; known-key/no-op reconciliation remains available; uncertain Retry requires history reconciliation and never blind retransmission; S2/S3 consolidated as stage organization, not authorization. F4 naming alignment a separate checkpoint before additive queue schema.

**VERIFIED by Codex:** workspace `C:\Users\ayush\Desktop\personal_ai_second_engineering_brain`, origin `ayush22cp008/Personal-AI-second-Engineering-Brain`, local branch main, HEAD, origin/main and live GitHub main all at `d8901497ef5e81d40d0797dfe576e7af99d5ecc3`. Preflight and final postflight porcelain status empty (including untracked), working/index diff --check exit 0, accepted tested tree `f1dd29c93648a9831299353681f6e4e4ab6359bc` comparison exit 0. No source drift. References are relative to [accepted immutable source](https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/tree/d8901497ef5e81d40d0797dfe576e7af99d5ecc3).

## Execution and attribution

1. Codex found TEST_DATABASE_URL absent from process environment and stopped before connection. Ayush explicitly authorized loading only TEST_DATABASE_URL from local backend/.env, without displaying it, using DATABASE_URL, or modifying anything. Codex parsed only the authorized entry in memory, no interpolation, validated driver postgresql+psycopg, localhost, port 5433, personal_ai_brain_test, personal_ai_app, no query parameters and password present. No credential output.
2. Codex attempted the approved read-only connection, which failed with sanitized OperationalError, SQLSTATE None. Cause UNKNOWN; sandbox socket restriction is plausible but not verified. Outside-sandbox approval unavailable in session. No live database identity/metadata acquired by Codex.
3. At Ayush's request Codex supplied a guarded PowerShell/Python command for execution in Ayush's local terminal. Ayush sent the terminal output. The following database evidence is **VERIFIED from Ayush-reported manual output**, not independently executed/reproduced by Codex. Connection used read-only default option and psycopg read_only=True; identity query confirmed transaction_read_only on. Only SELECT/catalog queries permitted. Command stopped on its conservative constraint-inventory guard; transaction rollback and connection closure both reported PASS. No database writes, repairs or migration. No application content read.

## Actual manual preflight evidence

| Check | Observed |
|---|---|
| URL target guard | PASS |
| transaction_read_only | on |
| current_database() | personal_ai_brain_test |
| current_user | personal_ai_app |
| inet_server_port() | 5433 |
| server_version_num / server_version | 190000 / 19.0 |
| Public relations | alembic_version, conversations, messages; all ordinary tables (r) |
| Alembic revision | 0001_initial |
| Column inventory guard | Passed (command progressed to constraints) |
| Final rollback / closed | PASS / PASS |
| Full pre/post comparison | NOT reached |
| Index inventory / aggregate row counts | NOT reached |

Columns as reported: alembic_version.version_num VARCHAR(32) NOT NULL; conversations.id UUID NOT NULL, created_at and updated_at TIMESTAMPTZ NOT NULL DEFAULT now(); messages.id and conversation_id UUID NOT NULL, role/status VARCHAR(16) NOT NULL, content TEXT NOT NULL, in_reply_to_message_id/generation_attempt_id UUID nullable, processing_started_at TIMESTAMPTZ nullable, created_at TIMESTAMPTZ NOT NULL DEFAULT now(). This matches the accepted migration's application column definitions (0001 lines 20–84) and model fields (models.py:21–78). Alembic version table separately managed.

## F4 finding — four exact CHECK definitions verified

Source evidence: `backend/app/db/base.py:4–16` naming convention includes ck_<table>_<constraint_name>; `backend/app/db/models.py:81–94` ORM uses unprefixed names; `backend/alembic/versions/0001_initial_conversations_messages.py:60–73` already-prefixed check names; `backend/tests/conftest.py:77–84` explicitly expects doubled names when checking CHECK and FK constraints. Manual pg_get_constraintdef output confirms the historical discrepancy, not a failed CHECK definition.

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

All four match the semantic rules in ORM/0001. Reported PKs: alembic_version_pkc PRIMARY KEY (version_num), pk_conversations PRIMARY KEY (id), pk_messages PRIMARY KEY (id); FK definitions fk_messages_conversation_id_conversations FOREIGN KEY (conversation_id) REFERENCES conversations(id) and fk_messages_in_reply_to_message_id_messages FOREIGN KEY (in_reply_to_message_id) REFERENCES messages(id), validated true, not deferrable/deferred. Index validity, unique predicate and counts remain UNKNOWN from this run.

## Guard limitation and stop

Terminal reported `STOP: Unexpected constraint inventory or validation status.` after F4 comparison and before index/count queries. The script's exact expected constraint-name set contained only PK/FK/CHECK entries, but the raw PostgreSQL 19 pg_constraint query also returned explicit type n (NOT NULL) constraint entries. **This is a verified limitation of Codex's manual inspection guard, not evidence of a schema defect.** Existing ORM test fixture scopes its names to reflected CHECK/FK (conftest.py:50–57), so its accepted name list is not the complete raw pg_constraint catalog. Output includes explicit NOT NULL for alembic_version.version_num, conversations.id/created_at/updated_at, messages.content/conversation_id/created_at/role/status. One messages entry in the pasted output is incomplete; do not infer its exact name/definition. The column catalog does confirm messages.id NOT NULL. Do not claim all raw catalog constraints have been verified or the exact inventory accepted.

**Recommended next action for ChatGPT/Ayush:** revise only the temporary/manual read-only inspection guard, not project code or schema: check exact existing PK/FK/CHECK names and definitions, and independently require one validated type n constraint per expected NOT NULL column (verify table and conkey/attribute identity plus definition; no unexpected or duplicate entries). Preserve all other strict checks. Rerun guarded manual read-only preflight, confirm all type n entries (including the incomplete pasted messages entry), exact indexes/unique predicate/validity/readiness, revision and zero aggregate conversation/message counts; repeat snapshot, compare and rollback/close. Do not simply ignore all unexpected constraints or loosen safety. If any genuine mismatch remains, stop and report it. No fresh row-count or index evidence; historical zero counts not fresh evidence.

## Proposed migration (not implementation or execution permission)

Pending complete inspection and review, smallest additive revision 0002_align_check_names (down_revision 0001_initial): verify exact installed definitions and no target collisions, rename only the four CHECK constraints in place to final names above using explicit finalized names (avoid convention re-prefixing), preserve definitions/validation flags and all other constraints/indexes/rows. No drop/recreate, no rewriting 0001 or altering type n constraints. Update existing guard and revision/metadata tests to revised names/revision; explicitly check real definitions and other schema invariants. Expected index names from source, not yet live-verified: ix_conversations_updated_at, uq_messages_assistant_in_reply_to (unique WHERE role='assistant'), ix_messages_conversation_created_at_id, ix_messages_status_processing_started_at; PK indexes and Alembic version PK also expected. Separate scoped source/migration instruction and exact-target execution authorization required, including isolated pre/post conditions. Stop before any change.

## Postflight and disposition

Codex repeated Git preflight/postflight as above; source unchanged. Manual database rollback/connection closure reported PASS; postflight read-only identity/revision/count/constraint/index snapshot NOT executed due to guard stop. No DB modification, .env modification, source edit, test/build, dependency change, provider call, main DB/PG16 access, source publication, or deployment. Main personal_ai_brain remains recorded unmigrated, actual current status not inspected. Historical accepted 138 passed/0 skipped/1 warning not rerun. No other records edited. F4 issue confirmed but **M4-S1B remains pending / HOLD**; report supplied now for ChatGPT decision per Ayush. Await separately authorized next action; no migration on partial evidence.