# Chat 7 isolated PostgreSQL verification review

Prepared offline against source main `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`. This package is for review. The PostgreSQL server has not been contacted. Review and explicit live approval, an exclusive execution window, and the controls below are required before credential entry.

## Read-only invocation

Use `C:/Program Files/PostgreSQL/19/bin/psql.exe -X -W -v ON_ERROR_STOP=1 -h 127.0.0.1 -p 5433 -U personal_ai_app -d personal_ai_brain_test` in a dedicated ordinary Windows console. Use a fresh child environment with only Windows runtime variables needed to launch the executable, plus the PostgreSQL settings below. Exclude inherited PG variables, proxies, alternate configuration and credentials. Pin `PGPASSFILE` and `PGSERVICEFILE` to nonexistent paths under a controlled empty directory and `PSQL_HISTORY=NUL`. Use a watchdog outside the console with a 180-second total limit including the hidden prompt and all batches. On expiry terminate the child and confirm exit. Keep the same session throughout an invocation. Compare between batches before sending the next batch.

```text
PGCONNECT_TIMEOUT=5
PGOPTIONS=-c default_transaction_read_only=on -c search_path=pg_catalog -c lock_timeout=1000 -c statement_timeout=3000
```

### Batch 1 — identity and exclusivity

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;
SELECT pg_catalog.current_database(), session_user, current_user,
       pg_catalog.inet_server_addr(), pg_catalog.inet_server_port(),
       pg_catalog.current_setting('server_version_num')::pg_catalog.int4,
       pg_catalog.current_setting('transaction_read_only'),
       pg_catalog.current_setting('transaction_isolation'),
       pg_catalog.current_schemas(true),
       pg_catalog.current_setting('lock_timeout'),
       pg_catalog.current_setting('statement_timeout'),
       (SELECT pg_catalog.count(*) FROM pg_catalog.pg_stat_activity
        WHERE datname = pg_catalog.current_database()
          AND pid <> pg_catalog.pg_backend_pid());
```

Require exactly one row with the approved database and both roles, 127.0.0.1, 5433, version number 190000–199999, on, repeatable read, {pg_catalog}, 1s, 3s and zero competing sessions. Any discrepancy ends the invocation with ROLLBACK if still connected.

### Batch 2 — relation safety and application namespace

```sql
SELECT c.relname, c.relkind, c.relpersistence, a.amname, c.relispartition,
       c.relrowsecurity, c.relforcerowsecurity, c.relhasrules
FROM pg_catalog.pg_class c
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN pg_catalog.pg_am a ON a.oid = c.relam
WHERE n.nspname = 'public' AND c.relkind IN ('r','p','v','m','f','S')
ORDER BY c.relname;

SELECT c.relname, t.tgname, t.tgisinternal, t.tgenabled, t.tgtype,
       co.conname, co.contype, pn.nspname, p.proname
FROM pg_catalog.pg_trigger t
JOIN pg_catalog.pg_class c ON c.oid = t.tgrelid
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
JOIN pg_catalog.pg_proc p ON p.oid = t.tgfoid
JOIN pg_catalog.pg_namespace pn ON pn.oid = p.pronamespace
LEFT JOIN pg_catalog.pg_constraint co ON co.oid = t.tgconstraint
WHERE n.nspname = 'public'
ORDER BY c.relname, co.conname, p.proname;

SELECT 'rule' AS object_kind, c.relname, r.rulename AS object_name
FROM pg_catalog.pg_rewrite r
JOIN pg_catalog.pg_class c ON c.oid = r.ev_class
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
UNION ALL
SELECT 'policy', c.relname, p.polname
FROM pg_catalog.pg_policy p
JOIN pg_catalog.pg_class c ON c.oid = p.polrelid
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
UNION ALL
SELECT 'inheritance', child.relname, parent.relname
FROM pg_catalog.pg_inherits i
JOIN pg_catalog.pg_class child ON child.oid = i.inhrelid
JOIN pg_catalog.pg_class parent ON parent.oid = i.inhparent
JOIN pg_catalog.pg_namespace n ON n.oid = child.relnamespace
JOIN pg_catalog.pg_namespace pn ON pn.oid = parent.relnamespace
WHERE n.nspname = 'public' OR pn.nspname = 'public';

SELECT 'function' AS object_kind, p.proname AS object_name
FROM pg_catalog.pg_proc p JOIN pg_catalog.pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname = 'public'
UNION ALL
SELECT 'operator', o.oprname
FROM pg_catalog.pg_operator o JOIN pg_catalog.pg_namespace n ON n.oid = o.oprnamespace
WHERE n.nspname = 'public'
UNION ALL
SELECT 'unexpected type', t.typname
FROM pg_catalog.pg_type t JOIN pg_catalog.pg_namespace n ON n.oid = t.typnamespace
WHERE n.nspname = 'public' AND NOT (
    (t.typtype = 'c' AND EXISTS (
        SELECT 1 FROM pg_catalog.pg_class c
        WHERE c.oid = t.typrelid AND c.reltype = t.oid
          AND c.relnamespace = n.oid AND c.relkind = 'r'
          AND c.relname IN ('alembic_version','conversations','messages')
    )) OR EXISTS (
        SELECT 1 FROM pg_catalog.pg_type base
        JOIN pg_catalog.pg_class c ON c.oid = base.typrelid AND c.reltype = base.oid
        WHERE base.typarray = t.oid AND t.typelem = base.oid AND base.typtype = 'c'
          AND c.relnamespace = n.oid AND c.relkind = 'r'
          AND c.relname IN ('alembic_version','conversations','messages')
    )
)
UNION ALL
SELECT 'event trigger', e.evtname FROM pg_catalog.pg_event_trigger e;

SELECT n.nspname, pg_catalog.pg_get_userbyid(n.nspowner), n.nspacl,
       pg_catalog.pg_get_userbyid(d.datdba), d.datacl
FROM pg_catalog.pg_namespace n
CROSS JOIN pg_catalog.pg_database d
WHERE n.nspname = 'public' AND d.datname = pg_catalog.current_database();

SELECT r.rolname, r.rolsuper,
       pg_catalog.has_schema_privilege(r.oid, n.oid, 'CREATE') AS can_create,
       pg_catalog.has_schema_privilege(r.oid, n.oid, 'USAGE') AS can_use,
       pg_catalog.has_database_privilege(r.oid, d.oid, 'CONNECT') AS can_connect,
       pg_catalog.has_database_privilege(r.oid, d.oid, 'TEMP') AS can_create_temp
FROM pg_catalog.pg_roles r
CROSS JOIN pg_catalog.pg_namespace n
CROSS JOIN pg_catalog.pg_database d
WHERE r.rolcanlogin AND n.nspname = 'public'
  AND d.datname = pg_catalog.current_database()
ORDER BY r.rolname;

SELECT g.grantee, g.privilege_type, g.is_grantable, r.rolname AS member_login
FROM pg_catalog.pg_namespace n
CROSS JOIN LATERAL pg_catalog.aclexplode(
    COALESCE(n.nspacl, pg_catalog.acldefault('n', n.nspowner))
) g
LEFT JOIN pg_catalog.pg_roles r
  ON r.rolcanlogin AND CASE WHEN g.grantee = 0 THEN true
                           ELSE pg_catalog.pg_has_role(r.oid, g.grantee, 'MEMBER') END
WHERE n.nspname = 'public' AND g.privilege_type = 'CREATE'
ORDER BY g.grantee, r.rolname;
```

Require exactly the three expected permanent, ordinary heap tables with all flags false. Require no rules, policies, inheritance, unexpected namespace objects or event triggers. Require exactly the four enabled internal referential-integrity triggers per expected FK, using only pg_catalog RI_FKey_check_ins and RI_FKey_check_upd on the referencing table and RI_FKey_noaction_del and RI_FKey_noaction_upd on the referenced table. Their type masks are 5, 17, 9 and 17 respectively. Verify CREATE grants and login membership against the approved ownership model, including the database owner when public is owned by pg_database_owner. PUBLIC CREATE, unexplained grants, unknown owners, or inability to exclude other DDL during the window are stopping conditions. A point-in-time zero session count alone cannot establish exclusivity.

### Batch 3 — definitions and collision inventory

```sql
SELECT c.relname, a.attname, pg_catalog.format_type(a.atttypid, a.atttypmod),
       a.attnotnull, pg_catalog.pg_get_expr(d.adbin, d.adrelid)
FROM pg_catalog.pg_class c
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
JOIN pg_catalog.pg_attribute a ON a.attrelid = c.oid
LEFT JOIN pg_catalog.pg_attrdef d ON d.adrelid = c.oid AND d.adnum = a.attnum
WHERE n.nspname = 'public' AND c.relkind = 'r' AND a.attnum > 0 AND NOT a.attisdropped
ORDER BY c.relname, a.attname;

SELECT c.relname, co.conname, co.contype,
       CASE WHEN co.contype <> 'f' THEN pg_catalog.pg_get_constraintdef(co.oid, true) END,
       co.convalidated, co.condeferrable, co.condeferred,
       a.attname, pg_catalog.cardinality(co.conkey), fn.nspname, fc.relname,
       ARRAY(SELECT fa.attname FROM pg_catalog.unnest(co.conkey) WITH ORDINALITY k(attnum, pos)
             JOIN pg_catalog.pg_attribute fa ON fa.attrelid = c.oid AND fa.attnum = k.attnum
             ORDER BY k.pos),
       ARRAY(SELECT fa.attname FROM pg_catalog.unnest(co.confkey) WITH ORDINALITY k(attnum, pos)
             JOIN pg_catalog.pg_attribute fa ON fa.attrelid = fc.oid AND fa.attnum = k.attnum
             ORDER BY k.pos),
       co.confmatchtype, co.confupdtype, co.confdeltype
FROM pg_catalog.pg_constraint co
JOIN pg_catalog.pg_class c ON c.oid = co.conrelid
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN pg_catalog.pg_class fc ON fc.oid = co.confrelid
LEFT JOIN pg_catalog.pg_namespace fn ON fn.oid = fc.relnamespace
LEFT JOIN pg_catalog.pg_attribute a
  ON a.attrelid = c.oid AND a.attnum = co.conkey[1] AND co.contype = 'n'
WHERE n.nspname = 'public'
ORDER BY c.relname, co.conname;

SELECT t.relname, i.relname, x.indisunique, x.indisprimary,
       x.indisvalid, x.indisready, x.indislive,
       pg_catalog.pg_get_indexdef(i.oid), pg_catalog.pg_get_expr(x.indpred, x.indrelid)
FROM pg_catalog.pg_index x
JOIN pg_catalog.pg_class t ON t.oid = x.indrelid
JOIN pg_catalog.pg_class i ON i.oid = x.indexrelid
JOIN pg_catalog.pg_namespace n ON n.oid = t.relnamespace
WHERE n.nspname = 'public'
ORDER BY t.relname, i.relname;

SELECT c.relname, c.relkind
FROM pg_catalog.pg_class c
JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relname IN ('uq_messages_idempotency_key', 'uq_messages_generation_sequence',
                    'uq_messages_conversation_processing', 'ix_messages_generation_head')
ORDER BY c.relname;
```

Compare the full row inventories byte-for-byte where textual against the appropriate `_COLUMNS`, `_CONSTRAINTS`, `_NOT_NULL`, and `_INDEXES` definitions or their `_0003` variants in `backend/tests/schema_guard.py` at the pinned source fingerprints. For 0002 also compare with the frozen baseline in `backend/alembic/versions/0003_generation_queue.py`. Require all index validity, readiness and liveness flags true. Require both FKs validated and immediate, with the single ordered mapping messages.conversation_id → public.conversations.id and messages.in_reply_to_message_id → public.messages.id, and match/update/delete codes s/a/a. At 0002 require no collisions. At 0003 require exactly the four reviewed indexes. Stop on additional rows or deparse drift.

### Batch 4 — revision and counts

Only after the complete catalog matches one expected inventory, read:

```sql
SELECT version_num FROM ONLY public.alembic_version;
SELECT (SELECT pg_catalog.count(*) FROM ONLY public.conversations),
       (SELECT pg_catalog.count(*) FROM ONLY public.messages);
