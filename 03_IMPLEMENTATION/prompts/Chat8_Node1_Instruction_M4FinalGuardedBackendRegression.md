# Chat 8, Node 1 — M4 final guarded backend regression and final checks

**Status: Awaiting Ayush's execution approval.** This instruction covers one serial backend regression and its preflight, postflight, and final evidence checks for M4-S1D/S2/S3. Backend acceptance is Ayush's decision and gates M4-S4/F9.

## Pinned inputs

- [Approved M4 stage plan and acceptance criteria](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/31926c5ad505c24af15a5143c73b1e97b58d359a/03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md)
- [Passing targeted rollback test and clean postflight](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/66d6979acf124dba8d3ca5e53b9e1773881dc112/04_TESTING/test_results/Chat8_Node1_TestResult_M4SingleGuardedRollbackVerification.md#approved-recovery-result--pass)
- [Prior implementation evidence and verification stop](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/a6e32b11b52864d4fdf9dac5cac3b71d3dc6ecf6/03_IMPLEMENTATION/implementation_reports/Chat7_Node1_M4S1DS2S3_IsolatedPGVerification_ReviewPackage.md)
- [Earlier serial regression evidence and launcher](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/ea8eecbff3ad196c60ff55d8ba78ca91f84a40b3/03_IMPLEMENTATION/implementation_reports/Chat7_Node1_M4S1DS2S3_IsolatedPGVerification_ReviewPackage.md#constraint-expectation-correction-and-regression-outcome)

Reuse the successful 0003 upgrade, its independent postflight, and the single targeted rollback pass. The prior full run reported 305 passed and one failed before the commit-invalidation fix. The expected inventory is 306 tests, subject to the actual final summary. The targeted rollback test runs as part of the suite.

## Execution after approval

1. Confirm the expected source checkout and branch, HEAD and GitHub main at F4 `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`, and an empty index. Compare status and SHA-256 for all 34 reviewed paths against the recorded manifest with the two approved replacements below. Account for the six known operational artifacts separately. Stop on unexplained drift. Confirm an exclusive window for the isolated target, the existing backend virtual environment, and the reviewed local hidden password prompt.
2. Verify `C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_constraint_fix_regression.py` against SHA-256 `B2A222EAD4C5A9F342A63F5C5D58167A7235680713292756F0AB5A3D4E77B129`. Use this reviewed launcher unchanged in `read-only` and `regression` phases. The full regression phase uses serial, fail-fast pytest over `tests` with the guarded psycopg target, pinned fixture hashes, provider denial, fake providers, and sanitized first-failure output.
3. From the backend directory run the launcher's `read-only` phase using the existing reviewed `batch-1.sql` through `batch-4.sql`. Verify their hashes against the list below. In one psql session, confirm the first batch starts a read-only repeatable-read transaction and identifies PostgreSQL 19 on `127.0.0.1:5433/personal_ai_brain_test` as `personal_ai_app`, with `pg_catalog` search path, expected timeouts and zero competing sessions. Require exact 0003 catalog against the corrected schema guard, valid and ready indexes, revision `0003_generation_queue`, and zero conversations and messages. After the final batch returns a clean `ROLLBACK`, enter `\q` and capture the launcher exit immediately. Exit 0 and all read-only checks are required before pytest.
4. Run the pinned launcher once in `regression` mode using the existing backend venv and hidden password prompt. Capture actual counts, warning categories, any first sanitized failure with phase, and launcher exit. Success requires the complete suite with zero failures, errors, skips or deselections and an exit of 0. Treat any unexplained inventory difference, timeout, or failure as a stop. Once the client has exited or been reaped, proceed only with the independent read-only postflight if the isolated target can still be safely confirmed.
5. Repeat the same reviewed read-only queries in a fresh psql session for postflight. Verify exact catalog/revision, zero conversations/messages, zero competing sessions, clean `ROLLBACK`, `\q`, and launcher exit 0. For worker quiescence, record the outcome of the suite's worker shutdown and thread-join assertions, any reported shutdown-grace expiry, launcher/child exit or reap, and the independent zero-session result. Explicitly mark any quiescence evidence that could not be verified. Recheck HEAD, index, status, and the 34 reviewed fingerprints against preflight. Report any unexpected source or artifact change.
6. Report one checkpoint with source, preflight, suite summary, worker and postflight evidence, and AC1 disposition. For AC1, cite existing evidence separately for the fresh migration chain, isolated legacy upgrade with IDs/content/replies preserved, and fail-closed behavior on unexpected legacy rows. Mark each gap explicitly. A clean regression and 0003 postflight do not establish those migration paths. Report remaining gaps for separate scope and approval before backend acceptance.

## Fingerprints

| Input | SHA-256 |
|---|---|
| `backend/app/db/session.py` | `06DF63169C445FA627D74ABBF9D74748BDF3905785214EA711338FFCF5DFA66E` |
| `backend/tests/schema_guard.py` | `FF7471198BE7C5BBF240584B1213994303E238730AC6870D657AA57491D1836D` |
| `backend/tests/conftest.py` | `139BF368E26105CA305C31976F4398C880790D1B38AD97662088A781D0D6A226` |
| `backend/batch-1.sql` | `90C3F5D305B8A41ED0D715EE16CF563F8F599DA2ED0251F5EC704AC5E7C6AC2F` |
| `backend/batch-2.sql` | `C15D4895B66582B1AB02F0C6074E18DA08338B4E15298044088206BDC349B48F` |
| `backend/batch-3.sql` | `08D7EAAD91E4273C8CE71B182CC76CBAE9CDD2B34A55FE44BA1AD53B221A218A` |
| `backend/batch-4.sql` | `203B11F6542A9AA27346E6D08CEF752E2962E71D06688C76754F992F0D2AA9BD` |

The scope excludes retries, migrations, manual cleanup, source edits or publication, the main database, PG16, real providers, and deployment. Keep passwords, connection strings, raw tracebacks, and application content out of the report.
