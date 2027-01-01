# Chat 8, Node 1 — Single guarded PostgreSQL rollback verification

Status: Draft. Execute only after Ayush explicitly approves this instruction. Ayush agreed to skip the historical server-log search.

## Scope and evidence

Run only `tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply`, once, on isolated PostgreSQL 19 at `127.0.0.1:5433/personal_ai_brain_test` as `personal_ai_app`. Reuse the successful 0003 migration, its clean postflight, and the existing guard and offline invalidation evidence. The last target attempt stopped at native psycopg connect before the test body. One new native-connect failure is a result to report and stop on.

- [Pinned implementation stop and successful migration evidence](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/a6e32b11b52864d4fdf9dac5cac3b71d3dc6ecf6/03_IMPLEMENTATION/implementation_reports/Chat7_Node1_M4S1DS2S3_IsolatedPGVerification_ReviewPackage.md#commit-connection-invalidation-and-verification-stop)
- [Pinned independent review](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/1f8df90d549f5166b42859ae7936e8179f77d951/01_BRAIN_HANDOFFS/Claude/Chat7_Node1_ReviewRequest_M4_RollbackVerificationConnection_report.md)

## Execution

1. Confirm the source checkout baseline is `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`. Reconcile the reviewed patch against the recorded manifest, accounting for the two approved SHA-256 replacements below. Stop on unexplained drift. Use the reviewed external `isolated_pg_second_worker_diagnostic.py` whose SHA-256 is `7750A4A03511F210E92C18FC60B2C00863A29BD563A1ED28E48B7C6C6A0D3FA5`. Confirm an exclusive window and access to the reviewed hidden console password prompt before starting.
2. Prepare a temporary external copy of the launcher with one reporting change at the existing `observed_native` exception boundary. Before re-raising the same exception, classify the first native-connect failure using fixed allowlisted categories such as authentication rejected, connection refused, timeout, database unavailable, TLS error, or unclassified. Emit only the category and a valid five-character SQLSTATE if present, or `none`. Inspect driver text only in memory. Admit only that fixed-format line through the existing parent output filter. Keep raw messages, tracebacks, passwords, and connection strings out of output. Compare the copy to the pinned launcher and confirm the reporting change is the only difference. Record its SHA-256. Preserve the existing routing, session probes, timeouts, socket and provider denial, and one-node selection.
3. Run one fresh read-only preflight using the reviewed psql route and SQL-only batches with the pager off. Require exact PG19 target identity and 0003 catalog/revision, zero conversations, zero messages, zero competing sessions, ROLLBACK, and client exit 0. Stop if any check fails. Enter the password only through the local hidden prompt.
4. From the backend directory, invoke the temporary launcher in `diagnostic` mode once using the existing backend virtual environment and reviewed hidden prompt. Capture sanitized phase and result, test summary, and launcher exit. Never retry. After the client exits or is reaped, run one independent read-only postflight using the same checks as preflight if the isolated target is still confirmed and safe to inspect. If postflight cannot be run or verified, report that gap. Stop on any unexpected rows, schema drift, competing session, timeout, or unclear result. No manual cleanup.
5. Report one checkpoint with the source fingerprints, preflight, test phase and exit, sanitized native-connect category and SQLSTATE if applicable, and postflight result. A pass requires `1 passed`, launcher exit 0, and clean postflight. Backend acceptance remains a separate checkpoint.

Approved corrected source SHA-256 values

- `backend/app/db/session.py` — `06DF63169C445FA627D74ABBF9D74748BDF3905785214EA711338FFCF5DFA66E`
- `backend/tests/schema_guard.py` — `FF7471198BE7C5BBF240584B1213994303E238730AC6870D657AA57491D1836D`

The approved scope excludes source edits, migration, the full regression, the main database, PG16, real providers, deployment, and publication.
