# Chat 8, Node 1 — M4 guarded rollback verification

**Status:** Stopped at the preflight deadline. Ayush supplied the terminal transcript for the connected read-only session. The SQL transaction returned `ROLLBACK`, then the launcher watchdog terminated psql and reported exit `124`. The instruction requires client exit `0` and stops on timeout.

| Checkpoint | Result |
|---|---|
| Source baseline | Local HEAD and origin/main at `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`. Index empty. All 34 reviewed paths matched their recorded status and SHA-256 values after applying the two approved fingerprint replacements. Six known untracked operational artifacts were accounted for separately. No source edits. |
| `backend/app/db/session.py` | `06DF63169C445FA627D74ABBF9D74748BDF3905785214EA711338FFCF5DFA66E` |
| `backend/tests/schema_guard.py` | `FF7471198BE7C5BBF240584B1213994303E238730AC6870D657AA57491D1836D` |
| Original launcher | SHA-256 verified as `7750A4A03511F210E92C18FC60B2C00863A29BD563A1ED28E48B7C6C6A0D3FA5`. |
| External diagnostic copy | `isolated_pg_rollback_verification.py`, SHA-256 `31249EB8C80C5F00C2498BD4AA46F7224E116D7B6AD6ED6361CF22CF873E7B2C`. Syntax check passed. Diff limited to allowlisted first native-connect failure reporting and the corresponding parent output filter. |
| Fresh read-only preflight | PG19 (`190000`) at `127.0.0.1:5433/personal_ai_brain_test`, session and current user `personal_ai_app`, read-only repeatable read with `pg_catalog`, zero competing sessions at the identity check. Transcript shows 19 columns, 25 constraints, 11 valid, ready and live indexes, revision `0003_generation_queue`, zero conversations and messages, and `ROLLBACK`. Launcher exit `124` after the watchdog deadline. Preflight did not meet the pass condition. |
| Focused pytest, launcher exit, native-connect category and SQLSTATE | Pending. No invocation and no new driver evidence. The single authorized attempt remains available. |
| Independent read-only postflight | Pending. |

The scoped instruction stops on timeout. Pytest was not invoked, so the rollback fix remains unverified on PostgreSQL. No independent postflight was run. Backend acceptance remains open.
