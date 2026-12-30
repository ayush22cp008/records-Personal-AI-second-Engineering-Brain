# M3-S5 — Final peer-review reconciliation and manual verification runbook

Chat 4 / Node 1 / Day 5 / 30 December 2026 IST.
**Status: PASS FOR MANUAL VERIFICATION; Ayush approved recording the reconciliation and beginning manual verification. M3 acceptance and PR merge remain pending.**

## 1. Review evidence and decision

- [Approved consolidated instruction](../prompts/Chat4_Node1_Instruction_M3S5_ConsolidatedCorrections.md), records commit `02550ab2b0d1cf3e7a95b558ecd202c64127095f`.
- [Codex corrections report](Chat4_Node1_M3S5_ConsolidatedCorrections_Report.md), records commit `3b3503baf069fa11364cdea42640fe575f679d44`: 86 focused passed; 138 full-suite passed, 0 skipped, 1 existing warning. Recorded isolated PostgreSQL 19 pre/post counts (0, 0), revision 0001_initial.
- [Claude initial review](../../01_BRAIN_HANDOFFS/Claude/Chat4_Node1_M3S5_Claude_Review.md) and [earlier reconciliation](Chat4_Node1_M3S5_ReviewReconciliation.md) remain valid.
- [Grok final targeted review](../../01_BRAIN_HANDOFFS/Grok/Chat4_Node1_M3S5_Grok_Review.md), reviewed blob `a7919b9db72384713d127b54d325edab8a467093`: PASS FOR MANUAL VERIFICATION; no new medium or high blockers. Grok replaced Claude for the final review at Ayush's direction due to the usage limit. Grok reviewed the exact published diff and source statically and did not rerun tests.
- ChatGPT independently inspected all 13 local changed paths and the new regression tests, verified the report at the pinned revision, and checked the published change set and clean local branch. Its attempted focused test run yielded no result and was stopped; 138/0/1 remains Codex's reported evidence, not independent execution by ChatGPT or Grok.
- Source [draft PR #5](https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/pull/5) is open against main `c3f662f9da9e863d4070b9828b908c64abe49664`. Reviewed head `f1dd29c93648a9831299353681f6e4e4ab6359bc` on `feat/m3-s5-consolidated-corrections`, 13 approved files, one commit ahead, no base drift at verification. Local working tree clean and local upstream SHA matches reviewed head; committed whitespace check passed. No source change or new runtime result claimed in this record.

Both reviewers agree that B1, B2, B3/F8, F2, F3, F5, F6 and the approved timing, model-selection, retry, fencing and integrity policies are correctly addressed within scope. Grok's only observations are lack of independent suite execution and the pending live/manual acceptance check. No additional implementation cycle is required absent new evidence. All earlier deferrals remain unchanged. Draft PR text naming Claude as pending final reviewer is historical; Grok's signed-off review supersedes that gate.

## 2. Manual verification — run in order

All commands below are for Windows PowerShell. Do not merge the PR, run migrations, change .env, use the main development database, or touch PostgreSQL 16. Use only the existing approved PostgreSQL 19 test instance, localhost:5433, personal_ai_brain_test, personal_ai_app, zero existing app rows, revision 0001_initial. Close other backend processes or test runners that might use the isolated DB before starting. The configured Groq key must already exist locally; never paste or print it. The manual check uses synthetic messages only, production mode except for an isolated dev-validation probe, and no more than two live Groq SDK calls with automatic retries disabled **only in the launched verification subprocess**, to save quota. This override is not a change to approved default retry behavior. Real calls are not guaranteed to succeed at the provider; a quota, connectivity or provider failure is a STOP, not automatic approval. Do not rerun repeatedly.

The procedure deliberately separates deterministic timing/fencing checks from real provider HTTP calls, avoiding arbitrary database timestamp edits, sleeping 30/150 seconds, or intentionally racing the live provider. The actual backend is restarted between modes and after the successful calls; this demonstrates real durability. No source edits or actual .env edits are needed.

### Step A — source and deterministic recovery evidence (no live Groq)

Open one PowerShell terminal and execute the block. Do not proceed if the SHA, branch, clean status or test result differs. The existing fixture itself verifies the approved isolated target and exact schema before writes, and cleans its own conversation IDs.

```powershell
Set-Location "$HOME\Desktop\personal_ai_second_engineering_brain"
if ((git branch --show-current) -ne 'feat/m3-s5-consolidated-corrections') { throw 'STOP: wrong branch' }
if ((git rev-parse HEAD) -ne 'f1dd29c93648a9831299353681f6e4e4ab6359bc') { throw 'STOP: wrong source commit' }
if (git status --short) { throw 'STOP: working tree is not clean' }
git branch --show-current
git rev-parse HEAD
Set-Location backend
.\.venv\Scripts\python.exe -m pytest -q -ra --tb=short --no-showlocals `
    tests/test_chat_retry.py::test_retry_rejects_ineligible_existing_messages `
    tests/test_chat_retry.py::test_retry_commits_claim_and_generates_only_from_stored_message `
    tests/test_chat_retry.py::test_concurrent_retries_have_one_postgres_claim_winner `
    tests/test_chat_retry.py::test_lease_takeover_fences_old_worker `
    tests/test_s5_corrections.py::test_valid_late_model_reply_persists_under_owning_attempt `
    tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply
if ($LASTEXITCODE -ne 0) { throw 'STOP: deterministic recovery tests failed' }
```

Expected: correct branch and head; **11 passed, 0 skipped**, existing warning may be present. The selected tests cover fresh PENDING/PROCESSING rejection, eligible PENDING/PROCESSING and FAILED recovery, one winner for concurrent attempts, stale attempt fencing on late success/failure, accepted late valid output, rollback without false terminal status. If any skip occurs, stop even if the command exits successfully. Do not run the full 138-test suite again unless a new issue warrants it.

### Step B — guided real HTTP and database verification

Remain in backend. Copy the entire PowerShell block as one command, including both here-string delimiters. It starts only temporary loopback Uvicorn subprocesses on available ports, reads the isolated URL and configured model key without printing either, verifies the full fixture identity/schema/empty rows, checks expected HTTP envelopes, conducts a controlled missing-key failure and two live calls, restarts the backend, checks exact persisted history, and removes only the conversation created by this run and its messages after stopping its own server. On a failed check, it stops and attempts exact owned-row cleanup; unknown/unowned rows are never deleted. No credential values, model output, or raw exceptions are displayed. If the output reports STOP, do not advance or blanket-delete anything; share the safe status and owned conversation ID if shown. The helper was syntax-checked using Python ast.parse; it has not been executed against the database or Groq by ChatGPT. All expected outputs below are targets, not observed results.

```powershell
@'
import json
import os
import socket
import subprocess
import sys
import time
from urllib.error import HTTPError, URLError
from urllib.request import Request, build_opener, ProxyHandler
from uuid import UUID

from dotenv import dotenv_values
from sqlalchemy import create_engine, inspect, text
from sqlalchemy.engine import make_url

BASE = ""
MARKER = "synthetic-m3s5-private-marker"
HEAD = "f1dd29c93648a9831299353681f6e4e4ab6359bc"
engine = None
server = None
owned_id = None
guarded = False
passed = False
clean = False
opener = build_opener(ProxyHandler({}))

class CheckFailed(Exception):
    pass

def require(condition, label):
    if not condition:
        raise CheckFailed(label)

def say(message):
    print(message, flush=True)

def git(*args):
    return subprocess.check_output(["git", *args], text=True, stderr=subprocess.DEVNULL).strip()

def verify_schema(conn):
    identity = conn.execute(text(
        "SELECT current_database(), current_user, inet_server_port(), "
        "current_setting('server_version_num')::int"
    )).one()
    require(tuple(identity[:3]) == ("personal_ai_brain_test", "personal_ai_app", 5433)
            and 190000 <= identity[3] < 200000, "Unexpected PostgreSQL identity.")
    inspector = inspect(conn)
    require(set(inspector.get_table_names(schema="public")) ==
            {"alembic_version", "conversations", "messages"}, "Unexpected tables.")
    require(conn.execute(text("SELECT version_num FROM public.alembic_version")).scalars().all()
            == ["0001_initial"], "Unexpected Alembic revision.")
    expected_columns = {
        "conversations": {"id", "created_at", "updated_at"},
        "messages": {"id", "conversation_id", "role", "content", "status",
                     "in_reply_to_message_id", "generation_attempt_id",
                     "processing_started_at", "created_at"},
    }
    constraints, indexes = set(), set()
    for table, expected in expected_columns.items():
        require({c["name"] for c in inspector.get_columns(table, schema="public")} == expected,
                "Unexpected schema columns.")
        constraints.update(c["name"] for c in inspector.get_check_constraints(table, schema="public")
                           + inspector.get_foreign_keys(table, schema="public"))
        indexes.update(i["name"] for i in inspector.get_indexes(table, schema="public"))
    require(constraints == {
        "ck_messages_ck_messages_role", "ck_messages_ck_messages_status",
        "ck_messages_ck_messages_assistant_status", "ck_messages_ck_messages_reply_association",
        "fk_messages_conversation_id_conversations", "fk_messages_in_reply_to_message_id_messages",
    }, "Unexpected constraint names.")
    require(indexes == {
        "ix_conversations_updated_at", "uq_messages_assistant_in_reply_to",
        "ix_messages_conversation_created_at_id", "ix_messages_status_processing_started_at",
    }, "Unexpected index names.")

def counts(conn):
    return tuple(conn.execute(text(
        "SELECT (SELECT count(*) FROM public.conversations), "
        "(SELECT count(*) FROM public.messages)"
    )).one())

def verify_counts(expected):
    with engine.connect() as conn:
        conn.exec_driver_sql("SET TRANSACTION READ ONLY")
        verify_schema(conn)
        require(counts(conn) == expected, "Unexpected database row counts.")
    say("DB rows (conversations, messages): " + str(expected))

def api(method, path, expected, body=None, timeout=130):
    data = None if body is None else json.dumps(body).encode("utf-8")
    req = Request(BASE + path, data=data, method=method,
                  headers={"Content-Type": "application/json"})
    try:
        with opener.open(req, timeout=timeout) as response:
            status, raw = response.status, response.read()
    except HTTPError as exc:
        with exc:
            status, raw = exc.code, exc.read()
    try:
        payload = json.loads(raw)
    except (ValueError, UnicodeError):
        raise CheckFailed(f"{method} {path}: non-JSON response (HTTP {status}).") from None
    code = payload.get("error_code") if isinstance(payload, dict) else None
    safe_codes = {"DATABASE_UNAVAILABLE", "DATABASE_ERROR", "CONFIGURATION_ERROR",
                  "AUTH_ERROR", "INVALID_REQUEST", "MESSAGE_STATE_CONFLICT", "MESSAGE_NOT_FOUND",
                  "CONVERSATION_NOT_FOUND", "RATE_LIMITED", "TIMEOUT", "TRANSIENT_FAILURE",
                  "PROVIDER_ERROR", "EMPTY_OUTPUT", "TRUNCATED_OUTPUT"}
    suffix = " " + code if isinstance(code, str) and code in safe_codes else ""
    say(f"{method} {path} -> {status}{suffix}")
    require(status == expected, f"Expected HTTP {expected}, received {status}{suffix}.")
    require(MARKER.encode() not in raw, "Synthetic privacy marker leaked.")
    return payload

def assert_error(payload, code, retryable=False, message_id=None, status=None):
    require(set(payload) == {"error_code", "message", "retryable", "message_id", "status"},
            "Unexpected error envelope.")
    require(payload["error_code"] == code and payload["retryable"] is retryable
            and payload["message_id"] == message_id and payload["status"] == status,
            "Unexpected normalized error details.")

def stop_server():
    global server
    if server is not None:
        if server.poll() is None:
            server.terminate()
            try:
                server.wait(timeout=10)
            except subprocess.TimeoutExpired:
                server.kill()
                server.wait(timeout=10)
        server = None

def start_server(database, key, mode):
    global server, BASE
    stop_server()
    with socket.socket() as probe:
        probe.bind(("127.0.0.1", 0))
        port = probe.getsockname()[1]
    BASE = f"http://127.0.0.1:{port}/api/v1"
    say(f"Starting isolated backend on loopback port {port}.")
    env = os.environ.copy()
    env.update({
        "DATABASE_URL": database, "GROQ_API_KEY": key, "APP_ENV": mode,
        "GROQ_MODEL": "openai/gpt-oss-120b", "GROQ_BASE_URL": "https://api.groq.com",
        "GROQ_LOG": "", "MODEL_TIMEOUT_SECONDS": "30",
        "MODEL_MAX_TOTAL_DURATION_SECONDS": "90", "MODEL_MAX_RETRIES": "0",
        "MODEL_RETRY_AFTER_CAP_SECONDS": "30", "MODEL_MAX_OUTPUT_TOKENS": "2048",
        "MODEL_REASONING_EFFORT": "medium",
    })
    server = subprocess.Popen(
        [sys.executable, "-m", "uvicorn", "app.main:app",
         "--host", "127.0.0.1", "--port", str(port), "--no-access-log"],
        env=env, stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL,
    )
    deadline = time.monotonic() + 30
    while time.monotonic() < deadline:
        require(server.poll() is None, "Backend exited during startup.")
        try:
            health = api("GET", "/health", 200, timeout=2)
            require(health == {"status": "ok"}, "Unexpected health result.")
            return
        except (URLError, TimeoutError, ConnectionError):
            time.sleep(0.4)
    raise CheckFailed("Backend startup timed out.")

def verify_pair(pair, expected_text, user_id=None):
    user, assistant = pair["user_message"], pair["assistant_message"]
    require(user["role"] == "user" and assistant["role"] == "assistant"
            and user["status"] == assistant["status"] == "COMPLETED",
            "Unexpected completed pair.")
    require(user["content"] == expected_text and bool(assistant["content"].strip()),
            "Missing or unexpected persisted content.")
    require(user_id is None or user["id"] == user_id, "Retry changed original message ID.")
    require(assistant["in_reply_to_message_id"] == user["id"]
            and assistant["id"] != user["id"], "Incorrect assistant linkage.")
    return user["id"], assistant["id"]

def cleanup():
    # Recheck target and remove only the one conversation created in this run.
    with engine.begin() as conn:
        verify_schema(conn)
        if owned_id is not None:
            conn.execute(text("DELETE FROM public.messages WHERE conversation_id = CAST(:id AS uuid) "
                              "AND role = 'assistant'"), {"id": owned_id})
            conn.execute(text("DELETE FROM public.messages WHERE conversation_id = CAST(:id AS uuid) "
                              "AND role = 'user'"), {"id": owned_id})
            conn.execute(text("DELETE FROM public.conversations WHERE id = CAST(:id AS uuid)"),
                         {"id": owned_id})
    verify_counts((0, 0))

try:
    say("1. Source and isolated database preflight")
    require(git("rev-parse", "HEAD") == HEAD and not git("status", "--short"),
            "Wrong source commit or dirty working tree.")
    config = dotenv_values(".env")
    url = os.environ.get("TEST_DATABASE_URL") or config.get("TEST_DATABASE_URL")
    require(bool(url), "TEST_DATABASE_URL missing.")
    target = make_url(url)
    require(target.drivername == "postgresql+psycopg"
            and target.host in {"localhost", "127.0.0.1"} and target.port == 5433
            and target.database == "personal_ai_brain_test"
            and target.username == "personal_ai_app" and not target.query,
            "TEST_DATABASE_URL is not the approved isolated target.")
    key = (os.environ.get("GROQ_API_KEY") or config.get("GROQ_API_KEY") or "").strip()
    require(bool(key), "GROQ_API_KEY missing; configure locally before starting.")
    engine = create_engine(target, hide_parameters=True)
    verify_counts((0, 0))
    guarded = True
    say("PASS: PostgreSQL 19, isolated DB, revision 0001_initial, exact schema.")

    say("2. Unsupported driver and development validation privacy (no model call)")
    start_server("postgresql://localhost:5433/personal_ai_brain_test", "", "development")
    assert_error(api("GET", "/conversations", 503), "DATABASE_UNAVAILABLE", True)
    assert_error(api("POST", "/dev/model-check", 422, {"message": {"invalid": MARKER}}),
                 "INVALID_REQUEST")
    stop_server()
    verify_counts((0, 0))

    say("3. Production guard, input validation and controlled missing-key failure")
    start_server(url, "", "production")
    api("POST", "/dev/model-check", 404, {"message": "synthetic check"})
    created = api("POST", "/conversations", 201, {})
    owned_id = str(UUID(created["id"]))
    say("Owned conversation ID: " + owned_id)
    path = "/conversations/" + owned_id
    require(api("GET", path, 200)["messages"] == [], "New conversation not empty.")
    assert_error(api("POST", "/chat", 422, {
        "conversation_id": owned_id, "message": MARKER + "\x00"
    }), "INVALID_REQUEST")
    assert_error(api("GET", "/conversations?offset=9223372036854775808", 422),
                 "INVALID_REQUEST")
    verify_counts((1, 0))
    failed_text = "M3-S5 synthetic retry check. Reply with one short sentence."
    failed = api("POST", "/chat", 500, {"conversation_id": owned_id, "message": failed_text})
    failed_id = str(UUID(failed["message_id"]))
    assert_error(failed, "CONFIGURATION_ERROR", False, failed_id, "FAILED")
    rows = api("GET", path, 200)["messages"]
    require(len(rows) == 1 and rows[0]["id"] == failed_id and rows[0]["status"] == "FAILED"
            and rows[0]["role"] == "user" and rows[0]["content"] == failed_text,
            "Expected exactly one persisted FAILED user.")
    verify_counts((1, 1))

    say("4. Restart with the configured key; retry then normal send (two live calls maximum)")
    start_server(url, key, "production")
    recovered = api("POST", "/messages/" + failed_id + "/retry", 200)
    recovered_user, recovered_reply = verify_pair(recovered, failed_text, failed_id)
    verify_counts((1, 2))
    assert_error(api("POST", "/messages/" + failed_id + "/retry", 409),
                 "MESSAGE_STATE_CONFLICT", False, failed_id, "COMPLETED")
    second_text = "M3-S5 synthetic normal chat. Reply with one short sentence."
    normal = api("POST", "/chat", 200, {"conversation_id": owned_id, "message": second_text})
    normal_user, normal_reply = verify_pair(normal, second_text)
    ids = {recovered_user, recovered_reply, normal_user, normal_reply}
    require(len(ids) == 4, "Unexpected duplicate IDs.")
    verify_counts((1, 4))
    listing = api("GET", "/conversations", 200)
    require(len(listing["items"]) == 1 and listing["items"][0]["id"] == owned_id
            and listing["items"][0]["message_count"] == 4
            and set(listing["items"][0]) == {"id", "created_at", "updated_at", "message_count"},
            "Unexpected metadata-only conversation list.")
    before = api("GET", path, 200)
    require({m["id"] for m in before["messages"]} == ids and len(before["messages"]) == 4,
            "Wrong message history.")
    require(all(m["status"] == "COMPLETED" for m in before["messages"]),
            "Non-completed message after successful retry and send.")
    say("PASS: same user ID recovered; two distinct linked assistant replies.")

    say("5. Actual backend restart and persisted history verification")
    start_server(url, "", "production")
    after = api("GET", path, 200)
    require(after == before, "History changed after restart.")
    verify_counts((1, 4))
    say("PASS: history unchanged across backend restart.")
    passed = True
except CheckFailed as exc:
    say("STOP: " + str(exc))
except KeyboardInterrupt:
    say("STOP: verification interrupted.")
except Exception as exc:
    say("STOP: " + type(exc).__name__ + " (details suppressed to protect credentials).")
finally:
    stop_server()
    if guarded:
        try:
            say("6. Exact owned-row cleanup and final read-only verification")
            cleanup()
            clean = True
        except Exception as exc:
            say("STOP: cleanup or postflight failed (" + type(exc).__name__ + ").")
            if owned_id is not None:
                say("Owned conversation ID for controlled cleanup: " + owned_id)
    if engine is not None:
        engine.dispose()
say("MANUAL RESULT: " + ("PASS" if passed and clean else "STOP - REVIEW REQUIRED"))
sys.exit(0 if passed and clean else 1)
'@ | .\.venv\Scripts\python.exe -u -
```

### Expected checkpoints (compare with your actual terminal)

| Check | Expected HTTP / database result |
|---|---|
| Source and isolated DB preflight | PostgreSQL 19; correct role/DB/port and schema; `(0, 0)` |
| Unsupported DB driver | Health 200; conversation list 503 `DATABASE_UNAVAILABLE` |
| Development privacy | Invalid dev request 422 `INVALID_REQUEST` without raw input; `(0, 0)` |
| Production guard and new conversation | Dev route 404; create 201; history 200 empty |
| Input and offset validation | Both 422 `INVALID_REQUEST`; `(1, 0)` |
| Missing key controlled failure | Chat 500 `CONFIGURATION_ERROR`; original user `FAILED`, no assistant; `(1, 1)` |
| Restart with key; retry failed message | Retry 200, same user ID `COMPLETED`, linked assistant; `(1, 2)` |
| Retry completed user | 409 `MESSAGE_STATE_CONFLICT`, no extra provider call |
| Normal live send | 200, another linked user/assistant pair; `(1, 4)` |
| List and retrieve | Metadata count 4; full history 4 completed messages; unique IDs and reply links |
| Actual backend restart | Health 200; complete history identical; `(1, 4)` |
| Exact cleanup and postflight | `(0, 0)`, same schema and revision; `MANUAL RESULT: PASS` |

A provider error (e.g., 429), incorrect response, unexpected counts, schema mismatch, skipped tests or incomplete cleanup is not PASS. The helper never edits files or the main DB; it performs intentional temporary writes only to the guarded isolated test DB.

### Step C — final source status and evidence

```powershell
git status --short
git rev-parse HEAD
```

Expected: no status output; `f1dd29c93648a9831299353681f6e4e4ab6359bc`.

Send ChatGPT these outcomes together: Step A pytest summary (11 passed / 0 skipped); Step B terminal output or safe screenshot showing each checkpoint, final `(0, 0)` and `MANUAL RESULT: PASS`; Step C status and SHA. Do not send .env, DB URL, API key, raw logs or screenshots containing secrets. If a step stops, share the safe STOP line and any shown owned conversation ID, then wait for review.

## 3. Remaining gate

ChatGPT reviews the actual manual evidence and updates AC1–AC12/closure records. Ayush explicitly decides formal M3 acceptance and PR #5 merge. Neither the peer reviews nor this runbook authorize merging or starting M4. The main development DB migration remains a later separately approved operation.