ROLLBACK;
```

Require one revision row corresponding to the catalog and counts (0,0). Only strict 0002 qualifies for the write phase. Strict 0003 at initial preflight ends the attempt with current-state evidence. Use a fresh invocation for each postflight.

## Scoped write and regression setup for review

- Start from a clean child environment in backend with the existing venv, `PYTHONDONTWRITEBYTECODE=1`, `PYTHON_DOTENV_DISABLED=1`, `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`, and a synthetic `GROQ_API_KEY`. The installed dotenv honored the switch in an in-memory test. Alembic's static URL is blank. Use a hidden local password prompt and render the SQLAlchemy URL with percent encoding, then parse it back and validate all target fields and an empty query. Keep it only in the appropriate child process, `DATABASE_URL` for Alembic or `TEST_DATABASE_URL` for pytest. Exclude the other URL. Use an external deadline of 120 seconds for Alembic and 900 seconds for serial pytest, including credential entry. Capture diagnostics privately for redaction before reporting. End the sequence on any timeout or indeterminate exit.
- Pin the effective application path to pg_catalog then public, with public as the explicit startup search path so current_schema() is public and the reviewed unqualified FK deparse remains compatible. Connection settings are `connect_timeout=5` and `options=-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000`. Use these settings for all three client paths. The fixture has explicit libpq options, so PGOPTIONS alone cannot enforce this. A process-scoped SQLAlchemy dialect connect hook is proposed for review. At every real connection validate driver, host, port, database and login before setting the options, reject additional routing parameters, and gate the connection before it reaches Alembic, the fixture or workers. A raw session probe must verify actual identity, public as current schema, exactly {pg_catalog,public} as effective schemas, timeouts, and no temp namespace, then roll back its probe transaction. Keep the fixture's three-second statement and one-second lock limits. Review and validate the exact launcher offline before live approval.
- For provider isolation keep fake and mocked clients in the tests and deny real Groq calls. Proposed fail-closed process controls are an egress restriction to 127.0.0.1:5433 for PostgreSQL, permitting the local socketpair and in-process HTTP used by the suite, plus validation of native psycopg connection arguments before any libpq call. Python socket auditing alone does not enforce policy on native libpq. Confirm a working restriction under existing permissions before approval. No privilege changes or external sends are in scope.
- Run the Alembic command once and require a fresh strict 0003 read-only postflight with zero rows. Then run the requested serial pytest command once. Confirm final strict 0003, zero rows, no competing sessions or surviving test workers, and the exact clean-index source checkpoint. Record actual pytest counts, warnings, and AC1–AC5 evidence, with fresh-chain and legacy migration/rollback evidence pending unless separate disposable targets are approved.

The live launcher, exclusive window and credential-entry route are pending. Do not treat the SQL review package as a live-run approval.


## Offline launcher check

**Database connection settings — PASS.** The actual Alembic entry point, pytest fixture, and worker engine each reached an intercepted psycopg connection boundary. All three resolved to `postgresql+psycopg`, `127.0.0.1:5433/personal_ai_brain_test`, and login `personal_ai_app`. A process-scoped SQLAlchemy Engine `do_connect` listener checked the driver and exact connection target, rejected extra routing parameters, and supplied `connect_timeout=5` and `options=-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000` before the intercepted call. This replaced the fixture's explicit options without editing source. The explicit public path uses PostgreSQL's implicit pg_catalog precedence. Actual effective schemas remain a preflight check. Alembic used DATABASE_URL, then the fixture and worker used the query-free TEST_DATABASE_URL with that migration variable cleared. All credentials were synthetic.

**Provider isolation with local test transport — FAIL in the managed launcher.** The real Groq SDK request was denied by a Python socket audit hook before DNS. A mocked SDK request through HTTPX MockTransport and an in-process HTTPX request through WSGITransport passed. The Windows socketpair timed out after two seconds despite allowing loopback in the hook. An initial unbounded probe was interrupted before the bounded exercise. The existing ASGI test transport is consequently still unverified with this guard. Native libpq was intercepted. The Python socket hook covers neither native libpq nor OS-wide egress.

The remaining offline blocker is demonstrating the guarded local transport in an approved environment where socketpair works. The earlier ordinary-terminal diagnostic predates this guard. The exercise made no database or live provider contact and involved no real credentials, source changes, or full-suite run. The exclusive live window and conditional execution remain gated.

## Guarded ASGI smoke test

**PASS.** In ordinary Windows PowerShell from backend, the existing venv ran `tests/test_health.py::test_health_endpoint_returns_ok` with the preceding socket audit policy, dotenv disabled, synthetic Groq configuration, both database URLs unset, and psycopg.connect blocked before libpq. A 30-second parent watchdog bounded the child. The harness entered the existing test's TestClient as a context manager, exercised its GET /api/v1/health assertions, and completed normal lifespan teardown. No outbound attempt was denied or observed by the hook. Exit 0, one pass in 1.76 seconds, and one Starlette HTTPX deprecation warning.

This establishes guarded ASGI transport in ordinary PowerShell. The database connection and real-provider denial checks were reused from the prior offline exercise. The database was never contacted. Return to Ayush for conditional live approval and isolated target exclusivity confirmation.

Exact smoke child executed with the existing venv Python using `-E -B -u -c` under the 30-second subprocess timeout:

```python
import os
import sys
from contextlib import ExitStack

for key in tuple(os.environ):
    if key.upper().startswith(("PG", "GROQ", "ALEMBIC", "PYTEST")) or key.upper() in {
        "DATABASE_URL", "TEST_DATABASE_URL", "HTTP_PROXY", "HTTPS_PROXY", "ALL_PROXY"
    }:
        del os.environ[key]
os.environ.update(PYTHON_DOTENV_DISABLED="1", GROQ_API_KEY="synthetic-offline",
                  PYTEST_DISABLE_PLUGIN_AUTOLOAD="1")
denied = []

def audit(name, args):
    if name == "socket.connect":
        address = args[1]
        if isinstance(address, tuple) and address[0] in {"127.0.0.1", "::1"}:
            return
    elif name == "socket.getaddrinfo":
        if args[0] in {None, "127.0.0.1", "::1", "localhost"}:
            return
    elif name not in {"socket.gethostbyname", "socket.gethostbyaddr", "socket.sendto", "socket.sendmsg"}:
        return
    denied.append(name)
    raise PermissionError("Outbound network denied")

sys.addaudithook(audit)
import psycopg
import pytest

def deny_db(*args, **kwargs):
    raise AssertionError("Unexpected database connection")

psycopg.connect = deny_db

class Lifespan:
    @pytest.hookimpl(hookwrapper=True)
    def pytest_runtest_call(self, item):
        client_class = item.module.TestClient
        with ExitStack() as stack:
            def scoped_client(*args, **kwargs):
                print("STEP TestClient startup", flush=True)
                client = stack.enter_context(client_class(*args, **kwargs))
                print("STEP guarded ASGI request and response", flush=True)
                return client

            item.module.TestClient = scoped_client
            try:
                yield
                print("STEP TestClient teardown", flush=True)
            finally:
                item.module.TestClient = client_class
        print("STEP teardown complete", flush=True)

result = pytest.main(["-q", "-s", "-p", "no:cacheprovider",
                     "tests/test_health.py::test_health_endpoint_returns_ok"], plugins=[Lifespan()])
if denied:
    raise SystemExit("Unexpected outbound attempt")
raise SystemExit(result)
```

## Consolidated launcher and execution status

The literal launcher below combines the existing database arguments and socket guard with a pre-libpq routing gate and a session probe. The offline join check used a fabricated driver connection. It confirmed that the fixture's supplied options are replaced by the pinned options, that five wrong routing inputs are rejected before the native call, that a matching session is returned only after rollback, and that thirteen single-field session mismatches close the connection. The SQL batch review, Groq denial evidence, and ordinary PowerShell ASGI pass above were reused.

In ordinary Windows PowerShell from backend, invoke the existing venv Python with `-E -B -u`, the literal launcher path, and one phase argument. Each phase uses a dedicated child and one deadline, including hidden local password entry. For `read-only`, enter the pinned SQL batches in order in the same psql session, compare each result, finish with ROLLBACK, and quit. Explicit approval and an exclusive window are prerequisites. Start `upgrade` only after the exact empty 0002 preflight, and only once. Start `regression` only after a fresh exact 0003 and zero-row postflight. Use a final `read-only` invocation to confirm schema, counts, and quiescence after the regression. Preserve the source checkpoint and stop after a mismatch, failure or uncertain result.

**Execution status:** The exclusive test window has not been confirmed at execution time. No credentials were entered and no database connection, migration, regression, or live provider request occurred. AC1–AC5 receive no new live evidence. The fresh chain, legacy preservation and rollback evidence remain pending.

```python
"""Run from backend in ordinary Windows PowerShell with the pinned SQL batches."""
import getpass
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import warnings

TARGET = dict(host="127.0.0.1", port="5433", dbname="personal_ai_brain_test",
              user="personal_ai_app")
OPTIONS = "-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000"
DEADLINE = {"read-only": 180, "upgrade": 120, "regression": 900}
PSQL = r"C:\Program Files\PostgreSQL\19\bin\psql.exe"
PROBE = """
SELECT pg_catalog.current_database(), session_user, current_user,
       pg_catalog.host(pg_catalog.inet_server_addr()), pg_catalog.inet_server_port(),
       pg_catalog.current_setting('server_version_num')::pg_catalog.int4,
       pg_catalog.current_schema(), pg_catalog.current_schemas(true),
       pg_catalog.current_setting('search_path'), pg_catalog.current_setting('lock_timeout'),
       pg_catalog.current_setting('statement_timeout'), pg_catalog.pg_my_temp_schema(),
       pg_catalog.current_setting('transaction_read_only')
"""
STOP = "STOP: isolated launcher control or execution failed"

def install_socket_guard():
    denied = []
    def audit(name, args):
        if name == "socket.connect":
            address = args[1]
            if isinstance(address, tuple) and address[0] in {"127.0.0.1", "::1"}:
                return
        elif name == "socket.getaddrinfo":
            if args[0] in {None, "127.0.0.1", "::1", "localhost"}:
                return
        elif name not in {"socket.gethostbyname", "socket.gethostbyaddr", "socket.sendto", "socket.sendmsg"}:
            return
        denied.append(name)
        raise PermissionError("Outbound network denied")
    sys.addaudithook(audit)
    return denied

def constrain(dialect, conn_rec, args, params):
    if (dialect.name, dialect.driver) != ("postgresql", "psycopg") or args:
        raise RuntimeError(STOP)
    if set(params) - (TARGET.keys() | {"password", "context", "options", "connect_timeout"}):
        raise RuntimeError(STOP)
    if any(str(params.get(k)) != value for k, value in TARGET.items()):
        raise RuntimeError(STOP)
    params.update(options=OPTIONS, connect_timeout=5)

def guarded_connect(native_connect, args, params):
    expected = {**TARGET, "options": OPTIONS, "connect_timeout": "5"}
    if args or set(params) - (expected.keys() | {"password", "context"}):
        raise RuntimeError(STOP)
    if not params.get("password") or any(str(params.get(k)) != v for k, v in expected.items()):
        raise RuntimeError(STOP)
    connection = native_connect(**params)
    try:
        with connection.cursor() as cursor:
            cursor.execute(PROBE)
            (db, login, role, host, port, version, schema, schemas, path,
             lock, statement, temp, read_only), = cursor.fetchall()
        if ((db, login, role, host, port) !=
            (TARGET["dbname"], TARGET["user"], TARGET["user"], TARGET["host"], int(TARGET["port"]))
            or not 190000 <= version < 200000
            or (schema, schemas, path, lock, statement, temp, read_only) !=
            ("public", ["pg_catalog", "public"], "public", "1s", "3s", 0, "off")):
            raise RuntimeError(STOP)
        connection.rollback()
    except BaseException:
        connection.close()
        raise
    return connection

def run_child(phase):
    if not sys.stdin.isatty():
        raise RuntimeError("STOP: hidden local console required")
    if (set(k for k in os.environ if k.upper().startswith("PG")) !=
        {"PGCONNECT_TIMEOUT", "PGPASSFILE", "PGSERVICEFILE"}
        or os.environ.get("PYTHON_DOTENV_DISABLED") != "1"
        or os.environ.get("GROQ_API_KEY") != "synthetic-offline"
        or os.environ.get("PGCONNECT_TIMEOUT") != "5"
        or any(Path(os.environ[k]).exists() for k in ("PGPASSFILE", "PGSERVICEFILE"))
        or any(k in os.environ for k in ("DATABASE_URL", "TEST_DATABASE_URL"))):
        raise RuntimeError(STOP)
    denied = install_socket_guard()
    import psycopg
    from alembic.config import Config
    from sqlalchemy import event
    from sqlalchemy.engine import Engine, URL, make_url

    if Config("alembic.ini").get_main_option("sqlalchemy.url"):
        raise RuntimeError(STOP)
    native_connect = psycopg.connect
    psycopg.connect = lambda *args, **params: guarded_connect(native_connect, args, params)
    event.listen(Engine, "do_connect", constrain)

    with warnings.catch_warnings():
        warnings.simplefilter("error", getpass.GetPassWarning)
        password = getpass.getpass("Isolated personal_ai_app password: ")
    if not password:
        raise RuntimeError(STOP)

    url = URL.create("postgresql+psycopg", username=TARGET["user"], password=password,
                     host=TARGET["host"], port=int(TARGET["port"]), database=TARGET["dbname"])
    encoded = url.render_as_string(hide_password=False)
    if make_url(encoded) != url or url.query:
        raise RuntimeError(STOP)
    key = "DATABASE_URL" if phase == "upgrade" else "TEST_DATABASE_URL"
    os.environ[key] = encoded
    del password, url, encoded
    try:
        if phase == "upgrade":
            from alembic import command
            from app.config import load_settings
            if load_settings().database_url != os.environ[key]:
                raise RuntimeError(STOP)
            command.upgrade(Config("alembic.ini"), "0003_generation_queue")
            return int(bool(denied))
        import pytest
        result = int(pytest.main(["-q", "-x", "tests"]))
        return result or int(bool(denied))
    finally:
        os.environ.pop(key, None)

