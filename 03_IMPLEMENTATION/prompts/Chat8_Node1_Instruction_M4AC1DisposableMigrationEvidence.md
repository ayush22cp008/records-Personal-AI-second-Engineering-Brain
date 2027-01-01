# Chat 8, Node 1 — AC1 disposable PostgreSQL migration evidence

Status: Draft for Ayush's approval. Approval must cover creating, seeding, and migrating the three named disposable databases below. Test result review and backend acceptance are separate. Preserve the passing final regression evidence.

## Pinned inputs and target

- [Original M4 plan and AC1](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/31926c5ad505c24af15a5143c73b1e97b58d359a/03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md#m4-acceptance-criteria-all-require-actual-evidence)
- [Passing final regression and the three AC1 gaps](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/b20d370b100c69532ee74fbaf7d9c87a046c7155/04_TESTING/test_results/Chat8_Node1_TestResult_M4FinalGuardedBackendRegression.md)
- Source: backend of `personal_ai_second_engineering_brain`, F4 base `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88` and the same reviewed 34-path patch with the two approved replacements. Verify against the [prior checkpoint manifest](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/89f61cb293d004f6fe65b3c29d4335d27aea953a/01_BRAIN_HANDOFFS/Antigravity/Codex_Chat3_Node1_Day6_End_Handoff.md#5-fresh-local-checkpoint-at-pause-read-only) and [final regression instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/cf7c8423cc599f0e7476b43bf302432d500df3b1/03_IMPLEMENTATION/prompts/Chat8_Node1_Instruction_M4FinalGuardedBackendRegression.md#fingerprints).
- PostgreSQL 19 at `127.0.0.1:5433`. Create only `personal_ai_brain_ac1_fresh`, `personal_ai_brain_ac1_legacy`, and `personal_ai_brain_ac1_reject`, each owned by `personal_ai_app` using `TEMPLATE template0`. An authorized administrator uses the `postgres` maintenance database only to verify identity, check name availability, and create those databases. All case connections use `personal_ai_app`. If the administrator or app password is needed, use the local hidden console prompt. If any name already exists, stop before any creation and report it.

## Prepare one guarded local runner

1. Use the existing backend venv and a temporary script outside the source tree. Prepare the script for review before entering credentials. Construct each SQLAlchemy URL with `URL.create("postgresql+psycopg", ...)` from fixed host, port, role and the exact case name. Never take the target from ambient DSNs or dotenv. Reuse the existing launcher controls for explicit target routing at the native connection boundary, bounded connections/statements/locks, provider/socket denial, hidden credentials and sanitized output. The original test launcher is explicitly pinned to a different database, so use a separate case-scoped runner and keep the original launcher and schema guard intact.
2. On every connection, confirm live database name, current and session role, server address, port and PG19 version before any case SQL runs. Check for zero competing sessions. In the admin phase, confirm all three case names are absent before issuing these fixed statements in autocommit mode:

```sql
CREATE DATABASE personal_ai_brain_ac1_fresh OWNER personal_ai_app TEMPLATE template0;
CREATE DATABASE personal_ai_brain_ac1_legacy OWNER personal_ai_app TEMPLATE template0;
CREATE DATABASE personal_ai_brain_ac1_reject OWNER personal_ai_app TEMPLATE template0;
```

3. Use the reviewed `backend/alembic.ini` and normal online Alembic runner. Invoke `alembic.command.upgrade(Config("alembic.ini"), revision)` with the case's explicit child-only `DATABASE_URL`; keep the read-only snapshots on separate connections. Use the repository's reviewed SQL batches and pinned schema guard expectations to compare catalog/revision, adapting only identity and expected row count in the case runner. The ordinary test guard assumes an empty test database, so use its catalog comparisons separately from that guard's empty-row condition. Validate the runner offline before approval execution reaches the database. Use an independent read-only repeatable-read connection for each before/after snapshot, exact ordered rows for fixture comparison and client exit codes in the report.

## Execute in order

| Case | Commands and fixtures | Required evidence |
|---|---|---|
| Fresh | Confirm an empty public schema with no `alembic_version`, then run `upgrade("0003_generation_queue")` from the unversioned database in one invocation. | Exit 0; capture all three revision transitions and exact final 0003 catalog, one revision row and zero application rows. |
| Legacy | Run `upgrade("0001_initial")`, seed the fixture below, capture exact original columns and rows ordered by primary key, then run `upgrade("0003_generation_queue")`. | Exit 0 and exact 0003 catalog. Original row projections match exactly, including timestamps and reply UUID. One conversation, three messages. Its `last_generation_sequence` is 0 and all five new nullable generation/failure fields on the legacy messages remain NULL. |
| Reject | Run `upgrade("0002_align_check_names")`, seed the fixture below, then snapshot exact 0002 catalog, revision and rows. Attempt `upgrade("0003_generation_queue")` once. | Nonzero exit with `0003 refuses unresolved legacy messages; no backfill or reclassification.` A new read-only connection shows exact prior 0002 catalog and revision, one conversation, both unchanged messages, and no added 0003 columns or indexes. This is the pre-DDL refusal path. |

Run fixture inserts under one explicit transaction per seeded case. Use fixed synthetic IDs and text:

```sql
-- On personal_ai_brain_ac1_legacy at 0001 only.
INSERT INTO public.conversations (id)
VALUES ('00000000-0000-4000-8000-000000000001');
INSERT INTO public.messages (id, conversation_id, role, content, status, in_reply_to_message_id)
VALUES
  ('00000000-0000-4000-8000-000000000011','00000000-0000-4000-8000-000000000001','user','AC1 legacy question','COMPLETED',NULL),
  ('00000000-0000-4000-8000-000000000012','00000000-0000-4000-8000-000000000001','assistant','AC1 legacy reply','COMPLETED','00000000-0000-4000-8000-000000000011'),
  ('00000000-0000-4000-8000-000000000013','00000000-0000-4000-8000-000000000001','user','AC1 legacy failed','FAILED',NULL);

-- On personal_ai_brain_ac1_reject at 0002 only.
INSERT INTO public.conversations (id)
VALUES ('00000000-0000-4000-8000-000000000002');
INSERT INTO public.messages (id, conversation_id, role, content, status)
VALUES
  ('00000000-0000-4000-8000-000000000021','00000000-0000-4000-8000-000000000002','user','AC1 unresolved pending','PENDING'),
  ('00000000-0000-4000-8000-000000000022','00000000-0000-4000-8000-000000000002','user','AC1 unresolved processing','PROCESSING');
```

Original-row snapshot columns: conversations `id, created_at, updated_at`; messages `id, conversation_id, role, content, status, in_reply_to_message_id, generation_attempt_id, processing_started_at, created_at`. Check the new message columns `idempotency_key, generation_sequence, generation_admitted_at, failure_code, failure_retryable` in the legacy postflight.

Stop on unexpected identity, competing sessions, catalog drift, timeout, different refusal, or unexpected success. Recheck the reviewed source fingerprints after the cases. Report each case's target, starting state, transition or refusal, exit code, exact catalog or row comparison, and postflight. Leave the disposable databases intact for review. This authorization excludes dropping or reusing databases, retries, downgrades, migrations on existing application databases, another regression, real provider calls, and source changes.