def main():
    if len(sys.argv) == 3 and sys.argv[1] == "--child" and sys.argv[2] in {"upgrade", "regression"}:
        try:
            return run_child(sys.argv[2])
        except BaseException as error:
            print(f"{STOP} ({type(error).__name__})", file=sys.stderr)
            return 1
    if len(sys.argv) != 2 or sys.argv[1] not in DEADLINE or not sys.stdin.isatty():
        print("STOP: select one approved phase from a local console")
        return 1
    phase = sys.argv[1]
    if Path.cwd().name.casefold() != "backend" or not Path("alembic.ini").is_file():
        print("STOP: launch from backend")
        return 1
    env = {key: os.environ[key] for key in
           ("SYSTEMROOT", "WINDIR", "SYSTEMDRIVE", "COMSPEC", "TEMP", "TMP")
           if key in os.environ}
    env.update(PYTHON_DOTENV_DISABLED="1", PYTEST_DISABLE_PLUGIN_AUTOLOAD="1",
               GROQ_API_KEY="synthetic-offline", PGCONNECT_TIMEOUT="5", PSQL_HISTORY="NUL")
    if phase == "read-only":
        env["PGOPTIONS"] = ("-c default_transaction_read_only=on -c search_path=pg_catalog "
                            "-c lock_timeout=1000 -c statement_timeout=3000")
    with tempfile.TemporaryDirectory(prefix="brain-pg-empty-") as empty:
        env.update(APPDATA=empty, LOCALAPPDATA=empty, HOME=empty, USERPROFILE=empty,
                   PGPASSFILE=str(Path(empty) / "no-passfile"),
                   PGSERVICEFILE=str(Path(empty) / "no-servicefile"))
        command = [sys.executable, "-E", "-B", "-u", str(Path(__file__).resolve()), "--child", phase]
        # Launch psql directly so the watchdog owns and reaps the actual client.
        if phase == "read-only":
            command = [PSQL, "-X", "-W", "-v", "ON_ERROR_STOP=1",
                       "-h", TARGET["host"], "-p", TARGET["port"], "-U", TARGET["user"],
                       "-d", TARGET["dbname"]]
        try:
            if phase == "read-only":
                return subprocess.run(command, env=env, timeout=DEADLINE[phase]).returncode
            result = subprocess.run(command, env=env, timeout=DEADLINE[phase],
                                    stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
            for line in result.stdout.decode("utf-8", errors="replace").splitlines():
                line = line.strip()
                if (re.fullmatch(r"STOP: isolated launcher control or execution failed \([A-Za-z0-9_]+\)", line)
                    or re.fullmatch(r"FAILED tests/[\w./:\[\]-]+(?: - .*)?", line)
                    or re.fullmatch(r"(?:\d+ (?:passed|failed|skipped|errors?|warnings?)(?:, )?)+ in [\d.]+s", line)):
                    print(line.split(" - ", 1)[0])
                elif "StarletteDeprecationWarning" in line:
                    print("Warning: StarletteDeprecationWarning")
            print(f"{phase} exit {result.returncode}")
            return result.returncode
        except subprocess.TimeoutExpired:
            print(f"STOP: {phase} exceeded its deadline; client terminated")
            return 124

if __name__ == "__main__":
    raise SystemExit(main())
```

## Live attempt stopped

Ayush's terminal screenshot shows that the read-only client exceeded its deadline. It also shows two later upgrade invocations stopping after the hidden prompt with a sanitized ModuleNotFoundError and exit 1. The screenshot contains no successful preflight closure, migration success, or regression evidence.

An offline import-path probe reproduced that psycopg, SQLAlchemy, and alembic.config are available, but app is unavailable when the external launcher directory is the script import root. Explicitly adding the backend working directory made app discoverable. The launcher imports app.config before it dispatches Alembic, which accounts for the observed failure without treating the screenshot as independent evidence of database state. The smallest proposed launcher correction is to verify the backend source directory and add it to the child Python import path before the application import. The pinned launcher was not modified or rerun. The database revision remains independently unverified. Stop conditions apply. No schema, cleanup, or AC1–AC5 acceptance evidence was obtained.

## Corrected launcher and conditional retry

The previous local launcher path now stops immediately. The corrected launcher is at `C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_launcher_corrected.py`, SHA-256 `EBD8EA005549C7C8422692F1EE15E2B4E09D9608036E974F76FF836A08DA2C1A`. Its actual child verifies the backend path and files, places the backend first on sys.path, and resolves and imports app.config before any live password prompt. The read-only timeout is 600 seconds and psql launches with its pager off. The four SQL batches retain their exact content and ordering.

Ordinary PowerShell commands from backend:

```powershell
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_launcher_corrected.py' offline-upgrade
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_launcher_corrected.py' offline-collect
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_launcher_corrected.py' read-only
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_launcher_corrected.py' upgrade
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_launcher_corrected.py' regression
```

The offline upgrade reached Alembic and the validated routing gate, emitted OfflineDispatchReached and exited 1 as intended before opening any connection. The offline pytest child collected 306 tests and exited 0 with one Starlette deprecation warning. Synthetic pytest summaries verified results longer than one minute and all requested skip, deselection, xfail and xpass counts. All 34 source fingerprints match. The five additional untracked workspace files are four SQL batch copies and the prior worksheet. Their text matches the reviewed artifacts, ignoring line endings and terminal whitespace. They were preserved.

**First live blocker:** fresh exclusive-window confirmation and local hidden password entry are still needed for the fresh read-only preflight. From backend, the existing `batch-1.sql` through `batch-4.sql` can be loaded one at a time via psql with `\i batch-1.sql` and subsequent numbers, checking each batch before proceeding in the same transaction. Only a completed exact empty 0002 preflight permits a single upgrade. Exact 0003 and zero rows must be established independently before regression and again at final postflight. No live connection, migration, or regression was made in this correction. Fresh chain and legacy preservation or rollback evidence remain pending.

```python
"""Run from backend in ordinary Windows PowerShell with the pinned SQL batches."""
import getpass
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import warnings

TARGET = dict(host="127.0.0.1", port="5433", dbname="personal_ai_brain_test",
              user="personal_ai_app")
OPTIONS = "-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000"
EXPECTED_BACKEND = Path(r"C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend")
DEADLINE = {"read-only": 600, "upgrade": 120, "regression": 900,
            "offline-upgrade": 120, "offline-collect": 120}
SUMMARY = re.compile(
    r"(?:\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?),? )*"
    r"\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?) "
    r"in [\d.]+s(?: \(\d+:\d{2}:\d{2}\))?"
)
COLLECTION = re.compile(
    r"\d+(?:/\d+)? tests? collected(?:, \d+ deselected)? in [\d.]+s"
    r"(?: \(\d+:\d{2}:\d{2}\))?"
)

class OfflineDispatchReached(RuntimeError):
    pass

def offline_native_connect(**params):
    raise OfflineDispatchReached("Validated native routing reached; no connection opened")
PSQL = r"C:\Program Files\PostgreSQL\19\bin\psql.exe"
PROBE = """
SELECT pg_catalog.current_database(), session_user, current_user,
       pg_catalog.host(pg_catalog.inet_server_addr()), pg_catalog.inet_server_port(),
       pg_catalog.current_setting('server_version_num')::pg_catalog.int4,
       pg_catalog.current_schema(), pg_catalog.current_schemas(true),
       pg_catalog.current_setting('search_path'), pg_catalog.current_setting('lock_timeout'),
       pg_catalog.current_setting('statement_timeout'), pg_catalog.pg_my_temp_schema(),
       pg_catalog.current_setting('transaction_read_only')
"""
STOP = "STOP: isolated launcher control or execution failed"

def install_socket_guard():
    denied = []
    def audit(name, args):
        if name == "socket.connect":
            address = args[1]
            if isinstance(address, tuple) and address[0] in {"127.0.0.1", "::1"}:
                return
        elif name == "socket.getaddrinfo":
            if args[0] in {None, "127.0.0.1", "::1", "localhost"}:
                return
        elif name not in {"socket.gethostbyname", "socket.gethostbyaddr", "socket.sendto", "socket.sendmsg"}:
            return
        denied.append(name)
        raise PermissionError("Outbound network denied")
    sys.addaudithook(audit)
    return denied

def constrain(dialect, conn_rec, args, params):
    if (dialect.name, dialect.driver) != ("postgresql", "psycopg") or args:
        raise RuntimeError(STOP)
    if set(params) - (TARGET.keys() | {"password", "context", "options", "connect_timeout"}):
        raise RuntimeError(STOP)
    if any(str(params.get(k)) != value for k, value in TARGET.items()):
        raise RuntimeError(STOP)
    params.update(options=OPTIONS, connect_timeout=5)

def guarded_connect(native_connect, args, params):
    expected = {**TARGET, "options": OPTIONS, "connect_timeout": "5"}
    if args or set(params) - (expected.keys() | {"password", "context"}):
        raise RuntimeError(STOP)
    if not params.get("password") or any(str(params.get(k)) != v for k, v in expected.items()):
        raise RuntimeError(STOP)
    connection = native_connect(**params)
    try:
        with connection.cursor() as cursor:
            cursor.execute(PROBE)
            (db, login, role, host, port, version, schema, schemas, path,
             lock, statement, temp, read_only), = cursor.fetchall()
        if ((db, login, role, host, port) !=
            (TARGET["dbname"], TARGET["user"], TARGET["user"], TARGET["host"], int(TARGET["port"]))
            or not 190000 <= version < 200000
            or (schema, schemas, path, lock, statement, temp, read_only) !=
            ("public", ["pg_catalog", "public"], "public", "1s", "3s", 0, "off")):
            raise RuntimeError(STOP)
        connection.rollback()
    except BaseException:
        connection.close()
        raise
    return connection

def run_child(phase):
    offline = phase in {"offline-upgrade", "offline-collect"}
    if not offline and not sys.stdin.isatty():
        raise RuntimeError("STOP: hidden local console required")
    if (set(k for k in os.environ if k.upper().startswith("PG")) !=
        {"PGCONNECT_TIMEOUT", "PGPASSFILE", "PGSERVICEFILE"}
        or os.environ.get("PYTHON_DOTENV_DISABLED") != "1"
        or os.environ.get("GROQ_API_KEY") != "synthetic-offline"
        or os.environ.get("PGCONNECT_TIMEOUT") != "5"
        or any(Path(os.environ[k]).exists() for k in ("PGPASSFILE", "PGSERVICEFILE"))
        or any(k in os.environ for k in ("DATABASE_URL", "TEST_DATABASE_URL"))):
        raise RuntimeError(STOP)
    denied = install_socket_guard()
    import psycopg
    from alembic.config import Config
    from sqlalchemy import event
    from sqlalchemy.engine import Engine, URL, make_url

    if Config("alembic.ini").get_main_option("sqlalchemy.url"):
        raise RuntimeError(STOP)
    backend = Path.cwd().resolve(strict=True)
    if backend != EXPECTED_BACKEND.resolve(strict=True):
        raise RuntimeError(STOP)
    config_path = backend / "app" / "config.py"
    for path in (config_path, backend / "alembic" / "env.py",
                 backend / "tests" / "conftest.py"):
        if not path.is_file() or not path.resolve().is_relative_to(backend):
            raise RuntimeError(STOP)
    sys.path.insert(0, str(backend))
    from importlib.util import find_spec
    spec = find_spec("app.config")
    if spec is None or spec.origin is None or Path(spec.origin).resolve() != config_path:
        raise RuntimeError(STOP)
    from app.config import load_settings

    native_connect = offline_native_connect if offline else psycopg.connect
    psycopg.connect = lambda *args, **params: guarded_connect(native_connect, args, params)
    event.listen(Engine, "do_connect", constrain)

    if offline:
        password = "synthetic-offline"
    else:
        with warnings.catch_warnings():
            warnings.simplefilter("error", getpass.GetPassWarning)
            password = getpass.getpass("Isolated personal_ai_app password: ")
    if not password:
        raise RuntimeError(STOP)

    url = URL.create("postgresql+psycopg", username=TARGET["user"], password=password,
                     host=TARGET["host"], port=int(TARGET["port"]), database=TARGET["dbname"])
    encoded = url.render_as_string(hide_password=False)
    if make_url(encoded) != url or url.query:
        raise RuntimeError(STOP)
    upgrading = phase in {"upgrade", "offline-upgrade"}
    key = "DATABASE_URL" if upgrading else "TEST_DATABASE_URL"
    os.environ[key] = encoded
    del password, url, encoded
    try:
        if upgrading:
            from alembic import command
            if load_settings().database_url != os.environ[key]:
                raise RuntimeError(STOP)
            command.upgrade(Config("alembic.ini"), "0003_generation_queue")
            return int(bool(denied))
        import pytest
        args = ["-q", "-x", "tests"]
        if phase == "offline-collect":
            args += ["--collect-only", "-p", "no:cacheprovider"]
        result = int(pytest.main(args))
        return result or int(bool(denied))
    finally:
        os.environ.pop(key, None)

def main():
    if len(sys.argv) == 3 and sys.argv[1] == "--child" and sys.argv[2] in set(DEADLINE) - {"read-only"}:
        try:
            return run_child(sys.argv[2])
        except BaseException as error:
            print(f"{STOP} ({type(error).__name__})", file=sys.stderr)
            return 1
    if len(sys.argv) != 2 or sys.argv[1] not in DEADLINE or (
        sys.argv[1] not in {"offline-upgrade", "offline-collect"} and not sys.stdin.isatty()
    ):
        print("STOP: select one approved phase from a local console")
        return 1
    phase = sys.argv[1]
    if Path.cwd().resolve() != EXPECTED_BACKEND.resolve() or not Path("alembic.ini").is_file():
        print("STOP: launch from backend")
        return 1
    env = {key: os.environ[key] for key in
           ("SYSTEMROOT", "WINDIR", "SYSTEMDRIVE", "COMSPEC", "TEMP", "TMP")
           if key in os.environ}
    env.update(PYTHON_DOTENV_DISABLED="1", PYTEST_DISABLE_PLUGIN_AUTOLOAD="1",
               GROQ_API_KEY="synthetic-offline", PGCONNECT_TIMEOUT="5", PSQL_HISTORY="NUL")
    if phase == "read-only":
        env["PGOPTIONS"] = ("-c default_transaction_read_only=on -c search_path=pg_catalog "
                            "-c lock_timeout=1000 -c statement_timeout=3000")
    with tempfile.TemporaryDirectory(prefix="brain-pg-empty-") as empty:
        env.update(APPDATA=empty, LOCALAPPDATA=empty, HOME=empty, USERPROFILE=empty,
                   PGPASSFILE=str(Path(empty) / "no-passfile"),
                   PGSERVICEFILE=str(Path(empty) / "no-servicefile"))
        command = [sys.executable, "-E", "-B", "-u", str(Path(__file__).resolve()), "--child", phase]
        # Launch psql directly so the watchdog owns and reaps the actual client.
        if phase == "read-only":
            command = [PSQL, "-X", "-W", "-v", "ON_ERROR_STOP=1", "-P", "pager=off",
                       "-h", TARGET["host"], "-p", TARGET["port"], "-U", TARGET["user"],
                       "-d", TARGET["dbname"]]
        try:
            if phase == "read-only":
                return subprocess.run(command, env=env, timeout=DEADLINE[phase]).returncode
            result = subprocess.run(command, env=env, timeout=DEADLINE[phase],
                                    stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
            for line in result.stdout.decode("utf-8", errors="replace").splitlines():
                line = line.strip()
                if (re.fullmatch(r"STOP: isolated launcher control or execution failed \([A-Za-z0-9_]+\)", line)
                    or re.fullmatch(r"FAILED tests/[\w./:\[\]-]+(?: - .*)?", line)
                    or SUMMARY.fullmatch(line) or COLLECTION.fullmatch(line)):
                    print(line.split(" - ", 1)[0])
                elif "StarletteDeprecationWarning" in line:
                    print("Warning: StarletteDeprecationWarning")
            print(f"{phase} exit {result.returncode}")
            return result.returncode
        except subprocess.TimeoutExpired:
            print(f"STOP: {phase} exceeded its deadline; client terminated")
            return 124

if __name__ == "__main__":
    raise SystemExit(main())
```

## Corrected preflight stop point

Ayush supplied the four-batch transcript and the launch screenshot. The screenshot identifies the checkout copy of the corrected launcher, invoked with the existing backend venv and read-only phase. Both the checkout copy and the restored external launcher matched the pinned SHA-256. The four SQL files named by the transcript matched the pinned batch text, allowing line-ending and terminal whitespace differences.

The transcript shows the exact empty 0002 baseline, zero competing sessions at the identity check, and a completed ROLLBACK. The launch screenshot also shows the explicit deadline stop after ROLLBACK and before a clean psql exit. This additional evidence supersedes the earlier interpretation that the launcher completed successfully. The approved timeout stop applies. No upgrade or regression was authorized by this preflight, and ongoing exclusivity was not confirmed. No new migration, regression, or acceptance evidence was obtained. AC1 fresh-chain, legacy preservation, and rollback evidence remain pending.

## Completed cutover and regression stop

The one fresh attempt authorized after the earlier timeout used the corrected external launcher and the pinned SQL batches. Ayush supplied terminal evidence for these outcomes:

| Phase | Actual outcome |
|---|---|
| Read-only preflight | PG19 at 127.0.0.1:5433, personal_ai_brain_test, both roles personal_ai_app, catalog-only read-only repeatable read, expected timeouts and zero competing sessions at the identity check. Exact 0002_align_check_names catalog, zero conversations and messages, ROLLBACK, clean psql exit, parent exit 0. |
| Conditional upgrade | One invocation with the corrected launcher returned upgrade exit 0. |
| Independent 0003 postflight | 0003_generation_queue, 19 columns, 25 constraints, and 11 valid, ready and live indexes, including the four expected new indexes. Zero conversations, zero messages and zero competing sessions at the identity check. ROLLBACK, clean psql exit, parent exit 0. A Windows psql code-page warning was visible. |
| Serial regression | Corrected guarded launcher returned **13 passed, 1 warning, 1 error in 1.31s**, regression exit **1**. The warning was StarletteDeprecationWarning. The sanitized summary did not identify the test, fixture or error cause. The previous offline collection of 306 tests is historical collection evidence. The live regression did not complete. |
| Final post-regression verification | Held at the nonzero regression stop. Post-regression row counts, session/worker quiescence, and the final source checkpoint were not verified. The earlier 0003 postflight is pre-regression evidence. |

AC1 has evidence for the isolated empty-0002 to 0003 upgrade and independent schema check. Fresh migration chain, legacy-row preservation and fail-closed rollback evidence remain pending. AC2–AC5 have no completed live regression acceptance evidence from this run. M4-S1D/S2/S3 remain open. Do not rerun migration or regression, clean unknown rows, or advance to S4 under this stopped attempt. The next review needs a scoped way to obtain the first sanitized pytest error without losing its test or fixture identity.

## First regression error diagnosis

The backend pytest lastfailed cache contains one entry, `tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects`, with a local cache write time of 1 January 2027, 12:13:24. That is the targeted selector for diagnosis. Pytest's cache supplies the node ID but no phase, fixture, exception or traceback. The test requests chat_database, which depends on isolated_database. This dependency is a candidate for setup failure, not a diagnosis. The prior launcher collected pytest stdout/stderr in memory and emitted only FAILED node lines, its own STOP lines, warnings, and totals. It did not emit ERROR node lines, and no retained raw output for the stopped run was found.

The diagnostic below derives from the corrected launcher and preserves its routing, startup probe, password handling, provider guard and sanitized parent output. It adds a single-node diagnostic phase, a first-failure pytest hook, and a strict output format with allowlisted causes. A failing fixture is reported when pytest identifies it during setup. Database-boundary exceptions expose only class and whether the failure was in native connect or at the routing/session probe. The artifact is `C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_first_error_diagnostic.py`, SHA-256 `5CAB48D99EE952E8E1F9BB1F79D23D078917988D9C1BE1FF76CCEB7598357256`. Synthetic setup, call and teardown errors each emitted one sanitized line. Synthetic credential-bearing exception messages were omitted. No project test or live connection was run for this diagnosis.

### Proposed commands for separate live approval

From backend in ordinary Windows PowerShell, with an exclusive, quiesced test window, first run the diagnostic launcher's unchanged read-only phase:

```powershell
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_first_error_diagnostic.py' read-only
```

Enter the password only at the hidden prompt. Run the four pinned SQL-only batches from the prior procedure, comparing each result before sending the next batch. Require the exact 0003 catalog, zero conversations and messages, zero competing sessions at the identity check, ROLLBACK, and a clean parent exit 0. Stop if state differs or remains uncertain. No cleanup is authorized. Only then, in the same exclusive window and with separate approval, run the single selected test once:

```powershell
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_first_error_diagnostic.py' diagnostic
```

Report the M4 FIRST ERROR line, pytest totals and diagnostic exit. A pass would mean the previous error did not reproduce. Any error ends the attempt after the sanitized capture. Do not infer a fix until the cause is established. A source fix is separately scoped. AC1 fresh chain, legacy preservation and fail-closed rollback remain pending. M4-S1D/S2/S3 and S4 gates remain open and blocked respectively.

```python
"""Run from backend in ordinary Windows PowerShell with the pinned SQL batches."""
import getpass
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import warnings

TARGET = dict(host="127.0.0.1", port="5433", dbname="personal_ai_brain_test",
              user="personal_ai_app")
OPTIONS = "-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000"
EXPECTED_BACKEND = Path(r"C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend")
DEADLINE = {"read-only": 600, "upgrade": 120, "regression": 900,
            "offline-upgrade": 120, "offline-collect": 120, "diagnostic": 180}
SUMMARY = re.compile(
    r"(?:\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?),? )*"
    r"\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?) "
    r"in [\d.]+s(?: \(\d+:\d{2}:\d{2}\))?"
)
COLLECTION = re.compile(
    r"\d+(?:/\d+)? tests? collected(?:, \d+ deselected)? in [\d.]+s"
    r"(?: \(\d+:\d{2}:\d{2}\))?"
)

class OfflineDispatchReached(RuntimeError):
    pass

def offline_native_connect(**params):
    raise OfflineDispatchReached("Validated native routing reached; no connection opened")
PSQL = r"C:\Program Files\PostgreSQL\19\bin\psql.exe"
PROBE = """
SELECT pg_catalog.current_database(), session_user, current_user,
       pg_catalog.host(pg_catalog.inet_server_addr()), pg_catalog.inet_server_port(),
       pg_catalog.current_setting('server_version_num')::pg_catalog.int4,
       pg_catalog.current_schema(), pg_catalog.current_schemas(true),
       pg_catalog.current_setting('search_path'), pg_catalog.current_setting('lock_timeout'),
       pg_catalog.current_setting('statement_timeout'), pg_catalog.pg_my_temp_schema(),
       pg_catalog.current_setting('transaction_read_only')
"""
STOP = "STOP: isolated launcher control or execution failed"

def install_socket_guard():
    denied = []
    def audit(name, args):
        if name == "socket.connect":
            address = args[1]
            if isinstance(address, tuple) and address[0] in {"127.0.0.1", "::1"}:
                return
        elif name == "socket.getaddrinfo":
            if args[0] in {None, "127.0.0.1", "::1", "localhost"}:
                return
        elif name not in {"socket.gethostbyname", "socket.gethostbyaddr", "socket.sendto", "socket.sendmsg"}:
            return
        denied.append(name)
        raise PermissionError("Outbound network denied")
    sys.addaudithook(audit)
    return denied

def constrain(dialect, conn_rec, args, params):
    if (dialect.name, dialect.driver) != ("postgresql", "psycopg") or args:
        raise RuntimeError(STOP)
    if set(params) - (TARGET.keys() | {"password", "context", "options", "connect_timeout"}):
        raise RuntimeError(STOP)
    if any(str(params.get(k)) != value for k, value in TARGET.items()):
        raise RuntimeError(STOP)
    params.update(options=OPTIONS, connect_timeout=5)

def guarded_connect(native_connect, args, params):
    expected = {**TARGET, "options": OPTIONS, "connect_timeout": "5"}
    if args or set(params) - (expected.keys() | {"password", "context"}):
        raise RuntimeError(STOP)
    if not params.get("password") or any(str(params.get(k)) != v for k, v in expected.items()):
        raise RuntimeError(STOP)
    connection = native_connect(**params)
    try:
        with connection.cursor() as cursor:
            cursor.execute(PROBE)
            (db, login, role, host, port, version, schema, schemas, path,
             lock, statement, temp, read_only), = cursor.fetchall()
        if ((db, login, role, host, port) !=
            (TARGET["dbname"], TARGET["user"], TARGET["user"], TARGET["host"], int(TARGET["port"]))
            or not 190000 <= version < 200000
            or (schema, schemas, path, lock, statement, temp, read_only) !=
            ("public", ["pg_catalog", "public"], "public", "1s", "3s", 0, "off")):
            raise RuntimeError(STOP)
        connection.rollback()
    except BaseException:
        connection.close()
        raise
    return connection

DIAGNOSTIC_NODE = "tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects"
DIAGNOSTIC_LINE = re.compile(
    r"M4 FIRST ERROR node=" + re.escape(DIAGNOSTIC_NODE)
    + r" phase=(?:setup|call|teardown) fixture=[A-Za-z_][A-Za-z0-9_]*"
      r" exception=[A-Za-z_][A-Za-z0-9_]*"
      r" cause=(?:missing-test-url|wrong-test-target|schema-gate-rejected|"
      r"worker-active-at-cleanup|cleanup-schema-gate-rejected|"
      r"guard-rejected|other-exception)"
      r" db_stage=(?:native-connect|routing-or-session-probe|none)"
      r" db_exception=[A-Za-z_][A-Za-z0-9_]*"
)
SAFE_CAUSES = {
    "Explicit TEST_DATABASE_URL is required for isolated PostgreSQL verification": "missing-test-url",
    "Test database URL does not match the approved target": "wrong-test-target",
    "Read-only test database verification failed or unexpected data exists": "schema-gate-rejected",
    "Worker still alive; owned-row cleanup withheld for safety": "worker-active-at-cleanup",
    "Isolated schema or zero-row cleanup verification failed": "cleanup-schema-gate-rejected",
    STOP: "guard-rejected",
}

def diagnostic_reporter(pytest, db_failure):
    class FirstError:
        fixture = "unknown"
        reported = False

        @pytest.hookimpl(hookwrapper=True)
        def pytest_fixture_setup(self, fixturedef, request):
            outcome = yield
            if outcome.excinfo and self.fixture == "unknown":
                name = fixturedef.argname
                if re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                    self.fixture = name

        @pytest.hookimpl(hookwrapper=True)
        def pytest_runtest_makereport(self, item, call):
            outcome = yield
            report = outcome.get_result()
            if self.reported or item.nodeid != DIAGNOSTIC_NODE or not report.failed:
                return
            if call.excinfo is None:
                return
            self.reported = True
            name = call.excinfo.type.__name__
            if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                name = "unknown"
            cause = SAFE_CAUSES.get(str(call.excinfo.value), "other-exception")
            stage, db_class = db_failure[0] if db_failure else ("none", "none")
            print(f"\nM4 FIRST ERROR node={DIAGNOSTIC_NODE} phase={report.when} "
                  f"fixture={self.fixture} exception={name} cause={cause} "
                  f"db_stage={stage} db_exception={db_class}", flush=True)

    return FirstError()

def run_child(phase):
    offline = phase in {"offline-upgrade", "offline-collect"}
    if not offline and not sys.stdin.isatty():
        raise RuntimeError("STOP: hidden local console required")
    if (set(k for k in os.environ if k.upper().startswith("PG")) !=
        {"PGCONNECT_TIMEOUT", "PGPASSFILE", "PGSERVICEFILE"}
        or os.environ.get("PYTHON_DOTENV_DISABLED") != "1"
        or os.environ.get("GROQ_API_KEY") != "synthetic-offline"
        or os.environ.get("PGCONNECT_TIMEOUT") != "5"
        or any(Path(os.environ[k]).exists() for k in ("PGPASSFILE", "PGSERVICEFILE"))
        or any(k in os.environ for k in ("DATABASE_URL", "TEST_DATABASE_URL"))):
        raise RuntimeError(STOP)
    denied = install_socket_guard()
    import psycopg
    from alembic.config import Config
    from sqlalchemy import event
    from sqlalchemy.engine import Engine, URL, make_url

    if Config("alembic.ini").get_main_option("sqlalchemy.url"):
        raise RuntimeError(STOP)
    backend = Path.cwd().resolve(strict=True)
    if backend != EXPECTED_BACKEND.resolve(strict=True):
        raise RuntimeError(STOP)
    config_path = backend / "app" / "config.py"
    for path in (config_path, backend / "alembic" / "env.py",
                 backend / "tests" / "conftest.py"):
        if not path.is_file() or not path.resolve().is_relative_to(backend):
            raise RuntimeError(STOP)
    sys.path.insert(0, str(backend))
    from importlib.util import find_spec
    spec = find_spec("app.config")
    if spec is None or spec.origin is None or Path(spec.origin).resolve() != config_path:
        raise RuntimeError(STOP)
    from app.config import load_settings

    native_connect = offline_native_connect if offline else psycopg.connect
    db_failure = []

    def remember_failure(stage, error):
        if phase == "diagnostic" and not db_failure:
            name = type(error).__name__
            if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                name = "unknown"
            db_failure.append((stage, name))

    def observed_native(**params):
        try:
            return native_connect(**params)
        except Exception as error:
            remember_failure("native-connect", error)
            raise

    def observed_connect(*args, **params):
        try:
            return guarded_connect(observed_native, args, params)
        except Exception as error:
            remember_failure("routing-or-session-probe", error)
            raise

    psycopg.connect = observed_connect
    event.listen(Engine, "do_connect", constrain)

    if offline:
        password = "synthetic-offline"
    else:
        with warnings.catch_warnings():
            warnings.simplefilter("error", getpass.GetPassWarning)
            password = getpass.getpass("Isolated personal_ai_app password: ")
    if not password:
        raise RuntimeError(STOP)

    url = URL.create("postgresql+psycopg", username=TARGET["user"], password=password,
                     host=TARGET["host"], port=int(TARGET["port"]), database=TARGET["dbname"])
    encoded = url.render_as_string(hide_password=False)
    if make_url(encoded) != url or url.query:
        raise RuntimeError(STOP)
    upgrading = phase in {"upgrade", "offline-upgrade"}
    key = "DATABASE_URL" if upgrading else "TEST_DATABASE_URL"
    os.environ[key] = encoded
    del password, url, encoded
    try:
        if upgrading:
            from alembic import command
            if load_settings().database_url != os.environ[key]:
                raise RuntimeError(STOP)
            command.upgrade(Config("alembic.ini"), "0003_generation_queue")
            return int(bool(denied))
        import pytest
        if phase == "diagnostic":
            result = int(pytest.main(
                ["-q", "-x", "-s", "-p", "no:cacheprovider", DIAGNOSTIC_NODE],
                plugins=[diagnostic_reporter(pytest, db_failure)],
            ))
            return result or int(bool(denied))
        args = ["-q", "-x", "tests"]
        if phase == "offline-collect":
            args += ["--collect-only", "-p", "no:cacheprovider"]
        result = int(pytest.main(args))
        return result or int(bool(denied))
    finally:
        os.environ.pop(key, None)

def main():
    if len(sys.argv) == 3 and sys.argv[1] == "--child" and sys.argv[2] == "diagnostic":
        try:
            return run_child(sys.argv[2])
        except BaseException as error:
            print(f"{STOP} ({type(error).__name__})", file=sys.stderr)
            return 1
    if len(sys.argv) != 2 or sys.argv[1] not in {"read-only", "diagnostic"} or not sys.stdin.isatty():
        print("STOP: select one approved phase from a local console")
        return 1
    phase = sys.argv[1]
    if Path.cwd().resolve() != EXPECTED_BACKEND.resolve() or not Path("alembic.ini").is_file():
        print("STOP: launch from backend")
        return 1
    env = {key: os.environ[key] for key in
           ("SYSTEMROOT", "WINDIR", "SYSTEMDRIVE", "COMSPEC", "TEMP", "TMP")
           if key in os.environ}
    env.update(PYTHON_DOTENV_DISABLED="1", PYTEST_DISABLE_PLUGIN_AUTOLOAD="1",
               GROQ_API_KEY="synthetic-offline", PGCONNECT_TIMEOUT="5", PSQL_HISTORY="NUL")
    if phase == "read-only":
        env["PGOPTIONS"] = ("-c default_transaction_read_only=on -c search_path=pg_catalog "
                            "-c lock_timeout=1000 -c statement_timeout=3000")
    with tempfile.TemporaryDirectory(prefix="brain-pg-empty-") as empty:
        env.update(APPDATA=empty, LOCALAPPDATA=empty, HOME=empty, USERPROFILE=empty,
                   PGPASSFILE=str(Path(empty) / "no-passfile"),
                   PGSERVICEFILE=str(Path(empty) / "no-servicefile"))
        command = [sys.executable, "-E", "-B", "-u", str(Path(__file__).resolve()), "--child", phase]
        # Launch psql directly so the watchdog owns and reaps the actual client.
        if phase == "read-only":
            command = [PSQL, "-X", "-W", "-v", "ON_ERROR_STOP=1", "-P", "pager=off",
                       "-h", TARGET["host"], "-p", TARGET["port"], "-U", TARGET["user"],
                       "-d", TARGET["dbname"]]
        try:
            if phase == "read-only":
                return subprocess.run(command, env=env, timeout=DEADLINE[phase]).returncode
            result = subprocess.run(command, env=env, timeout=DEADLINE[phase],
                                    stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
            for line in result.stdout.decode("utf-8", errors="replace").splitlines():
                line = line.strip()
                if (re.fullmatch(r"STOP: isolated launcher control or execution failed \([A-Za-z0-9_]+\)", line)
                    or re.fullmatch(r"FAILED tests/[\w./:\[\]-]+(?: - .*)?", line)
                    or SUMMARY.fullmatch(line) or COLLECTION.fullmatch(line)
                    or DIAGNOSTIC_LINE.fullmatch(line)):
                    print(line.split(" - ", 1)[0])
                elif "StarletteDeprecationWarning" in line:
                    print("Warning: StarletteDeprecationWarning")
            print(f"{phase} exit {result.returncode}")
            return result.returncode
        except subprocess.TimeoutExpired:
            print(f"STOP: {phase} exceeded its deadline; client terminated")
            return 124

if __name__ == "__main__":
    raise SystemExit(main())
```

## Approved single-test diagnostic outcome

Ayush supplied the fresh read-only preflight and one diagnostic invocation. The preflight used the pinned diagnostic launcher and all four SQL batches. It showed the approved PG19 identity, zero competing sessions at the identity check, exact 0003 catalog with 19 columns, 25 constraints and 11 valid, ready, live indexes, zero conversations and messages, ROLLBACK, and exit 0.

The one selected test reproduced the original error before its body ran:

```text
M4 FIRST ERROR node=tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects phase=setup fixture=isolated_database exception=Failed cause=schema-gate-rejected db_stage=none db_exception=none
Warning: StarletteDeprecationWarning
1 warning, 1 error in 0.63s
diagnostic exit 1
```

The fixture reached its generic setup rejection after the URL checks. Its try block combines engine creation and checkout, SET TRANSACTION READ ONLY, and verify_isolated_schema; it maps both an exception and a false verifier result to the same rejection. No failure was recorded by the instrumented native-connect or routing/session-probe wrapper. That does not distinguish a false catalog comparison from an exception outside that wrapper, including an exception in the SQLAlchemy connection listener or a SQL statement. The read-only preflight is independent and used the catalog-only path. The fixture uses the application path and compares exact deparsed definitions, including FK text.

The diagnostic establishes the failing boundary, but not a specific SQL field, schema defect, or justified fix. The narrow next investigation, if separately approved, is fixture-side reporting that distinguishes an exception from a false result and returns only the first rejected check or SQL step, safe identifier and exception class as applicable. Preserve exact comparisons and the existing stop behavior. No test rerun, migration, manual cleanup, or source fix was performed. M4-S1D/S2/S3 remain open. AC1 fresh-chain, legacy preservation, and fail-closed rollback evidence remain pending.

## Fixture first-failure launcher

The process-local trace observes only the pinned isolated_database fixture setup and _verify code. The child checks the exact SHA-256 values of conftest.py and schema_guard.py before credential entry so the reporting map cannot be used against different source. It preserves the original execution order, queries, comparisons, fixture outcomes, ownership and cleanup. The sanitized M4 FIXTURE FIRST line distinguishes a false comparison from an exception. It emits a fixed check identifier and an exception class, with no exception message, rows or connection arguments. The existing M4 FIRST ERROR output remains available. No source files were changed.

Synthetic checks ran the original fixture and verifier with intercepted replies and confirmed unchanged failure outcomes: a false identity comparison, an engine-creation RuntimeError, a SET TRANSACTION READ ONLY ValueError, and an identity-query LookupError. Only the fixed check labels and classes escaped the output filter. No project test or live database call was made.

Artifact: `C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_fixture_first_failure.py`. SHA-256: `D87F99DDC499118E19D3DB5939CC57478C531FB5779583C4F75C3F343000D426`.

In ordinary PowerShell from backend, confirm the reserved window. Since the last independent read-only check preceded the earlier single-test invocation, use a fresh read-only verification. Use the unchanged pinned SQL batches, exact 0003, zero conversations and messages, zero competing sessions, visible ROLLBACK, and clean exit 0. The password stays at the local hidden prompt. Only after those gates pass, use the second command once.

```powershell
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_fixture_first_failure.py' read-only
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_fixture_first_failure.py' diagnostic
```

The remaining live gate is the fresh eligible read-only result in a reserved window with local password entry. Do not run the diagnostic on mismatch or uncertainty. No new live evidence or cause is established. AC1 fresh-chain, legacy preservation, and rollback evidence remain pending.

```python
"""Run from backend in ordinary Windows PowerShell with the pinned SQL batches."""
import getpass
import hashlib
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import warnings

TARGET = dict(host="127.0.0.1", port="5433", dbname="personal_ai_brain_test",
              user="personal_ai_app")
OPTIONS = "-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000"
EXPECTED_BACKEND = Path(r"C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend")
DEADLINE = {"read-only": 600, "upgrade": 120, "regression": 900,
            "offline-upgrade": 120, "offline-collect": 120, "diagnostic": 180}
SUMMARY = re.compile(
    r"(?:\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?),? )*"
    r"\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?) "
    r"in [\d.]+s(?: \(\d+:\d{2}:\d{2}\))?"
)
COLLECTION = re.compile(
    r"\d+(?:/\d+)? tests? collected(?:, \d+ deselected)? in [\d.]+s"
    r"(?: \(\d+:\d{2}:\d{2}\))?"
)

class OfflineDispatchReached(RuntimeError):
    pass

def offline_native_connect(**params):
    raise OfflineDispatchReached("Validated native routing reached; no connection opened")
PSQL = r"C:\Program Files\PostgreSQL\19\bin\psql.exe"
PROBE = """
SELECT pg_catalog.current_database(), session_user, current_user,
       pg_catalog.host(pg_catalog.inet_server_addr()), pg_catalog.inet_server_port(),
       pg_catalog.current_setting('server_version_num')::pg_catalog.int4,
       pg_catalog.current_schema(), pg_catalog.current_schemas(true),
       pg_catalog.current_setting('search_path'), pg_catalog.current_setting('lock_timeout'),
       pg_catalog.current_setting('statement_timeout'), pg_catalog.pg_my_temp_schema(),
       pg_catalog.current_setting('transaction_read_only')
"""
STOP = "STOP: isolated launcher control or execution failed"

def install_socket_guard():
    denied = []
    def audit(name, args):
        if name == "socket.connect":
            address = args[1]
            if isinstance(address, tuple) and address[0] in {"127.0.0.1", "::1"}:
                return
        elif name == "socket.getaddrinfo":
            if args[0] in {None, "127.0.0.1", "::1", "localhost"}:
                return
        elif name not in {"socket.gethostbyname", "socket.gethostbyaddr", "socket.sendto", "socket.sendmsg"}:
            return
        denied.append(name)
        raise PermissionError("Outbound network denied")
    sys.addaudithook(audit)
    return denied

def constrain(dialect, conn_rec, args, params):
    if (dialect.name, dialect.driver) != ("postgresql", "psycopg") or args:
        raise RuntimeError(STOP)
    if set(params) - (TARGET.keys() | {"password", "context", "options", "connect_timeout"}):
        raise RuntimeError(STOP)
    if any(str(params.get(k)) != value for k, value in TARGET.items()):
        raise RuntimeError(STOP)
    params.update(options=OPTIONS, connect_timeout=5)

def guarded_connect(native_connect, args, params):
    expected = {**TARGET, "options": OPTIONS, "connect_timeout": "5"}
    if args or set(params) - (expected.keys() | {"password", "context"}):
        raise RuntimeError(STOP)
    if not params.get("password") or any(str(params.get(k)) != v for k, v in expected.items()):
        raise RuntimeError(STOP)
    connection = native_connect(**params)
    try:
        with connection.cursor() as cursor:
            cursor.execute(PROBE)
            (db, login, role, host, port, version, schema, schemas, path,
             lock, statement, temp, read_only), = cursor.fetchall()
        if ((db, login, role, host, port) !=
            (TARGET["dbname"], TARGET["user"], TARGET["user"], TARGET["host"], int(TARGET["port"]))
            or not 190000 <= version < 200000
            or (schema, schemas, path, lock, statement, temp, read_only) !=
            ("public", ["pg_catalog", "public"], "public", "1s", "3s", 0, "off")):
            raise RuntimeError(STOP)
        connection.rollback()
    except BaseException:
        connection.close()
        raise
    return connection

DIAGNOSTIC_NODE = "tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects"
DIAGNOSTIC_LINE = re.compile(
    r"M4 FIRST ERROR node=" + re.escape(DIAGNOSTIC_NODE)
    + r" phase=(?:setup|call|teardown) fixture=[A-Za-z_][A-Za-z0-9_]*"
      r" exception=[A-Za-z_][A-Za-z0-9_]*"
      r" cause=(?:missing-test-url|wrong-test-target|schema-gate-rejected|"
      r"worker-active-at-cleanup|cleanup-schema-gate-rejected|"
      r"guard-rejected|other-exception)"
      r" db_stage=(?:native-connect|routing-or-session-probe|none)"
      r" db_exception=[A-Za-z_][A-Za-z0-9_]*"
)
SAFE_CAUSES = {
    "Explicit TEST_DATABASE_URL is required for isolated PostgreSQL verification": "missing-test-url",
    "Test database URL does not match the approved target": "wrong-test-target",
    "Read-only test database verification failed or unexpected data exists": "schema-gate-rejected",
    "Worker still alive; owned-row cleanup withheld for safety": "worker-active-at-cleanup",
    "Isolated schema or zero-row cleanup verification failed": "cleanup-schema-gate-rejected",
    STOP: "guard-rejected",
}

FIXTURE_HASHES = {
    "conftest.py": "139bf368e26105ca305c31976f4398c880790d1b38ad97662088a781d0d6a226",
    "schema_guard.py": "65fb2c0eee7f2e490c7662724ee48f2d08400d65909777998b77970a48cdfec3",
}
FALSE_CHECKS = {
    171: "identity",
    182: "tables",
    199: "columns",
    204: "revision",
    219: "constraint-flags",
    224: "constraint-definitions",
    234: "not-null",
    247: "index-inventory",
    261: "index-definition",
}
VERIFIER_STEPS = {
    161: "identity", 173: "tables", 184: "columns", 201: "revision",
    206: "constraints", 236: "indexes", 263: "row-counts",
}
FIXTURE_STEPS = {
    42: "engine-create", 44: "engine-checkout", 45: "set-transaction-read-only",
    46: "verify-schema",
}
FIXTURE_LINE = re.compile(
    r"M4 FIXTURE FIRST kind=(?:comparison|exception)"
    r" check=(?:" + "|".join(sorted(
        set(FALSE_CHECKS.values()) | set(VERIFIER_STEPS.values()) | set(FIXTURE_STEPS.values())
    )) + r") exception=[A-Za-z_][A-Za-z0-9_]*"
)

def check_fixture_files(backend):
    for name, expected in FIXTURE_HASHES.items():
        path = backend / "tests" / name
        if path.resolve() != path or hashlib.sha256(path.read_bytes()).hexdigest() != expected:
            raise RuntimeError(STOP)

class FixtureFailureTrace:
    def __init__(self, fixture_code, verifier_code):
        self.fixture_code = fixture_code
        self.verifier_code = verifier_code
        self.first = None

    def dispatch(self, frame, event, arg):
        if event == "call" and frame.f_code in {self.fixture_code, self.verifier_code}:
            return self.trace
        return None

    def trace(self, frame, event, arg):
        if self.first is not None:
            return self.trace
        line = frame.f_lineno
        verifier = frame.f_code is self.verifier_code
        if verifier and event == "return" and arg is False:
            check = FALSE_CHECKS.get(line)
            if check is None and line >= 263:
                check = "row-counts"
            if check is not None:
                self.first = ("comparison", check, "none")
        elif event == "exception":
            steps = VERIFIER_STEPS if verifier else FIXTURE_STEPS
            if verifier or 42 <= line <= 46:
                candidates = [start for start in steps if start <= line]
                if candidates:
                    name = arg[0].__name__
                    if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                        name = "unknown"
                    self.first = ("exception", steps[max(candidates)], name)
        return self.trace

def diagnostic_reporter(pytest, db_failure):
    class FirstError:
        fixture = "unknown"
        reported = False

        @pytest.hookimpl(hookwrapper=True)
        def pytest_fixture_setup(self, fixturedef, request):
            trace = None
            if fixturedef.argname == "isolated_database":
                from tests import schema_guard
                if sys.gettrace() is not None:
                    raise RuntimeError(STOP)
                trace = FixtureFailureTrace(fixturedef.func.__code__, schema_guard._verify.__code__)
                sys.settrace(trace.dispatch)
            try:
                outcome = yield
            finally:
                if trace is not None:
                    sys.settrace(None)
            if outcome.excinfo and trace is not None and trace.first is not None:
                kind, check, error = trace.first
                print(f"\nM4 FIXTURE FIRST kind={kind} check={check} exception={error}", flush=True)
            if outcome.excinfo and self.fixture == "unknown":
                name = fixturedef.argname
                if re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                    self.fixture = name

        @pytest.hookimpl(hookwrapper=True)
        def pytest_runtest_makereport(self, item, call):
            outcome = yield
            report = outcome.get_result()
            if self.reported or item.nodeid != DIAGNOSTIC_NODE or not report.failed:
                return
            if call.excinfo is None:
                return
            self.reported = True
            name = call.excinfo.type.__name__
            if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                name = "unknown"
            cause = SAFE_CAUSES.get(str(call.excinfo.value), "other-exception")
            stage, db_class = db_failure[0] if db_failure else ("none", "none")
            print(f"\nM4 FIRST ERROR node={DIAGNOSTIC_NODE} phase={report.when} "
                  f"fixture={self.fixture} exception={name} cause={cause} "
                  f"db_stage={stage} db_exception={db_class}", flush=True)

    return FirstError()

def run_child(phase):
    offline = phase in {"offline-upgrade", "offline-collect"}
    if not offline and not sys.stdin.isatty():
        raise RuntimeError("STOP: hidden local console required")
    if (set(k for k in os.environ if k.upper().startswith("PG")) !=
        {"PGCONNECT_TIMEOUT", "PGPASSFILE", "PGSERVICEFILE"}
        or os.environ.get("PYTHON_DOTENV_DISABLED") != "1"
        or os.environ.get("GROQ_API_KEY") != "synthetic-offline"
        or os.environ.get("PGCONNECT_TIMEOUT") != "5"
        or any(Path(os.environ[k]).exists() for k in ("PGPASSFILE", "PGSERVICEFILE"))
        or any(k in os.environ for k in ("DATABASE_URL", "TEST_DATABASE_URL"))):
        raise RuntimeError(STOP)
    denied = install_socket_guard()
    import psycopg
    from alembic.config import Config
    from sqlalchemy import event
    from sqlalchemy.engine import Engine, URL, make_url

    if Config("alembic.ini").get_main_option("sqlalchemy.url"):
        raise RuntimeError(STOP)
    backend = Path.cwd().resolve(strict=True)
    if backend != EXPECTED_BACKEND.resolve(strict=True):
        raise RuntimeError(STOP)
    config_path = backend / "app" / "config.py"
    for path in (config_path, backend / "alembic" / "env.py",
                 backend / "tests" / "conftest.py"):
        if not path.is_file() or not path.resolve().is_relative_to(backend):
            raise RuntimeError(STOP)
    sys.path.insert(0, str(backend))
    from importlib.util import find_spec
    spec = find_spec("app.config")
    if spec is None or spec.origin is None or Path(spec.origin).resolve() != config_path:
        raise RuntimeError(STOP)
    from app.config import load_settings
    if phase == "diagnostic":
        check_fixture_files(backend)

    native_connect = offline_native_connect if offline else psycopg.connect
    db_failure = []

    def remember_failure(stage, error):
        if phase == "diagnostic" and not db_failure:
            name = type(error).__name__
            if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                name = "unknown"
            db_failure.append((stage, name))

    def observed_native(**params):
        try:
            return native_connect(**params)
        except Exception as error:
            remember_failure("native-connect", error)
            raise

    def observed_connect(*args, **params):
        try:
            return guarded_connect(observed_native, args, params)
        except Exception as error:
            remember_failure("routing-or-session-probe", error)
            raise

    psycopg.connect = observed_connect
    event.listen(Engine, "do_connect", constrain)

    if offline:
        password = "synthetic-offline"
    else:
        with warnings.catch_warnings():
            warnings.simplefilter("error", getpass.GetPassWarning)
            password = getpass.getpass("Isolated personal_ai_app password: ")
    if not password:
        raise RuntimeError(STOP)

    url = URL.create("postgresql+psycopg", username=TARGET["user"], password=password,
                     host=TARGET["host"], port=int(TARGET["port"]), database=TARGET["dbname"])
    encoded = url.render_as_string(hide_password=False)
    if make_url(encoded) != url or url.query:
        raise RuntimeError(STOP)
    upgrading = phase in {"upgrade", "offline-upgrade"}
    key = "DATABASE_URL" if upgrading else "TEST_DATABASE_URL"
    os.environ[key] = encoded
    del password, url, encoded
    try:
        if upgrading:
            from alembic import command
            if load_settings().database_url != os.environ[key]:
                raise RuntimeError(STOP)
            command.upgrade(Config("alembic.ini"), "0003_generation_queue")
            return int(bool(denied))
        import pytest
        if phase == "diagnostic":
            result = int(pytest.main(
                ["-q", "-x", "-s", "-p", "no:cacheprovider", DIAGNOSTIC_NODE],
                plugins=[diagnostic_reporter(pytest, db_failure)],
            ))
            return result or int(bool(denied))
        args = ["-q", "-x", "tests"]
        if phase == "offline-collect":
            args += ["--collect-only", "-p", "no:cacheprovider"]
        result = int(pytest.main(args))
        return result or int(bool(denied))
    finally:
        os.environ.pop(key, None)

def main():
    if len(sys.argv) == 3 and sys.argv[1] == "--child" and sys.argv[2] == "diagnostic":
        try:
            return run_child(sys.argv[2])
        except BaseException as error:
            print(f"{STOP} ({type(error).__name__})", file=sys.stderr)
            return 1
    if len(sys.argv) != 2 or sys.argv[1] not in {"read-only", "diagnostic"} or not sys.stdin.isatty():
        print("STOP: select one approved phase from a local console")
        return 1
    phase = sys.argv[1]
    if Path.cwd().resolve() != EXPECTED_BACKEND.resolve() or not Path("alembic.ini").is_file():
        print("STOP: launch from backend")
        return 1
    env = {key: os.environ[key] for key in
           ("SYSTEMROOT", "WINDIR", "SYSTEMDRIVE", "COMSPEC", "TEMP", "TMP")
           if key in os.environ}
    env.update(PYTHON_DOTENV_DISABLED="1", PYTEST_DISABLE_PLUGIN_AUTOLOAD="1",
               GROQ_API_KEY="synthetic-offline", PGCONNECT_TIMEOUT="5", PSQL_HISTORY="NUL")
    if phase == "read-only":
        env["PGOPTIONS"] = ("-c default_transaction_read_only=on -c search_path=pg_catalog "
                            "-c lock_timeout=1000 -c statement_timeout=3000")
    with tempfile.TemporaryDirectory(prefix="brain-pg-empty-") as empty:
        env.update(APPDATA=empty, LOCALAPPDATA=empty, HOME=empty, USERPROFILE=empty,
                   PGPASSFILE=str(Path(empty) / "no-passfile"),
                   PGSERVICEFILE=str(Path(empty) / "no-servicefile"))
        command = [sys.executable, "-E", "-B", "-u", str(Path(__file__).resolve()), "--child", phase]
        # Launch psql directly so the watchdog owns and reaps the actual client.
        if phase == "read-only":
            command = [PSQL, "-X", "-W", "-v", "ON_ERROR_STOP=1", "-P", "pager=off",
                       "-h", TARGET["host"], "-p", TARGET["port"], "-U", TARGET["user"],
                       "-d", TARGET["dbname"]]
        try:
            if phase == "read-only":
                return subprocess.run(command, env=env, timeout=DEADLINE[phase]).returncode
            result = subprocess.run(command, env=env, timeout=DEADLINE[phase],
                                    stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
            for line in result.stdout.decode("utf-8", errors="replace").splitlines():
                line = line.strip()
                if (re.fullmatch(r"STOP: isolated launcher control or execution failed \([A-Za-z0-9_]+\)", line)
                    or re.fullmatch(r"FAILED tests/[\w./:\[\]-]+(?: - .*)?", line)
                    or SUMMARY.fullmatch(line) or COLLECTION.fullmatch(line)
                    or DIAGNOSTIC_LINE.fullmatch(line) or FIXTURE_LINE.fullmatch(line)):
                    print(line.split(" - ", 1)[0])
                elif "StarletteDeprecationWarning" in line:
                    print("Warning: StarletteDeprecationWarning")
            print(f"{phase} exit {result.returncode}")
            return result.returncode
        except subprocess.TimeoutExpired:
            print(f"STOP: {phase} exceeded its deadline; client terminated")
            return 124

if __name__ == "__main__":
    raise SystemExit(main())
```

## Fixture first-failure outcome

Ayush supplied the read-only preflight excerpt and the single diagnostic result. The preflight excerpt shows the new launcher, revision 0003_generation_queue, the expected index inventory, zero application rows, ROLLBACK and clean exit 0. Ayush reported the omitted earlier output matched the previous run. The diagnostic stopped during setup before the test body:

```text
M4 FIXTURE FIRST kind=comparison check=constraint-definitions exception=none
M4 FIRST ERROR node=tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects phase=setup fixture=isolated_database exception=Failed cause=schema-gate-rejected db_stage=none db_exception=none
Warning: StarletteDeprecationWarning
1 warning, 1 error in 0.65s
diagnostic exit 1
```

The first false result is the exact comparison of non-NOT-NULL constraints. In the earlier 0003 catalog capture, PostgreSQL deparsed ck_messages_failure_metadata with an extra pair of parentheses around the complete ANY predicate: `AND (failure_code::text = ANY (ARRAY[...]::text[])) AND`. The frozen test expectation in backend/tests/schema_guard.py has `AND failure_code::text = ANY (ARRAY[...]::text[]) AND`. This is one concrete definition-text mismatch. The live diagnostic identified the comparison group and did not report every differing constraint or capture fixture-side definitions under the application search path.

The smallest supported source proposal is to update the expected deparse string for this specific constraint to the observed parentheses, preserving every cast, literal, operator and exact comparison. Verify the exact fixture-side spelling and test through the existing guard under separate scoped authorization. Do not change the migration, alter database state, add normalization or weaken the comparison. No source fix or further live run occurred. AC1 fresh-chain, legacy preservation and rollback evidence remain pending. M4-S1D/S2/S3 remain open.

## Constraint expectation correction and regression outcome

The fresh read-only capture showed read-only mode, effective schemas {pg_catalog,public}, no temporary schema, and 14 non-NOT-NULL constraint definitions under the fixture path. For ck_messages_failure_metadata, PostgreSQL returned `AND (failure_code::text = ANY (ARRAY[...]::text[])) AND` where the pinned expected string omitted the enclosing pair. The remaining captured definitions showed no independent mismatch. Batch 4 showed 0003_generation_queue and zero conversations and messages, ROLLBACK and clean launcher exit 0. The supplemental file was isolated_pg_fixture_constraint_definitions.sql, SHA-256 `872143E552CD6A729F4BFE18242CFE3B6298660557FE18171C007349EC045496`.

The only approved source edit added those two parenthesis characters to the expected definition in backend/tests/schema_guard.py. The previous F4 checkpoint and all 34 reviewed hashes matched before the edit. The previously documented checkout launcher copy and SQL/worksheet artifacts were left in place. The exact comparison, all other entries, and migration were preserved. The corrected schema_guard.py SHA-256 is `FF7471198BE7C5BBF240584B1213994303E238730AC6870D657AA57491D1836D`; its diff check passed.

- **Single test passed:** tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects, 1 passed, 1 StarletteDeprecationWarning in 0.78s, diagnostic exit 0. Pytest completed fixture teardown, including its strict zero-row cleanup check. The single-test launcher was isolated_pg_constraint_fix_single.py, SHA-256 `F3208ECCEB1E6C4232A946B48E018148099BCC88EFB2C1C46C02852F3A54531D`, with only the updated source fingerprint.
- **Serial regression stopped:** isolated_pg_constraint_fix_regression.py, SHA-256 `B2A222EAD4C5A9F342A63F5C5D58167A7235680713292756F0AB5A3D4E77B129`, preserved the guarded connection, fake provider, existing fixture controls and first-failure reporting. The shell result was **1 failed, 305 passed, 1 StarletteDeprecationWarning in 25.40s**, regression exit 1.
- **First error:** `tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply`, call phase, `ProgrammingError`, `cause=other-exception`, no instrumented routing/native failure was reported. The test installs a commit callback that reads the staged user/assistant statuses before injecting an OperationalError. The sanitized report does not identify the failing statement, underlying DBAPI exception, or SQLSTATE. It does not yet establish a fix.

Final post-regression schema, zero row counts, worker/session quiescence, and the complete final source checkpoint were not verified after the nonzero exit. No further run, cleanup, or source change is authorized by this stopped attempt. The exact constraint fix passed its focused live verification. Backend acceptance still requires resolution of the failed rollback test and completed final verification. AC1 fresh-chain, legacy preservation and fail-closed migration rollback evidence remain pending. M4-S1D/S2/S3 remain open and S4 is gated.

## Rollback diagnostic launcher

The launcher below selects only tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply. The existing routing, session, socket/provider, hidden credential, fixture and cleanup controls remain in place. The child verifies the fixture, schema guard and rollback test source fingerprints before credential entry. A new sanitized M4 ROLLBACK DETAIL line identifies the operation where the pinned traceback permits, the underlying exception class, SQLSTATE or none, and either an exact allowlisted primary message or a fixed reason. It never prints the original message, statement, parameters, traceback or credentials.

Synthetic wrapped errors verified classification of a staged-status read without SQLSTATE, the injected-commit location with allowlisted server text, and suppression of arbitrary primary text while preserving SQLSTATE. These were synthetic reporter checks, not a reproduction of the actual regression failure. No database or project test ran to prepare this launcher.

The literal artifact is `C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_rollback_diagnostic.py`, SHA-256 `8FFFF2ABF7014F873E46AB86B8895D8F502AFF98631DA530C4A92B30BA1D94D4`. From backend in ordinary PowerShell, use the same SQL-only batches and clean exit procedure for the first command. Require exact 0003, zero conversations and messages, zero competing sessions and ROLLBACK with exit 0 inside the exclusive window before the second command. Enter credentials only at the hidden local prompt. Run the diagnostic once and stop regardless of result.

```powershell
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_rollback_diagnostic.py' read-only
.\.venv\Scripts\python.exe -E -B -u 'C:/Users/ayush/.codex/visualizations/2026/12/31/01a2cd52-092d-7e01-b646-abb7decf145b/isolated_pg_rollback_diagnostic.py' diagnostic
```

The live gate remains pending a clean read-only result in a reserved window. No source fix, migration, cleanup or full regression is covered by this diagnostic.

```python
"""Run from backend in ordinary Windows PowerShell with the pinned SQL batches."""
import getpass
import hashlib
import os
from pathlib import Path
import re
import subprocess
import sys
import tempfile
import warnings

TARGET = dict(host="127.0.0.1", port="5433", dbname="personal_ai_brain_test",
              user="personal_ai_app")
OPTIONS = "-c search_path=public -c lock_timeout=1000 -c statement_timeout=3000"
EXPECTED_BACKEND = Path(r"C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend")
DEADLINE = {"read-only": 600, "upgrade": 120, "regression": 900,
            "offline-upgrade": 120, "offline-collect": 120, "diagnostic": 180}
SUMMARY = re.compile(
    r"(?:\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?),? )*"
    r"\d+ (?:passed|failed|skipped|deselected|xfailed|xpassed|errors?|warnings?) "
    r"in [\d.]+s(?: \(\d+:\d{2}:\d{2}\))?"
)
COLLECTION = re.compile(
    r"\d+(?:/\d+)? tests? collected(?:, \d+ deselected)? in [\d.]+s"
    r"(?: \(\d+:\d{2}:\d{2}\))?"
)

class OfflineDispatchReached(RuntimeError):
    pass

def offline_native_connect(**params):
    raise OfflineDispatchReached("Validated native routing reached; no connection opened")
PSQL = r"C:\Program Files\PostgreSQL\19\bin\psql.exe"
PROBE = """
SELECT pg_catalog.current_database(), session_user, current_user,
       pg_catalog.host(pg_catalog.inet_server_addr()), pg_catalog.inet_server_port(),
       pg_catalog.current_setting('server_version_num')::pg_catalog.int4,
       pg_catalog.current_schema(), pg_catalog.current_schemas(true),
       pg_catalog.current_setting('search_path'), pg_catalog.current_setting('lock_timeout'),
       pg_catalog.current_setting('statement_timeout'), pg_catalog.pg_my_temp_schema(),
       pg_catalog.current_setting('transaction_read_only')
"""
STOP = "STOP: isolated launcher control or execution failed"

def install_socket_guard():
    denied = []
    def audit(name, args):
        if name == "socket.connect":
            address = args[1]
            if isinstance(address, tuple) and address[0] in {"127.0.0.1", "::1"}:
                return
        elif name == "socket.getaddrinfo":
            if args[0] in {None, "127.0.0.1", "::1", "localhost"}:
                return
        elif name not in {"socket.gethostbyname", "socket.gethostbyaddr", "socket.sendto", "socket.sendmsg"}:
            return
        denied.append(name)
        raise PermissionError("Outbound network denied")
    sys.addaudithook(audit)
    return denied

def constrain(dialect, conn_rec, args, params):
    if (dialect.name, dialect.driver) != ("postgresql", "psycopg") or args:
        raise RuntimeError(STOP)
    if set(params) - (TARGET.keys() | {"password", "context", "options", "connect_timeout"}):
        raise RuntimeError(STOP)
    if any(str(params.get(k)) != value for k, value in TARGET.items()):
        raise RuntimeError(STOP)
    params.update(options=OPTIONS, connect_timeout=5)

def guarded_connect(native_connect, args, params):
    expected = {**TARGET, "options": OPTIONS, "connect_timeout": "5"}
    if args or set(params) - (expected.keys() | {"password", "context"}):
        raise RuntimeError(STOP)
    if not params.get("password") or any(str(params.get(k)) != v for k, v in expected.items()):
        raise RuntimeError(STOP)
    connection = native_connect(**params)
    try:
        with connection.cursor() as cursor:
            cursor.execute(PROBE)
            (db, login, role, host, port, version, schema, schemas, path,
             lock, statement, temp, read_only), = cursor.fetchall()
        if ((db, login, role, host, port) !=
            (TARGET["dbname"], TARGET["user"], TARGET["user"], TARGET["host"], int(TARGET["port"]))
            or not 190000 <= version < 200000
            or (schema, schemas, path, lock, statement, temp, read_only) !=
            ("public", ["pg_catalog", "public"], "public", "1s", "3s", 0, "off")):
            raise RuntimeError(STOP)
        connection.rollback()
    except BaseException:
        connection.close()
        raise
    return connection

ROLLBACK_NODE = "tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply"
ROLLBACK_TEST = EXPECTED_BACKEND / "tests" / "test_s5_corrections.py"
ROLLBACK_OPERATIONS = (
    "staged-status-read|injected-commit-error|chat-admission|first-worker-step|"
    "second-worker-step|rollback-state-read|manager-dispose|fixture-setup|"
    "fixture-teardown|call-propagation"
)
PRIMARY_TEXT = {
    "current transaction is aborted, commands ignored until end of transaction block":
        "current transaction is aborted, commands ignored until end of transaction block",
    "canceling statement due to statement timeout": "canceling statement due to statement timeout",
    "canceling statement due to lock timeout": "canceling statement due to lock timeout",
    "no results to fetch": "no results to fetch",
}
REASONS = (
    "parameter-count-mismatch|invalid-placeholder|no-result-set|closed-connection|"
    "server-primary-withheld|unclassified-driver-error"
)
ROLLBACK_LINE = re.compile(
    r"M4 ROLLBACK DETAIL operation=(?:" + ROLLBACK_OPERATIONS
    + r") underlying=[A-Za-z_][A-Za-z0-9_]* sqlstate=(?:[0-9A-Z]{5}|none) reason=(?:"
    + "|".join(re.escape(text) for text in PRIMARY_TEXT.values()) + "|" + REASONS + r")"
)

def rollback_detail(error, when):
    from sqlalchemy.exc import DBAPIError

    current = error
    seen = set()
    while current is not None and id(current) not in seen and not isinstance(current, DBAPIError):
        seen.add(id(current))
        current = current.__cause__ or current.__context__
    wrapper = current if isinstance(current, DBAPIError) else error
    underlying = wrapper.orig if isinstance(wrapper, DBAPIError) else error
    operation = {"setup": "fixture-setup", "teardown": "fixture-teardown"}.get(when, "call-propagation")
    if when == "call":
        paths = []
        for value in (error, wrapper, underlying):
            traceback = value.__traceback__
            while traceback:
                frame = traceback.tb_frame
                if Path(frame.f_code.co_filename).resolve() == ROLLBACK_TEST:
                    paths.append((frame.f_code.co_name, traceback.tb_lineno))
                traceback = traceback.tb_next
        labels = {302: "staged-status-read", 303: "injected-commit-error",
                  310: "chat-admission", 312: "first-worker-step", 313: "second-worker-step",
                  315: "rollback-state-read", 319: "manager-dispose"}
        for function, line in reversed(paths):
            if function in {"fail_commit", "test_completion_commit_failure_rolls_back_user_and_reply"} and line in labels:
                operation = labels[line]
                break

    cls = type(underlying).__name__
    if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", cls):
        cls = "unknown"
    sqlstate = getattr(underlying, "sqlstate", None)
    if not isinstance(sqlstate, str) or not re.fullmatch(r"[0-9A-Z]{5}", sqlstate):
        sqlstate = "none"
    primary = getattr(getattr(underlying, "diag", None), "message_primary", None)
    reason = PRIMARY_TEXT.get(primary, "server-primary-withheld" if primary else "unclassified-driver-error")
    if sqlstate == "none" and not primary:
        detail = str(underlying).lower()
        for needle, label in (
            ("placeholders but", "parameter-count-mismatch"),
            ("allowed as placeholders", "invalid-placeholder"),
            ("didn't produce a result", "no-result-set"),
            ("connection is closed", "closed-connection"),
        ):
            if needle in detail:
                reason = label
                break
    return f"M4 ROLLBACK DETAIL operation={operation} underlying={cls} sqlstate={sqlstate} reason={reason}"

NODE_PATTERN = r"tests/[A-Za-z0-9_./-]+\.py(?:::[A-Za-z0-9_]+)+(?:\[parameterized\])?"
DIAGNOSTIC_LINE = re.compile(
    r"M4 FIRST ERROR node=" + NODE_PATTERN
    + r" phase=(?:setup|call|teardown) fixture=[A-Za-z_][A-Za-z0-9_]*"
      r" exception=[A-Za-z_][A-Za-z0-9_]*"
      r" cause=(?:missing-test-url|wrong-test-target|schema-gate-rejected|"
      r"worker-active-at-cleanup|cleanup-schema-gate-rejected|"
      r"guard-rejected|other-exception)"
      r" db_stage=(?:native-connect|routing-or-session-probe|none)"
      r" db_exception=[A-Za-z_][A-Za-z0-9_]*"
)
SAFE_CAUSES = {
    "Explicit TEST_DATABASE_URL is required for isolated PostgreSQL verification": "missing-test-url",
    "Test database URL does not match the approved target": "wrong-test-target",
    "Read-only test database verification failed or unexpected data exists": "schema-gate-rejected",
    "Worker still alive; owned-row cleanup withheld for safety": "worker-active-at-cleanup",
    "Isolated schema or zero-row cleanup verification failed": "cleanup-schema-gate-rejected",
    STOP: "guard-rejected",
}

FIXTURE_HASHES = {
    "test_s5_corrections.py": "5ef509abd932fdba512d3e00239fe36c5389fc531c5aa9938ac5ff58027402b2",
    "conftest.py": "139bf368e26105ca305c31976f4398c880790d1b38ad97662088a781d0d6a226",
    "schema_guard.py": "ff7471198be7c5bbf240584b1213994303e238730ac6870d657aa57491d1836d",
}
FALSE_CHECKS = {
    171: "identity",
    182: "tables",
    199: "columns",
    204: "revision",
    219: "constraint-flags",
    224: "constraint-definitions",
    234: "not-null",
    247: "index-inventory",
    261: "index-definition",
}
VERIFIER_STEPS = {
    161: "identity", 173: "tables", 184: "columns", 201: "revision",
    206: "constraints", 236: "indexes", 263: "row-counts",
}
FIXTURE_STEPS = {
    42: "engine-create", 44: "engine-checkout", 45: "set-transaction-read-only",
    46: "verify-schema",
}
FIXTURE_LINE = re.compile(
    r"M4 FIXTURE FIRST kind=(?:comparison|exception)"
    r" check=(?:" + "|".join(sorted(
        set(FALSE_CHECKS.values()) | set(VERIFIER_STEPS.values()) | set(FIXTURE_STEPS.values())
    )) + r") exception=[A-Za-z_][A-Za-z0-9_]*"
)

def check_fixture_files(backend):
    for name, expected in FIXTURE_HASHES.items():
        path = backend / "tests" / name
        if path.resolve() != path or hashlib.sha256(path.read_bytes()).hexdigest() != expected:
            raise RuntimeError(STOP)

class FixtureFailureTrace:
    def __init__(self, fixture_code, verifier_code):
        self.fixture_code = fixture_code
        self.verifier_code = verifier_code
        self.first = None

    def dispatch(self, frame, event, arg):
        if event == "call" and frame.f_code in {self.fixture_code, self.verifier_code}:
            return self.trace
        return None

    def trace(self, frame, event, arg):
        if self.first is not None:
            return self.trace
        line = frame.f_lineno
        verifier = frame.f_code is self.verifier_code
        if verifier and event == "return" and arg is False:
            check = FALSE_CHECKS.get(line)
            if check is None and line >= 263:
                check = "row-counts"
            if check is not None:
                self.first = ("comparison", check, "none")
        elif event == "exception":
            steps = VERIFIER_STEPS if verifier else FIXTURE_STEPS
            if verifier or 42 <= line <= 46:
                candidates = [start for start in steps if start <= line]
                if candidates:
                    name = arg[0].__name__
                    if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                        name = "unknown"
                    self.first = ("exception", steps[max(candidates)], name)
        return self.trace

def diagnostic_reporter(pytest, db_failure):
    class FirstError:
        fixture = "unknown"
        reported = False

        @pytest.hookimpl(tryfirst=True)
        def pytest_runtest_setup(self, item):
            self.fixture = "unknown"
            db_failure.clear()

        @pytest.hookimpl(hookwrapper=True)
        def pytest_fixture_setup(self, fixturedef, request):
            trace = None
            if fixturedef.argname == "isolated_database":
                from tests import schema_guard
                if sys.gettrace() is not None:
                    raise RuntimeError(STOP)
                trace = FixtureFailureTrace(fixturedef.func.__code__, schema_guard._verify.__code__)
                sys.settrace(trace.dispatch)
            try:
                outcome = yield
            finally:
                if trace is not None:
                    sys.settrace(None)
            if outcome.excinfo and trace is not None and trace.first is not None:
                kind, check, error = trace.first
                print(f"\nM4 FIXTURE FIRST kind={kind} check={check} exception={error}", flush=True)
            if outcome.excinfo and self.fixture == "unknown":
                name = fixturedef.argname
                if re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                    self.fixture = name

        @pytest.hookimpl(hookwrapper=True)
        def pytest_runtest_makereport(self, item, call):
            outcome = yield
            report = outcome.get_result()
            if self.reported or not report.failed:
                return
            if call.excinfo is None:
                return
            base, bracket, _ = item.nodeid.partition("[")
            node = base + ("[parameterized]" if bracket else "")
            if not re.fullmatch(NODE_PATTERN, node):
                return
            self.reported = True
            print("\n" + rollback_detail(call.excinfo.value, report.when), flush=True)
            name = call.excinfo.type.__name__
            if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                name = "unknown"
            cause = SAFE_CAUSES.get(str(call.excinfo.value), "other-exception")
            stage, db_class = db_failure[0] if db_failure else ("none", "none")
            print(f"\nM4 FIRST ERROR node={node} phase={report.when} "
                  f"fixture={self.fixture} exception={name} cause={cause} "
                  f"db_stage={stage} db_exception={db_class}", flush=True)

    return FirstError()

def run_child(phase):
    offline = phase in {"offline-upgrade", "offline-collect"}
    if not offline and not sys.stdin.isatty():
        raise RuntimeError("STOP: hidden local console required")
    if (set(k for k in os.environ if k.upper().startswith("PG")) !=
        {"PGCONNECT_TIMEOUT", "PGPASSFILE", "PGSERVICEFILE"}
        or os.environ.get("PYTHON_DOTENV_DISABLED") != "1"
        or os.environ.get("GROQ_API_KEY") != "synthetic-offline"
        or os.environ.get("PGCONNECT_TIMEOUT") != "5"
        or any(Path(os.environ[k]).exists() for k in ("PGPASSFILE", "PGSERVICEFILE"))
        or any(k in os.environ for k in ("DATABASE_URL", "TEST_DATABASE_URL"))):
        raise RuntimeError(STOP)
    denied = install_socket_guard()
    import psycopg
    from alembic.config import Config
    from sqlalchemy import event
    from sqlalchemy.engine import Engine, URL, make_url

    if Config("alembic.ini").get_main_option("sqlalchemy.url"):
        raise RuntimeError(STOP)
    backend = Path.cwd().resolve(strict=True)
    if backend != EXPECTED_BACKEND.resolve(strict=True):
        raise RuntimeError(STOP)
    config_path = backend / "app" / "config.py"
    for path in (config_path, backend / "alembic" / "env.py",
                 backend / "tests" / "conftest.py"):
        if not path.is_file() or not path.resolve().is_relative_to(backend):
            raise RuntimeError(STOP)
    sys.path.insert(0, str(backend))
    from importlib.util import find_spec
    spec = find_spec("app.config")
    if spec is None or spec.origin is None or Path(spec.origin).resolve() != config_path:
        raise RuntimeError(STOP)
    from app.config import load_settings
    if phase == "diagnostic":
        check_fixture_files(backend)

    native_connect = offline_native_connect if offline else psycopg.connect
    db_failure = []

    def remember_failure(stage, error):
        if phase == "diagnostic" and not db_failure:
            name = type(error).__name__
            if not re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", name):
                name = "unknown"
            db_failure.append((stage, name))

    def observed_native(**params):
        try:
            return native_connect(**params)
        except Exception as error:
            remember_failure("native-connect", error)
            raise

    def observed_connect(*args, **params):
        try:
            return guarded_connect(observed_native, args, params)
        except Exception as error:
            remember_failure("routing-or-session-probe", error)
            raise

    psycopg.connect = observed_connect
    event.listen(Engine, "do_connect", constrain)

    if offline:
        password = "synthetic-offline"
    else:
        with warnings.catch_warnings():
            warnings.simplefilter("error", getpass.GetPassWarning)
            password = getpass.getpass("Isolated personal_ai_app password: ")
    if not password:
        raise RuntimeError(STOP)

    url = URL.create("postgresql+psycopg", username=TARGET["user"], password=password,
                     host=TARGET["host"], port=int(TARGET["port"]), database=TARGET["dbname"])
    encoded = url.render_as_string(hide_password=False)
    if make_url(encoded) != url or url.query:
        raise RuntimeError(STOP)
    upgrading = phase in {"upgrade", "offline-upgrade"}
    key = "DATABASE_URL" if upgrading else "TEST_DATABASE_URL"
    os.environ[key] = encoded
    del password, url, encoded
    try:
        if upgrading:
            from alembic import command
            if load_settings().database_url != os.environ[key]:
                raise RuntimeError(STOP)
            command.upgrade(Config("alembic.ini"), "0003_generation_queue")
            return int(bool(denied))
        import pytest
        if phase == "diagnostic":
            result = int(pytest.main(
                ["-q", "-x", "-s", "-p", "no:cacheprovider", ROLLBACK_NODE],
                plugins=[diagnostic_reporter(pytest, db_failure)],
            ))
            return result or int(bool(denied))
        args = ["-q", "-x", "tests"]
        if phase == "offline-collect":
            args += ["--collect-only", "-p", "no:cacheprovider"]
        result = int(pytest.main(args))
        return result or int(bool(denied))
    finally:
        os.environ.pop(key, None)

def main():
    if len(sys.argv) == 3 and sys.argv[1] == "--child" and sys.argv[2] == "diagnostic":
        try:
            return run_child(sys.argv[2])
        except BaseException as error:
            print(f"{STOP} ({type(error).__name__})", file=sys.stderr)
            return 1
    if len(sys.argv) != 2 or sys.argv[1] not in {"read-only", "diagnostic"} or not sys.stdin.isatty():
        print("STOP: select one approved phase from a local console")
        return 1
    phase = sys.argv[1]
    if Path.cwd().resolve() != EXPECTED_BACKEND.resolve() or not Path("alembic.ini").is_file():
        print("STOP: launch from backend")
        return 1
    env = {key: os.environ[key] for key in
           ("SYSTEMROOT", "WINDIR", "SYSTEMDRIVE", "COMSPEC", "TEMP", "TMP")
           if key in os.environ}
    env.update(PYTHON_DOTENV_DISABLED="1", PYTEST_DISABLE_PLUGIN_AUTOLOAD="1",
               GROQ_API_KEY="synthetic-offline", PGCONNECT_TIMEOUT="5", PSQL_HISTORY="NUL")
    if phase == "read-only":
        env["PGOPTIONS"] = ("-c default_transaction_read_only=on -c search_path=pg_catalog "
                            "-c lock_timeout=1000 -c statement_timeout=3000")
    with tempfile.TemporaryDirectory(prefix="brain-pg-empty-") as empty:
        env.update(APPDATA=empty, LOCALAPPDATA=empty, HOME=empty, USERPROFILE=empty,
                   PGPASSFILE=str(Path(empty) / "no-passfile"),
                   PGSERVICEFILE=str(Path(empty) / "no-servicefile"))
        command = [sys.executable, "-E", "-B", "-u", str(Path(__file__).resolve()), "--child", phase]
        # Launch psql directly so the watchdog owns and reaps the actual client.
        if phase == "read-only":
            command = [PSQL, "-X", "-W", "-v", "ON_ERROR_STOP=1", "-P", "pager=off",
                       "-h", TARGET["host"], "-p", TARGET["port"], "-U", TARGET["user"],
                       "-d", TARGET["dbname"]]
        try:
            if phase == "read-only":
                return subprocess.run(command, env=env, timeout=DEADLINE[phase]).returncode
            result = subprocess.run(command, env=env, timeout=DEADLINE[phase],
                                    stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
            for line in result.stdout.decode("utf-8", errors="replace").splitlines():
                line = line.strip()
                if (re.fullmatch(r"STOP: isolated launcher control or execution failed \([A-Za-z0-9_]+\)", line)
                    or re.fullmatch(r"FAILED tests/[\w./:\[\]-]+(?: - .*)?", line)
                    or SUMMARY.fullmatch(line) or COLLECTION.fullmatch(line)
                    or DIAGNOSTIC_LINE.fullmatch(line) or FIXTURE_LINE.fullmatch(line)
                    or ROLLBACK_LINE.fullmatch(line)):
                    print(line.split(" - ", 1)[0])
                elif "StarletteDeprecationWarning" in line:
                    print("Warning: StarletteDeprecationWarning")
            print(f"{phase} exit {result.returncode}")
            return result.returncode
        except subprocess.TimeoutExpired:
            print(f"STOP: {phase} exceeded its deadline; client terminated")
            return 124

if __name__ == "__main__":
    raise SystemExit(main())
```

## Single rollback-test diagnostic outcome

The fresh preflight used the pinned launcher against the approved PG19 database and login. The transcript matched the corrected catalog exactly (19 columns, 25 constraints and 11 indexes), showed 0003_generation_queue, zero conversations and messages and zero competing sessions, then completed ROLLBACK and clean exit 0.

The approved single test reproduced the regression failure during the call phase:

```text
M4 ROLLBACK DETAIL operation=second-worker-step underlying=ProgrammingError sqlstate=none reason=unclassified-driver-error
M4 FIRST ERROR node=tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply phase=call fixture=unknown exception=ProgrammingError cause=other-exception db_stage=none db_exception=none
Warning: StarletteDeprecationWarning
1 failed, 1 warning in 1.50s
diagnostic exit 1
```

The reported failure is at the second call to step(), after the first call satisfied the expected CommitUnconfirmed assertion. The diagnostic does not show that the commit callback's staged-status read or deliberate OperationalError was the underlying cause. No PostgreSQL SQLSTATE, allowlisted primary text, or native-connect/routing failure was reported. The failure was in the test call phase and the summary reported no separate teardown error. No independent post-test row or session evidence was collected. The precise driver operation remains unverified, so no source correction is justified. If separately scoped, the next diagnosis is to capture the safe driver reason category and the innermost relevant repository frame or transaction operation of the second step. Stop after the approved run. No retry, migration, full regression, source edit, or cleanup was performed. AC1 fresh-chain, legacy preservation, and fail-closed migration rollback evidence remain pending.

## Commit connection invalidation and verification stop

The focused second-worker diagnostic localized the rollback test error to the first database access of its second worker step, at DatabaseManager.transaction's SET LOCAL lock_timeout call. It reported a psycopg ProgrammingError from _check_intrans_gen while attempting to change autocommit with transaction status INTRANS. The diagnostic carried no SQLSTATE or SQL statement. The installed SQLAlchemy psycopg pre-ping implementation changes autocommit before sending its ping, consistent with a pooled connection still in a transaction after the first step's injected commit failure. This distinguishes the observed driver error from the inferred checkout sequence.

Ayush approved the targeted fix. In backend/app/db/session.py the exception handler for session.commit() now calls session.invalidate() to discard the checked-out connection. It preserves CommitUnconfirmed for mutations and the original commit exception otherwise. The pre-edit reviewed file SHA-256 was `FD980BE5DE70CDDE592F159A390BDD4BD5779F9EF395ADF213F94276A5059528`. The corrected file SHA-256 is `06DF63169C445FA627D74ABBF9D74748BDF3905785214EA711338FFCF5DFA66E`. The file diff check passed. An offline SQLAlchemy pool smoke using in-memory SQLite and an injected commit exception confirmed CommitUnconfirmed, no connection left checked out, and successful use of a different physical connection by the next transaction. This is offline evidence only.

The follow-up screenshot shows the tail of the read-only session on personal_ai_brain_test with 0003_generation_queue, zero conversations and messages, ROLLBACK and a return to PowerShell after `\q`. The preflight exit code and earlier competing-session output were not captured in this screenshot. The PowerShell command first typed inside psql was rejected as an invalid meta-command and did not invoke pytest. One subsequent invocation from PowerShell used isolated_pg_second_worker_diagnostic.py (SHA-256 `7750A4A03511F210E92C18FC60B2C00863A29BD563A1ED28E48B7C6C6A0D3FA5`) and produced:

```text
M4 FIXTURE FIRST kind=exception check=engine-checkout exception=OperationalError
M4 ROLLBACK DETAIL operation=fixture-setup underlying=Failed sqlstate=none reason=unclassified-driver-error
M4 FIRST ERROR node=tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply phase=setup fixture=isolated_database exception=Failed cause=schema-gate-rejected db_stage=native-connect db_exception=OperationalError
Warning: StarletteDeprecationWarning
1 warning, 1 error in 1.72s
diagnostic exit 1
```

The failed verification stopped at native connection establishment before schema comparison or the rollback test body. The fixture's generic schema-gate message does not establish catalog drift. The output does not identify the cause of the OperationalError, including whether authentication was involved. The targeted fix remains unverified on PostgreSQL. Review should address the native-connect blocker and determine a separately scoped verification path before retrying. No further test, migration, full regression, cleanup, or source publication followed. Independent final rows and session state remain unverified. M4-S1D/S2/S3 are open and S4 remains gated. AC1 fresh-chain, legacy preservation and fail-closed migration rollback evidence remain pending.
