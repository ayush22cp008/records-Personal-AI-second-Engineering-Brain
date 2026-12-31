# Chat 6 / Node 1 / Day 6 — M4-S2/S3 worker-test correction and isolated PG19 procedure preparation

**31 December 2026 IST. Status: prepared for independent review; STOP. Neither A nor B is authorized for execution by this report.** Ayush final authority; ChatGPT independent review; Codex primary implementation.

## 1. Authority, verified checkpoint and correction

Controlling [approved instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/6084b9c5c09337523b365b41dcdbdda4cc5666ac/03_IMPLEMENTATION/prompts/Chat6_Node1_Instruction_M4S2S3_WorkerTestCorrectionAndIsolatedPGProcedurePreparation.md), [completion preparation report](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/52dcfcc8d5d760ebea64f4af7ea65d965e269681/03_IMPLEMENTATION/implementation_reports/Chat6_Node1_M4S2S3_CompletionPreparation_Report.md), [verified review finding](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/595eb8688099b2339f7af51b92cf2f194f4806ed/00_PROJECT_CONTROL/CURRENT_STATUS.md), [original S2/S3 scope](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/7c174c2713bbc72eab1c19464e684a282987fb80/03_IMPLEMENTATION/prompts/Chat5_Node1_Instruction_M4S2S3_ConsolidatedBackendImplementation.md) and linked approved M4/S1A/reconciliation/F4/S1D records, [prior manual HTTP procedure](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/0e4f55608b58bdfae25213c2ea9cfc8a0007dfcd/05_DEBUGGING/investigations/Chat6_Node1_M4S2S3_ManualOfflineHTTPVerification_Procedure.md), [offline investigation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/7d903f2cb66cb5364c30d1e22e28164d1c2651b9/05_DEBUGGING/investigations/Chat6_Node1_M4S2S3_OfflineVerificationBlocker_Investigation_Report.md) and [accepted historical evidence](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/5ac821dcc41d184cd8c120d253274b9034de475d/00_PROJECT_CONTROL/CURRENT_STATUS.md). The General Project Setup/peer-brain approval boundaries carried forward unchanged. Source and records repositories separate.

VERIFIED before and after: correct root `C:/Users/ayush/Desktop/personal_ai_second_engineering_brain`, origin `https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain.git`, main, HEAD/origin/main/live GitHub main all `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`; committed tree equals tested F4 `a9d14ebf6d14a03983248556e3799922997c305f` (git diff --quiet exit 0), exactly 24 modified tracked + 10 untracked, empty staged list, git diff --check and --cached --check exit 0. Existing venv present. Preflight 34/34 previous exact hashes matched; postflight 34/34 corrected expected hashes, 33 unchanged. No reset/stash/clean.

The verified missing required constructor argument in `backend/tests/test_generation_workers_pg.py:22` was the only source edit:

```diff
-    settings = Settings(app_name="Synthetic workers", groq_api_key="", database_url=url)
+    settings = Settings(app_name="Synthetic workers", app_env="production", groq_api_key="", database_url=url)
```

Prior exact SHA256: `8555fd0f35f830f5fb56eaa4643ea9f14895fc8749aef8ae18cb9ec9f5f7ba12`.

Corrected exact SHA256: `6df45d2745ecd84820006bfa0825b3bcb9ebfeda8808ab45f5d0734f8225e6d4`.

Inspected required dataclass fields app_name/app_env/groq_api_key (no defaults for these, field(repr=False) still required). AST confirmed all three keyword arguments supplied, app_env literal production; ast.parse/compile without importing project or running test passed. Reversing exactly that replacement in-memory reproduced the previous byte hash. No edits to runtime, schema, guard, fixture, other tests, dependencies or docs. All corrected 34 expected fingerprints and exact status embedded in the common parent command §4B below; both independently fingerprinted stages use precisely those values.

**Historical, not rerun:** 162 selected non-HTTP + 48 manual HTTP = 210 passed for earlier 30-path patch, one recurring warning, not current execution evidence. Completion report prepared 96 PG cases (39 old + 57 new), not collected or run. Last accepted isolated DB PG19 localhost:5433 personal_ai_brain_test personal_ai_app 0002/zero rows; current actual DB state UNKNOWN. No DB/provider connection or test in this execution.

## 2. Static preparation, inventory and design constraints

VERIFIED read-only installed-source inspection: Alembic env.py creates its own NullPool SQLAlchemy connection from Config sqlalchemy.url, otherwise load_settings; reviewed 0003 upgrade locks tables and rechecks baseline/unresolved/name collisions before transactional additive DDL, downgrade disabled. Config percent escaping and actual connection validation in the runner are intentionally necessary. SQLAlchemy psycopg dialect's create_connect_args supplies the AdaptersMap non-routing context. Installed psycopg Connection.connect obtains conninfo_to_dict, dispatches one _connect_attempt with timeout_from_conninfo; _conninfo_attempts avoids Python DNS if a literal hostaddr is provided. We permit only a generated fixed native hostaddr 127.0.0.1 after validating incoming DSN/kwargs separately; *caller-supplied hostaddr/service/alternate target/options are refused*. No async DB path required. Raw check uses the actual connection before SQLAlchemy/Alembic receives it, read-only transaction then rollback and IDLE assertion; verify session/current user, DB, port, inet host, version, DB owner, public search path and real timeouts. A verifies quiescence and strict 0002 and unchanged snapshot again on migration connection itself; reviewed revision repeats its lock/recheck before DDL. This is a fail-closed harness for the exact reviewed trusted source/installed venv, not an arbitrary-code security sandbox.

Static analysis of all sixteen named test modules (and fixture definitions) found 122 named test functions, literal parameter expansion plus exact nine ModelErrorCode values; 210 non-PG, 96 PG. Compared pure groups against previous investigation A/B exact selections, HTTP against previously approved six batches, PG against completion report and existing code. Exact individual function selectors/counts are embedded below; no generic discovery. DB fixture membership checked at collection, including indirect isolated_database. No relevant autouse database fixture, no capsys/capfd tests, no expected skips/xfails in inspected files. Prior fake SDK/model tests mock constructors explicitly; non-contextual health and dev use in-process TestClient (no server). Only three named offline synthetic worker tests permit mocked cohort start; only two named PG real-worker tests permit actual fixed test-only cohort. Guard retains explicit worker join verification, fixture ownership guard and independent strict PG postflight before and after each PG test batch.

| B batch | Expected | Watchdog |
|---|---:|---:|
| Pure schema/runtime | 111 | 45s |
| Other pure | 51 | 45s |
| Synthetic TestClient gate (not a test count) | 0 | 25s |
| Health/lazy DB, dev, chat, retry, S5 faults, conversation HTTP | 2 + 6 + 15 + 2 + 11 + 12 = 48 | 45–60s each |
| Chat PG | 14 | 120s |
| Retry PG nonworker, existing real worker | 9 + 1 | 120s / 60s |
| Conversation PG, S5 PG | 1 + 14 | 120s each |
| Generation transactions PG, constraints PG, new real workers | 29 + 27 + 1 | 180s / 180s / 60s |
| Independent strict read-only PG checks (initial, before/after each PG batch, final) | 0 | 30s each |
| Provisional actual regression | 306 (210 offline + 96 PG) | Serial fail-fast |

No general suite, fixture changes, source or runtime imports in this preparation. Full composed A and B Python sources were separately AST parsed and compiled with existing Python -I -B, without evaluation; exact 34 hashes/status, 16 batches, deduplicated 122 base functions and 306 provisional cases validated statically. PowerShell stage wrapper AST parse passed without execution. The first scratch file in an executor-specific temporary mount could not be reopened from a later command (static checker FileNotFoundError only); corrected by using an explicit writable Temp path and removed the exact temporary file afterward; no source/temp artifacts in repo. Repeated full composed AST/compile passed after final search-path check addition. No new pytest/driver/project imports or network operations for those static checks. Runtime behavior of guards, real installed catalog/deparser (including exact constraint/index spelling), true collection/expansions, timeout behavior, migration and tests remain UNKNOWN until separately authorized. No extra defect verified. These scripts must be technically reviewed, not treated as successfully exercised. If a guard denial or metadata mismatch occurs, do not relax guards to pass.

## 3. Separate approvals and user preconditions (review-only, NOT instructions to execute yet)

A: after ChatGPT technical review of exact code and Ayush's separately recorded authorization of A, Codex re-verifies live source main and exact corrected 34 hashes. User confirms every old/new backend/test/migration writer is stopped/quiesced on the isolated test DB; no user session termination. Use fresh ordinary PowerShell in backend cwd with existing venv. No .env, no runtime URL, no installation or production server. The common staging blocks §4A–C assign text and define a function only; they do not connect or execute. Section 5 invocation is only for A once specifically approved. Separate stage SHA256s (normalized LF UTF-8 composed Python bytes):

- **A** `4d18125342df0ac192e763d241654233386ec76caf55ea94c4a378efa0960af6`
- **B** `9ba7c8f30e091b241eea2f8056a282634fceac0eddbb54e450e2780b3061191f`

B not approved by A success. After A's exact safe output is reviewed and 0003 postflight independently accepted, seek separate ChatGPT review and Ayush authorization for B; recheck remote and local source before user executes. B revalidates actual 0003/zero rows/quiescence, not 0002. Never run B to compensate for A failure. Both stages use the corrected same source fingerprint inventory, distinct stage fingerprints and expected database checkpoint.

Credential entry: fresh ordinary terminal, no existing process TEST_DATABASE_URL; stage wrapper confirms exact script SHA and explicit quiescence phrase before hidden Read-Host -AsSecureString password entry. Constructs percent-encoded explicit TEST_DATABASE_URL for fixed 127.0.0.1:5433/test DB/role in process memory, no secret in typed command/history, arguments, project files or output. BSTR zeroed, managed plaintext and process env cleared in finally; ordinary process-memory exposure cannot be eliminated. If secure entry not possible, stop. Child environment is allowlist OS essentials, no inherited PG/provider/runtime/proxy/pytest settings, URL sent solely to PG children via process environment, not offline/synthetic children. Native single attempted target constrained even if alternate name resolution configured; GSS encryption path disabled to avoid external negotiation, no caller option override; same-address native SSL negotiation may use normal libpq local behavior, no alternate target. No actual URL or credential checked now.

All raw child output/exception/log/traceback captured (never displayed); only structured known runner records emitted, including exact known base selector and ordinal, phases, sanitized exception category or short file/line, counts/warnings, safe PIDs and catalog metadata. On unexpected catalog, known identifiers/numeric identity and hashes of actual rows, safe deparse differences only when token set is from reviewed expected expression, otherwise hashes; no arbitrary row content. Catalog after exact strict checks can be displayed as actual known schema metadata (not application rows). Do not share passwords or unreviewed raw logs. Outer watchdog kills/reaps exact owned child only on timeout and stops; no auto-delete, cancellation of other sessions, repair, retry, downgrade or further DB check after timeout/failed child. Parent source postflight still read-only. If migration command throws or times out, outcome UNKNOWN; human review and separate approval for read-only outcome inspection. If a postflight catalog check fails after command return, do not assume rollback. Strict zero rows and old metadata preservation required for A PASS. B stops at any mismatch/failed/skipped/xfail/guard violation; no later PG batches. Separate disposable target fresh-chain, legacy preservation and unresolved rejection/rollback remain future approvals. Main/PG16 untouched by scope, no fresh evidence of main state.

## 4. Shared staging text (copy each block only after relevant future approval; all three blocks required)

These blocks are staged text and function definitions only. They contain no credential. Do not invoke the function during technical review. Code fingerprints enforce exact normalized LF/UTF-8 staged composition before password prompt. Use ordinary PowerShell from backend, not the managed runner. Do not paste simultaneously with both A and B invocations.

### 4A — Child guard and exact staged jobs (text assignment only)

```powershell
$M4Child = @'
import sys, os, json, socket, threading, importlib.abc, hashlib, re, warnings
from collections import Counter
# MODE, JOB, EXPECTED, ALLOW_WORKERS are supplied by the verified parent.
sys.dont_write_bytecode = True
sys.path.insert(0, os.getcwd())
violations = []
def emit(kind, *data):
    print("M4|" + kind + "|" + json.dumps(data, ensure_ascii=True, default=str, separators=(",", ":")), file=sys.__stdout__, flush=True)
def require(ok, label):
    if not ok:
        violations.append(1)
        emit("CHECK_FAILED", label)
        raise RuntimeError("Guarded check failed")
def forbidden(*args, **kwargs):
    violations.append(1)
    raise AssertionError("M4 guard prohibited operation")
local = threading.local()
original_pair, original_connect = socket.socketpair, socket.socket.connect
def audit(event, args):
    state = getattr(local, "pair", None)
    if event == "socket.bind":
        sock, address = args
        if state is None or state["listener"] is not None or address != ("127.0.0.1", 0) or sock.family != socket.AF_INET or sock.type != socket.SOCK_STREAM:
            forbidden()
        state["listener"] = sock
    elif event == "socket.connect":
        sock, address = args
        if state is None or state["listener"] is None or state["client"] is not None or sock is state["listener"] or sock.family != socket.AF_INET or sock.type != socket.SOCK_STREAM or address != state["listener"].getsockname() or address[0] != "127.0.0.1" or address[1] == 0:
            forbidden()
        state["client"] = sock
    elif event in ("socket.getaddrinfo", "socket.gethostbyname", "socket.gethostbyaddr", "socket.getnameinfo", "subprocess.Popen", "os.system"):
        forbidden()
    elif event == "open" and isinstance(args[0], (str, bytes, os.PathLike)):
        name = os.path.basename(os.fsdecode(args[0])).lower()
        if name == ".env" or name.startswith(".env."):
            forbidden()
sys.addaudithook(audit)
def internal_pair(family=socket.AF_INET, type=socket.SOCK_STREAM, proto=0):
    if getattr(local, "pair", None) is not None or (family, type, proto) != (socket.AF_INET, socket.SOCK_STREAM, 0):
        forbidden()
    state = {"listener": None, "client": None}
    local.pair = state
    try:
        a, b = original_pair(family, type, proto)
        try:
            if state["client"] is not b or a.getpeername() != b.getsockname() or b.getpeername() != a.getsockname():
                forbidden()
        except BaseException:
            a.close(); b.close(); raise
        emit("PAIR", "verified internal ephemeral pair")
        return a,b
    finally:
        local.pair = None
def checked_connect(sock, address):
    if getattr(local, "pair", None) is None:
        forbidden()
    return original_connect(sock, address)
socket.socketpair = internal_pair
socket.socket.connect = checked_connect
socket.socket.connect_ex = socket.create_connection = forbidden
import dotenv, dotenv.main, psycopg, httpx, groq
dotenv.load_dotenv = dotenv.dotenv_values = dotenv.find_dotenv = forbidden
dotenv.main.load_dotenv = dotenv.main.dotenv_values = dotenv.main.find_dotenv = forbidden
httpx.HTTPTransport.handle_request = httpx.AsyncHTTPTransport.handle_async_request = forbidden
groq.Groq = forbidden
class DenyProductionMain(importlib.abc.MetaPathFinder):
    def find_spec(self, fullname, path=None, target=None):
        if fullname == "app.main":
            forbidden()
sys.meta_path.insert(0, DenyProductionMain())
from psycopg.conninfo import conninfo_to_dict
from psycopg.adapt import AdaptersMap
raw_connect = psycopg.Connection.connect
raw_attempt = psycopg.Connection._connect_attempt
psycopg.connect = psycopg.Connection.connect = psycopg.AsyncConnection.connect = forbidden
psycopg.Connection._connect_attempt = forbidden
psycopg.AsyncConnection._connect_attempt = forbidden
PG = JOB in ("cutover", "pgcheck", "pgtest")
PHASE = "preflight"
baseline = None
connect_pids = set()
URL = None
def selfcheck():
    probes = [lambda: checked_connect(None, ("127.0.0.1", 5433)),
              lambda: audit("socket.bind", (None, ("127.0.0.1", 0))),
              lambda: audit("socket.getaddrinfo", ()),
              lambda: audit("open", (".env", "r", 0)),
              lambda: dotenv.load_dotenv(), lambda: psycopg.connect(),
              lambda: psycopg.Connection.connect(), lambda: psycopg.AsyncConnection.connect(),
              lambda: httpx.HTTPTransport.handle_request(None, None),
              lambda: httpx.AsyncHTTPTransport.handle_async_request(None, None),
              lambda: groq.Groq()]
    for p in probes:
        n = len(violations)
        try:
            p()
        except AssertionError:
            require(len(violations) == n+1, "selfcheck denial")
        else:
            raise RuntimeError("Denial selfcheck failed")
    violations.clear()
    emit("GUARD", "selfcheck passed")
selfcheck()
if PG:
    # Explicit URL only. The PowerShell prompt constructs canonical 127.0.0.1 URL.
    from sqlalchemy.engine import make_url
    URL = os.environ.get("TEST_DATABASE_URL")
    try:
        target = make_url(URL) if URL else None
        valid = (target is not None and target.drivername == "postgresql+psycopg"
                 and target.host in ("localhost", "127.0.0.1") and target.port == 5433
                 and target.database == "personal_ai_brain_test" and target.username == "personal_ai_app"
                 and isinstance(target.password, str) and bool(target.password) and not target.query)
    except Exception:
        valid = False
    require(valid, "explicit isolated URL syntax/target")
    require(not any(k.upper().startswith("PG") for k in os.environ), "inherited PG variables absent")
    statement = "10000" if MODE == "A" else "3000"
    opts = "-c lock_timeout=1000 -c statement_timeout=" + statement
    expected_params = {"host": target.host, "port": "5433", "dbname": "personal_ai_brain_test",
                       "user": "personal_ai_app", "password": target.password}
    def validate_external(conninfo, kwargs):
        # Validate separately, never let kwargs override a DSN to hide a bad value.
        try:
            x = conninfo_to_dict(conninfo)
            y = {k: str(v) for k,v in kwargs.items()}
        except Exception:
            forbidden()
        for source in (x,y):
            if not set(source) <= set(expected_params) | {"connect_timeout","options"}:
                forbidden()
            for k,v in source.items():
                allowed = expected_params.get(k, "5" if k=="connect_timeout" else opts)
                if v != allowed:
                    forbidden()
        merged = dict(x, **y)
        if any(merged.get(k) != v for k,v in expected_params.items()):
            forbidden()
        return {**expected_params, "hostaddr":"127.0.0.1", "connect_timeout":"5",
                "options":opts, "gssencmode":"disable"}
    # Guard the final single native attempt as well as normal public entry points.
    def checked_attempt(cls, conninfo, *, timeout):
        if cls is not psycopg.Connection or not getattr(local,"native",False):
            forbidden()
        try:
            params = conninfo_to_dict(conninfo)
        except Exception:
            forbidden()
        exact = {**expected_params, "hostaddr":"127.0.0.1", "connect_timeout":"5",
                 "options":opts,"gssencmode":"disable"}
        if params != exact or timeout != 5:
            forbidden()
        return raw_attempt(conninfo, timeout=timeout)
    psycopg.Connection._connect_attempt = classmethod(checked_attempt)
    def identity(c):
        row = c.execute("""SELECT current_database(), current_user, session_user,
                 inet_server_port(), host(inet_server_addr()), current_setting('server_version_num')::int,
                 current_setting('lock_timeout'), current_setting('statement_timeout'),
                 current_setting('transaction_read_only'), pg_backend_pid(),
                 (SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname=current_database()),
                 current_schema(), array_to_string(current_schemas(true),',')""").fetchone()
        require(row[:5] == ("personal_ai_brain_test","personal_ai_app","personal_ai_app",5433,"127.0.0.1")
                and 190000 <= row[5] < 200000 and row[6:9] == ("1s","10s" if MODE=="A" else "3s","on")
                and row[10:] == ("personal_ai_app","public","pg_catalog,public"), "actual connection identity/ownership/timeouts/read-only/search path")
        if not connect_pids:
            emit("CONNECTION_IDENTITY",row[:9],row[9],row[10:])
        connect_pids.add(row[9])
        return row
    class RawReader:
        def __init__(self,c): self.c=c
        def exec_driver_sql(self, sql):
            with self.c.cursor() as cur:
                cur.execute(sql)
                return cur.fetchall()
    def guard_connect(conninfo="", **kwargs):
        context = kwargs.pop("context",None)
        if context is not None and not isinstance(context,AdaptersMap):
            forbidden()
        params = validate_external(conninfo,kwargs)
        if getattr(local,"native",False):
            forbidden()
        local.native=True
        try:
            c = raw_connect("", context=context, **params)
        finally:
            local.native=False
        try:
            c.execute("SET TRANSACTION READ ONLY")
            row = identity(c)
            if PHASE == "migration":
                reader = RawReader(c)
                check_quiescent(reader)
                require(verify_0002_schema(reader), "migration actual connection strict 0002")
                check_empty(reader, "0002_align_check_names")
                require(catalog(reader)==baseline, "actual migration connection preserved baseline")
                check_new_names_absent(reader)
                emit("MIGRATION_IDENTITY", row[:9], row[9], row[10:])
            c.rollback()   # No open verifying transaction returned to SQLAlchemy/Alembic.
            require(c.info.transaction_status == psycopg.pq.TransactionStatus.IDLE, "connection clean")
            return c
        except BaseException:
            c.close()
            raise
    def class_connect(cls, conninfo="", **kwargs):
        if cls is not psycopg.Connection:
            forbidden()
        return guard_connect(conninfo, **kwargs)
    # Negative checks do not call any driver connection. Probes clear only their own violations.
    for bad in ({"host":"example.invalid"}, {"hostaddr":"127.0.0.1"}, {"service":"other"},
                {"dbname":"personal_ai_brain"}, {"port":5432}, {"options":"-c statement_timeout=0"}):
        n=len(violations)
        try:
            validate_external("", {**expected_params, **bad})
        except AssertionError:
            require(len(violations)==n+1, "DSN denial probe")
        else:
            raise RuntimeError("DSN denial failed")
    violations.clear()
    require(validate_external("",expected_params)["hostaddr"]=="127.0.0.1","native target selfcheck")
    psycopg.connect=guard_connect
    psycopg.Connection.connect=classmethod(class_connect)
    from sqlalchemy import create_engine, pool
    from tests.schema_guard import verify_0002_schema, verify_isolated_schema
    from tests import schema_guard as sg
    # All metadata is catalog only; exact rows from old catalog must survive.
    CATALOG_SQL = {
        "relations": """SELECT c.relname, c.oid::int8, c.relkind
          FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace
          WHERE n.nspname='public' AND c.relkind IN ('r','p','i','I','v','m','f','S') ORDER BY c.relname""",
        "columns": """SELECT c.relname,a.attname,a.attnum,format_type(a.atttypid,a.atttypmod),
          a.attnotnull,pg_get_expr(d.adbin,d.adrelid),a.attidentity,a.attgenerated,a.attcollation::int8
          FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace
          JOIN pg_catalog.pg_attribute a ON a.attrelid=c.oid
          LEFT JOIN pg_catalog.pg_attrdef d ON d.adrelid=c.oid AND d.adnum=a.attnum
          WHERE n.nspname='public' AND c.relkind='r' AND a.attnum>0 AND NOT a.attisdropped ORDER BY c.relname,a.attnum""",
        "constraints": """SELECT c.relname,co.conname,co.oid::int8,co.contype,
          pg_get_constraintdef(co.oid,true),co.convalidated,co.condeferrable,co.condeferred,
          co.connoinherit,co.conrelid::int8,co.confrelid::int8,co.conindid::int8,
          co.conkey::text,co.confkey::text,co.confupdtype,co.confdeltype,co.confmatchtype
          FROM pg_catalog.pg_constraint co JOIN pg_catalog.pg_class c ON c.oid=co.conrelid
          JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace WHERE n.nspname='public'
          ORDER BY c.relname,co.conname""",
        "indexes": """SELECT t.relname,i.relname,i.oid::int8,t.oid::int8,x.indisunique,x.indisprimary,
          x.indisvalid,x.indisready,x.indislive,x.indimmediate,x.indnullsnotdistinct,
          pg_get_indexdef(i.oid),pg_get_expr(x.indpred,x.indrelid),x.indkey::text
          FROM pg_catalog.pg_index x JOIN pg_catalog.pg_class t ON t.oid=x.indrelid
          JOIN pg_catalog.pg_class i ON i.oid=x.indexrelid JOIN pg_catalog.pg_namespace n ON n.oid=t.relnamespace
          WHERE n.nspname='public' ORDER BY t.relname,i.relname"""
    }
    def rows(c,sql):
        return [tuple(r) for r in c.exec_driver_sql(sql)]
    def catalog(c):
        return {k:rows(c,v) for k,v in CATALOG_SQL.items()}
    def read_only(c):
        c.exec_driver_sql("SET TRANSACTION READ ONLY")
    def check_quiescent(c):
        require(rows(c,"SELECT count(*) FROM pg_stat_activity WHERE datname=current_database() AND pid<>pg_backend_pid()")==[(0,)], "no other test DB sessions")
    def check_new_names_absent(c):
        require(not rows(c,"""SELECT c.relname FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace
           WHERE n.nspname=\'public\' AND c.relname IN (\'uq_messages_idempotency_key\',\'uq_messages_generation_sequence\',\'uq_messages_conversation_processing\',\'ix_messages_generation_head\')"""),"new relation names absent")
    def check_empty(c,revision):
        require(rows(c,"SELECT version_num FROM public.alembic_version")==[(revision,)],"exact revision")
        require(rows(c,"SELECT (SELECT count(*) FROM public.conversations),(SELECT count(*) FROM public.messages),(SELECT count(*) FROM public.messages WHERE status IN ('PENDING','PROCESSING'))")==[(0,0,0)],"zero rows/unresolved")
    def keyed(cat):
        return {k:{tuple(r[:1 if k=="relations" else 2]):r for r in v} for k,v in cat.items()}
    def digest(value):
        return hashlib.sha256(json.dumps(value,default=str,sort_keys=True).encode()).hexdigest()
    def discrepancy(cat):
        # Only names in the reviewed guard can be displayed for unexpected catalog;
        # unknown identifiers and unreviewed arbitrary definition text are hashed.
        known = {"relations":{(x,) for x in ("alembic_version","conversations","messages")} | {(x[1],) for x in sg._INDEXES_0003},
                 "columns":set(sg._COLUMNS_0003),"constraints":set(sg._CONSTRAINTS_0003)|set(sg._NOT_NULL_0003),
                 "indexes":set(sg._INDEXES_0003)}
        for k,m in keyed(cat).items():
            emit("CATALOG_DIGEST",k,len(m),[(id if id in known[k] else ("unknown",digest(id)),digest(v)) for id,v in m.items()])
            for key,row in m.items():
                if key not in known[k]: continue
                # Safe exact object identity and OID/attnum (numeric only).
                numeric=[x for x in row if type(x) is int]
                emit("CATALOG_OBJECT",k,key,numeric,digest(row))
                # Deparser differences made only from approved tokens (including
                # quoted literals) may be printed; unknown text remains hashed.
                exp=None; actual=None
                if k=="constraints" and key in sg._CONSTRAINTS_0003:
                    exp=sg._CONSTRAINTS_0003[key][1]; actual=row[4]
                elif k=="indexes" and key in sg._INDEXES_0003:
                    u,p,keys,pred=sg._INDEXES_0003[key]
                    exp="CREATE "+("UNIQUE " if u else "")+"INDEX "+key[1]+" ON public."+key[0]+" USING btree ("+keys+")"+(" WHERE "+pred if pred else "")
                    actual=row[11]
                if isinstance(actual,str) and exp is not None:
                    tokenize=lambda v: re.findall(r"\'(?:\'\'|[^\'])*\'|[A-Za-z_][A-Za-z_0-9]*|[0-9]+|[^\s]",v)
                    if len(actual)<=4096 and set(tokenize(actual))<=set(tokenize(exp)):
                        emit("DEPARSE",k,key,actual,exp)
                    else:
                        emit("DEPARSE_HASH",k,key,digest(actual),digest(exp))
    def verify_catalog(c, version):
        cat=catalog(c)
        ok=(verify_0002_schema(c) if version==2 else verify_isolated_schema(c))
        if not ok:
            discrepancy(cat)
            # Preserve expected-key actual catalog detail as hashes; never echo unknown SQL/rows.
            require(False,"strict installed catalog/deparser")
        rev="0002_align_check_names" if version==2 else "0003_generation_queue"
        check_empty(c,rev)
        if version==2: check_new_names_absent(c)
        check_quiescent(c)
        emit("SCHEMA",rev,"strict catalog; zero rows; quiescent")
        return cat
    def check_preserved(before,after):
        a,b=keyed(before),keyed(after)
        expected = {
            "relations":{(name,) for (_,name) in set(sg._INDEXES_0003)-set(sg._INDEXES)},
            "columns":set(sg._COLUMNS_0003)-set(sg._COLUMNS),
            "constraints":(set(sg._CONSTRAINTS_0003)|set(sg._NOT_NULL_0003))-(set(sg._CONSTRAINTS)|set(sg._NOT_NULL)),
            "indexes":set(sg._INDEXES_0003)-set(sg._INDEXES)}
        for k in a:
            require(set(b[k])-set(a[k])==expected[k] and all(b[k].get(n)==v for n,v in a[k].items()),
                    "preserve old catalog OIDs/definitions/flags/attnums and exact additions: "+k)
    def independent(version):
        engine=create_engine(URL,poolclass=pool.NullPool,hide_parameters=True)
        try:
            with engine.connect() as c:
                read_only(c)
                cat=verify_catalog(c,version)
                c.rollback()
                return cat
        finally:
            engine.dispose()
else:
    require("TEST_DATABASE_URL" not in os.environ,"offline no DB credentials")
def run_cutover():
    global PHASE,baseline
    baseline=independent(2)
    emit("CATALOG_0002",baseline)
    # Existing env.py opens its own NullPool connection; guard checks actual connection.
    from alembic.config import Config
    from alembic import command
    from app import config as config_module
    config_module.load_settings=forbidden
    cfg=Config("alembic.ini")
    cfg.set_main_option("sqlalchemy.url",URL.replace("%","%%"))
    require(cfg.get_main_option("sqlalchemy.url")==URL,"Alembic explicit in-memory URL")
    PHASE="migration"
    require(not violations,"no pre-migration guard violations")
    emit("MIGRATION_BEGIN","single explicit 0003 upgrade")
    command.upgrade(cfg,"0003_generation_queue")
    emit("MIGRATION_RETURNED","not yet verified")
    PHASE="postflight"
    after=independent(3)
    emit("CATALOG_0003",after)
    check_preserved(baseline,after)
    require(not violations,"cutover no guard violations")
    emit("CUTOVER_PASS","0003 verified; old metadata preserved; zero rows; no tests")
def run_synthetic():
    from contextlib import asynccontextmanager
    from fastapi import FastAPI
    from fastapi.testclient import TestClient
    seen=[]
    @asynccontextmanager
    async def lifespan(app):
        seen.append("start")
        try: yield
        finally: seen.append("stop")
    app=FastAPI(lifespan=lifespan)
    @app.get("/synthetic")
    def route(): return {"status":"synthetic-ok"}
    with TestClient(app) as client:
        require(type(client._transport).__module__=="starlette.testclient","synthetic transport")
        r=client.get("/synthetic")
        require(r.status_code==200 and r.json()=={"status":"synthetic-ok"},"synthetic response")
    require(seen==["start","stop"] and not any(n=="app" or n.startswith("app.") for n in sys.modules),"synthetic lifecycle no project")
    emit("SYNTHETIC_PASS","response and clean exit")
def run_tests():
    from app.services.generation_workers import GenerationWorkers
    import pytest
    # Offline worker tests use mocked queues/managers, allowed only three known nodes.
    allowed=set(ALLOW_WORKERS)
    active=[None]
    cohorts=[]
    original_start=GenerationWorkers.start
    def guarded_start(self):
        if active[0] not in allowed: forbidden()
        if self not in cohorts: cohorts.append(self)
        return original_start(self)
    GenerationWorkers.start=guarded_start
    expected=dict(EXPECTED)
    numbers={}
    states={}
    warning_counts=Counter()
    class Selection:
        def pytest_warning_recorded(self,warning_message,when,nodeid,location):
            warning_counts[warning_message.category.__name__]+=1
        @pytest.hookimpl(trylast=True)
        def pytest_collection_modifyitems(self,items):
            counts=Counter()
            for item in items:
                base=item.nodeid.split("[",1)[0]
                if base not in expected or (bool(set(item.fixturenames)&{"isolated_database","chat_database","retry_database"}) != PG):
                    forbidden()
                counts[base]+=1
                numbers[item.nodeid]=(base,counts[base])
            require(counts==Counter(expected),"exact node selections and counts/fixture membership")
            emit("COLLECTED",sum(counts.values()),"PG" if PG else "offline")
        def pytest_runtest_logstart(self,nodeid,location):
            active[0]=numbers[nodeid][0]
        @pytest.hookimpl(trylast=True)
        def pytest_runtest_logreport(self,report):
            base,num=numbers[report.nodeid]
            if report.failed or report.skipped or getattr(report,"wasxfail",False):
                states.setdefault(report.nodeid,[]).append("bad")
                crash=getattr(getattr(report,"longrepr",None),"reprcrash",None)
                file=os.path.basename(str(getattr(crash,"path","")))
                line=getattr(crash,"lineno",None)
                emit("NODE_NOT_PASS",base,num,report.when,report.outcome,
                     file if re.fullmatch(r"[A-Za-z0-9_.-]+\.py",file) else "unavailable",
                     line if isinstance(line,int) else None)
            elif report.passed:
                states.setdefault(report.nodeid,[]).append(report.when)
        @pytest.hookimpl(trylast=True)
        def pytest_runtest_teardown(self,item,nextitem):
            require(not violations,"guard violations during case")
        def pytest_runtest_logfinish(self,nodeid,location):
            base,num=numbers[nodeid]
            if states.get(nodeid)==["setup","call","teardown"]:
                emit("NODE_PASS",base,num)
            active[0]=None
            if "bad" in states.get(nodeid,[]) or violations:
                pytest.exit("Stop after unsuccessful required case or guard violation",returncode=1)
    # Guard before collection; no generic test discovery or plugins.
    # PG postflight only after successful pytest exit and all workers stopped.
    code=pytest.main(["-q","-s","-x","--tb=short","-p","no:cacheprovider",
                      *expected.keys()],plugins=[Selection()])
    passed=sum(v==["setup","call","teardown"] for v in states.values())
    require(not any(t.is_alive() for co in cohorts for t in co._threads),"all registered worker threads joined")
    emit("WARNINGS",dict(warning_counts))
    emit("TEST_SUMMARY",int(code),passed,sum(expected.values()),len(violations),len(connect_pids))
    require(code==0 and passed==sum(expected.values()) and not violations,"all required cases passed no skips/xfail")
    if PG:
        emit("PG_PID_COUNT",len(connect_pids),sorted(connect_pids))
        # independent parent-scheduled child postflight occurs only after this child exits.
    else:
        require(not connect_pids,"offline no DB")
try:
    if JOB=="cutover":
        run_cutover()
    elif JOB=="pgcheck":
        independent(3)
    elif JOB=="synthetic":
        run_synthetic()
    else:
        run_tests()
    require(not violations,"final zero guard violations")
    emit("CHILD_PASS",JOB)
except BaseException as exc:
    # Output only a safe exception type, never its message, DSN or full traceback.
    emit("STOP",JOB,type(exc).__name__,len(violations))
    raise SystemExit(1) from None
'@
```

### 4B — Parent watchdog, complete corrected 34 fingerprints, exact status and selectors (text assignment only)

```powershell
$M4Parent = @'
import os, sys, subprocess, pathlib, hashlib, json, time
ROOT=pathlib.Path(r"C:\Users\ayush\Desktop\personal_ai_second_engineering_brain")
BACKEND=ROOT/"backend"
HEAD="59360390e4dcdbe8559b9c7afa7fb4d52cf3be88"
F4="a9d14ebf6d14a03983248556e3799922997c305f"
ORIGIN="https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain.git"
HASHES=dict([
    ["README.md","c6775e064a5c13d35058a2889acf3c9a6a1d6db3ab854d944a9a7c401f928625"],
    ["backend/.env.example","a47d689618bb08113e3931adde142b4e7fe76aff2efab67de634796f4c1144f9"],
    ["backend/alembic/versions/0003_generation_queue.py","bb901c51093e01b4445330ea39b24c14c5c108dbed300700bc3ed0271e781a81"],
    ["backend/app/api/chat_routes.py","1e827c2159b00d0ad1ec1bba81417e9f234ac609477fc76f5c331f5fcd91fa7c"],
    ["backend/app/api/conversation_errors.py","9cec47bd91b5645785377cf5af8092391b37c33b7622672135c5e2dda66d8611"],
    ["backend/app/application.py","272008fb789f05e1454fffb475d28c168cf241eb9ca6690944dc3a8d44c06f37"],
    ["backend/app/db/models.py","7a401eeac2763d4d7591716fdb6ff89f5ccd3c017a8fa210bf8b9eac8e908795"],
    ["backend/app/db/session.py","fd980be5de70cdde592f159a390bdd4bd5779f9ef395adf213f94276a5059528"],
    ["backend/app/main.py","03ad5e069ec644b11b5f50750b3266ec22b245e2cadcf1c58aa562064cf28f2f"],
    ["backend/app/repositories/chat.py","1ec3a768299a7cd1677e3c86c20504b2a7e1ee5305dca54b2142f879452b90c1"],
    ["backend/app/repositories/conversations.py","05eac98096582821fee2ca0948413b03e2ed1effd040164b6107be8fd979fbd1"],
    ["backend/app/schemas/chat.py","54a4d916c8bd66349599d76b2773ad2f057392bdfab2daa003ae793f4364e464"],
    ["backend/app/schemas/conversations.py","17e9cbf49c577f1ded5dc2340798b2cac487b2765f204435088212632cfdb297"],
    ["backend/app/services/chat.py","07ed701a3a596c8685f3847df57a42e35aebb574ec4f47fe52a1a02b601401ae"],
    ["backend/app/services/conversations.py","fe2a7e71b7c7cf731c6ddf4460258b2193eb5cec5f527f545d79dd91b8053f4e"],
    ["backend/app/services/generation_queue.py","904d2910376831d22ba2a36dbe99a04e299b9aa4dce8f07cdc69a9bf936b00e8"],
    ["backend/app/services/generation_state.py","546dc6657638e2d5fd24aec36d01d011a1ab107feb7f1686cfe0c2c396653a24"],
    ["backend/app/services/generation_workers.py","569b02c8ce23fabf7cfa6c9ecf0dda5ec3e69e1a13ebd710ac3e3703bf8bd8de"],
    ["backend/tests/conftest.py","139bf368e26105ca305c31976f4398c880790d1b38ad97662088a781d0d6a226"],
    ["backend/tests/schema_guard.py","65fb2c0eee7f2e490c7662724ee48f2d08400d65909777998b77970a48cdfec3"],
    ["backend/tests/test_chat.py","e6e028e94618c124877b4b9db4980916b0b8608cb38b48ee9f637792ad513b31"],
    ["backend/tests/test_chat_retry.py","a303dbc4066a3bc4ff1fd1528ade3eaa547b1aae181e6f2e36c85052c5a76c36"],
    ["backend/tests/test_config.py","897ca7d468a27c5d596dab512063e52e6872beec580b517b9606dcb35f4f03d1"],
    ["backend/tests/test_conversations.py","8ec276cf40861fef3601bfd21d05ae127c387a12f9b851750504aaab8fb04a10"],
    ["backend/tests/test_db_foundation.py","5bf85ce25c404499fb9e86906a0580833cee8474ff61654d4457ab6c4b501ef5"],
    ["backend/tests/test_dev_route.py","1b404170b8da8bf237ac20aec1ddc75b7568e823685e3856ee0106cd5a393ae6"],
    ["backend/tests/test_f4_constraint_alignment.py","7497f030d8fd00819cd907a567b9d22dfca9509986d777181c3710afc2fcc708"],
    ["backend/tests/test_generation_constraints_pg.py","a6066ddf2ce267eb89179913881c53dba2d9877e0fdfc0a89f1c9e01ece93227"],
    ["backend/tests/test_generation_runtime_offline.py","4783e6683d09b26ba49cfdb7162c7f16bb987f1a94411c447219358ad76d432c"],
    ["backend/tests/test_generation_schema.py","a8a06e5233af958ce80e215b941647d3f3c8832446a6ca268e5d20d9d84020f9"],
    ["backend/tests/test_generation_transactions_pg.py","82d692916e8c2cd8ea68e7ab9a05dc2b67ca81ad8dd1be036adf7e26b29b8c34"],
    ["backend/tests/test_generation_workers_pg.py","6df45d2745ecd84820006bfa0825b3bcb9ebfeda8808ab45f5d0734f8225e6d4"],
    ["backend/tests/test_health.py","90617b4649e13015cfb58dcd2204d6d17ae87126b6aef83c017d21b8ce1793a6"],
    ["backend/tests/test_s5_corrections.py","5ef509abd932fdba512d3e00239fe36c5389fc531c5aa9938ac5ff58027402b2"],
])
STATUS=sorted([
    " M README.md",
    " M backend/.env.example",
    " M backend/app/api/chat_routes.py",
    " M backend/app/api/conversation_errors.py",
    " M backend/app/db/models.py",
    " M backend/app/db/session.py",
    " M backend/app/main.py",
    " M backend/app/repositories/chat.py",
    " M backend/app/repositories/conversations.py",
    " M backend/app/schemas/chat.py",
    " M backend/app/schemas/conversations.py",
    " M backend/app/services/chat.py",
    " M backend/app/services/conversations.py",
    " M backend/tests/conftest.py",
    " M backend/tests/schema_guard.py",
    " M backend/tests/test_chat.py",
    " M backend/tests/test_chat_retry.py",
    " M backend/tests/test_config.py",
    " M backend/tests/test_conversations.py",
    " M backend/tests/test_db_foundation.py",
    " M backend/tests/test_dev_route.py",
    " M backend/tests/test_f4_constraint_alignment.py",
    " M backend/tests/test_health.py",
    " M backend/tests/test_s5_corrections.py",
    "?? backend/alembic/versions/0003_generation_queue.py",
    "?? backend/app/application.py",
    "?? backend/app/services/generation_queue.py",
    "?? backend/app/services/generation_state.py",
    "?? backend/app/services/generation_workers.py",
    "?? backend/tests/test_generation_constraints_pg.py",
    "?? backend/tests/test_generation_runtime_offline.py",
    "?? backend/tests/test_generation_schema.py",
    "?? backend/tests/test_generation_transactions_pg.py",
    "?? backend/tests/test_generation_workers_pg.py",
])
BATCHES=[
    ["pure schema/runtime", 45, 0, [
        ["tests/test_f4_constraint_alignment.py::test_fake_upgrade_and_inverse_preserve_catalog",1],
        ["tests/test_f4_constraint_alignment.py::test_preconditions_reject_before_any_rename",9],
        ["tests/test_f4_constraint_alignment.py::test_post_rename_mismatch_raises",1],
        ["tests/test_f4_constraint_alignment.py::test_offline_sql_fails_closed",1],
        ["tests/test_f4_constraint_alignment.py::test_exact_schema_guard_accepts_expected_catalog",1],
        ["tests/test_f4_constraint_alignment.py::test_schema_guard_rejects_drift",18],
        ["tests/test_f4_constraint_alignment.py::test_revision_chain_and_orm_names",1],
        ["tests/test_generation_runtime_offline.py::test_db_timestamp_exact_lease_boundary",3],
        ["tests/test_generation_runtime_offline.py::test_legacy_failure_and_reserved_marker",1],
        ["tests/test_generation_runtime_offline.py::test_named_unique_collision_only",1],
        ["tests/test_generation_runtime_offline.py::test_sequence_never_wraps",1],
        ["tests/test_generation_runtime_offline.py::test_claim_sql_uses_conversation_skip_locked_and_no_age_budget",1],
        ["tests/test_generation_runtime_offline.py::test_transaction_commit_boundary",3],
        ["tests/test_generation_runtime_offline.py::test_unconfirmed_claim_never_invokes_model",1],
        ["tests/test_generation_runtime_offline.py::test_finalization_fault_does_not_invoke_twice",2],
        ["tests/test_generation_runtime_offline.py::test_two_busy_workers_available_stop_and_independent_disposal",1],
        ["tests/test_generation_runtime_offline.py::test_one_live_worker_is_available_and_worker_fault_logs_are_sanitized",1],
        ["tests/test_generation_runtime_offline.py::test_shared_join_budget_and_no_new_cohort_while_lingering",1],
        ["tests/test_generation_schema.py::test_migration_only_additive_after_frozen_baseline",1],
        ["tests/test_generation_schema.py::test_precondition_rejects_before_ddl",10],
        ["tests/test_generation_schema.py::test_offline_and_downgrade_fail_closed",1],
        ["tests/test_generation_schema.py::test_frozen_baseline_matches_accepted_guard",1],
        ["tests/test_generation_schema.py::test_orm_ddl_names_types_and_predicates",1],
        ["tests/test_generation_schema.py::test_0003_schema_guard_accepts_exact_fake_snapshot",1],
        ["tests/test_generation_schema.py::test_0003_guard_rejects_fake_drift",9],
        ["tests/test_generation_schema.py::test_admission_active_and_failure_truth_table",22],
        ["tests/test_generation_schema.py::test_legacy_terminal_and_assistant_truth_table",13],
        ["tests/test_generation_schema.py::test_counter_truth_table",3],
        ["tests/test_generation_schema.py::test_simulated_unique_and_head_predicates",1],
    ]],
    ["pure other", 45, 0, [
        ["tests/test_chat.py::test_openapi_async_contract",1],
        ["tests/test_config.py::test_load_settings_defaults",1],
        ["tests/test_config.py::test_load_settings_rejects_invalid_values",15],
        ["tests/test_db_foundation.py::test_database_url_optional_in_load_settings",1],
        ["tests/test_db_foundation.py::test_database_manager_raises_safe_error_when_unconfigured",1],
        ["tests/test_db_foundation.py::test_database_manager_lazy_engine_uses_hide_parameters_and_closes_session",1],
        ["tests/test_db_foundation.py::test_metadata_contains_approved_tables_constraints_and_indexes",1],
        ["tests/test_db_foundation.py::test_alembic_config_discovers_generation_revision",1],
        ["tests/test_groq_adapter.py::test_success_maps_content_and_usage",1],
        ["tests/test_groq_adapter.py::test_empty_output_raises_normalized_error",1],
        ["tests/test_groq_adapter.py::test_truncated_output_raises_normalized_error",1],
        ["tests/test_groq_adapter.py::test_transient_500_retries_max_two_times_and_succeeds",1],
        ["tests/test_groq_adapter.py::test_rate_limit_respects_retry_after_under_cap",1],
        ["tests/test_groq_adapter.py::test_rate_limit_over_30s_stops_without_retrying",1],
        ["tests/test_groq_adapter.py::test_auth_error_never_retried_and_no_secret_leak",1],
        ["tests/test_groq_adapter.py::test_invalid_request_never_retried",1],
        ["tests/test_groq_adapter.py::test_timeout_retries_max_two_times_then_raises_timeout",1],
        ["tests/test_groq_adapter.py::test_connection_error_retries_exhausted",1],
        ["tests/test_groq_adapter.py::test_rate_limit_retries_exhausted",1],
        ["tests/test_groq_adapter.py::test_rate_limit_http_date_over_cap_stops_immediately",1],
        ["tests/test_groq_adapter.py::test_non_retryable_provider_errors",3],
        ["tests/test_groq_adapter.py::test_5xx_respects_retry_after_under_cap",1],
        ["tests/test_groq_adapter.py::test_5xx_retry_after_over_cap_stops_immediately",1],
        ["tests/test_groq_adapter.py::test_5xx_http_date_retry_after_over_cap_stops_immediately",1],
        ["tests/test_groq_adapter.py::test_5xx_http_date_retry_after_under_cap_retries",1],
        ["tests/test_groq_adapter.py::test_total_duration_exceeded_stops_before_sleep",1],
        ["tests/test_groq_adapter.py::test_total_duration_clamps_per_attempt_timeout",1],
        ["tests/test_prompts_service.py::test_build_single_turn_messages_separates_roles",1],
        ["tests/test_prompts_service.py::test_build_single_turn_messages_rejects_empty",1],
        ["tests/test_prompts_service.py::test_model_service_passes_approved_model_and_config",1],
        ["tests/test_prompts_service.py::test_model_service_empty_message_raises_normalized_error",1],
        ["tests/test_s5_corrections.py::test_config_parse_traceback_does_not_echo_invalid_value",2],
        ["tests/test_s5_corrections.py::test_configurable_model_id_still_accepted",1],
        ["tests/test_s5_corrections.py::test_groq_constructor_failure_has_safe_configuration_error",1],
    ]],
    ["health/lazy DB", 45, 0, [
        ["tests/test_db_foundation.py::test_health_works_without_database_url_and_with_database_url_lazily",1],
        ["tests/test_health.py::test_health_endpoint_returns_ok",1],
    ]],
    ["development route", 45, 0, [
        ["tests/test_dev_route.py::test_dev_route_disabled_outside_development",4],
        ["tests/test_dev_route.py::test_dev_route_enabled_in_development_returns_response",1],
        ["tests/test_dev_route.py::test_dev_route_maps_model_error_safely",1],
    ]],
    ["chat validation and uncertainty", 60, 0, [
        ["tests/test_chat.py::test_chat_route_is_available_without_configured_database",2],
        ["tests/test_chat.py::test_invalid_chat_is_rejected_before_database_or_model_access",8],
        ["tests/test_chat.py::test_missing_fields",3],
        ["tests/test_chat.py::test_commit_uncertainty_is_safe_offline",2],
    ]],
    ["retry validation", 45, 0, [
        ["tests/test_chat_retry.py::test_retry_route_validates_uuid_and_is_safe_without_database",2],
    ]],
    ["S5 safe faults", 60, 0, [
        ["tests/test_s5_corrections.py::test_unsupported_database_driver_is_rejected_before_engine_creation",4],
        ["tests/test_s5_corrections.py::test_missing_supported_driver_is_safe_and_lazy",1],
        ["tests/test_s5_corrections.py::test_development_validation_does_not_echo_rejected_input",3],
        ["tests/test_s5_corrections.py::test_dev_unexpected_generation_error_preserves_safe_error_shape",3],
    ]],
    ["conversation routes", 60, 0, [
        ["tests/test_conversations.py::test_invalid_request_is_safe_before_database_access",5],
        ["tests/test_conversations.py::test_create_validation_and_missing_database",1],
        ["tests/test_conversations.py::test_database_error_does_not_expose_details",1],
        ["tests/test_conversations.py::test_unexpected_database_error_is_safe",1],
        ["tests/test_conversations.py::test_invalid_database_url_returns_safe_503",3],
        ["tests/test_conversations.py::test_database_pool_timeout_returns_safe_503",1],
    ]],
    ["test_chat.py", 120, 1, [
        ["tests/test_chat.py::test_chat_unknown_conversation_has_no_side_effects",1],
        ["tests/test_chat.py::test_chat_commits_pending_and_processing_before_generation",1],
        ["tests/test_chat.py::test_terminal_model_errors_preserve_and_fail_the_same_user",9],
        ["tests/test_chat.py::test_queue_capacity_conflict_precedence_and_worker_unavailability",1],
        ["tests/test_chat.py::test_claim_failure_skips_generation_and_preserves_pending",1],
        ["tests/test_chat.py::test_assistant_insert_failure_rolls_back_completion",1],
    ]],
    ["test_chat_retry.py (nonworker)", 120, 1, [
        ["tests/test_chat_retry.py::test_retry_missing_and_pending_noop",1],
        ["tests/test_chat_retry.py::test_fifo_failed_tail_and_retry_conflicts",1],
        ["tests/test_chat_retry.py::test_stale_reservation_at_full_queue_fences_immediately_and_after_new_claim",2],
        ["tests/test_chat_retry.py::test_valid_late_owner_without_supersession",1],
        ["tests/test_chat_retry.py::test_failed_retry_full_keeps_metadata_and_counter",1],
        ["tests/test_chat_retry.py::test_concurrent_key_deliveries_independent_sessions",2],
        ["tests/test_chat_retry.py::test_two_orphans_block_only_own_conversations_and_skip_locked",1],
    ]],
    ["existing real workers", 60, 1, [
        ["tests/test_chat_retry.py::test_real_workers_two_slots_automatic_next_and_restart",1],
    ]],
    ["test_conversations.py", 120, 1, [
        ["tests/test_conversations.py::test_postgres_conversations_and_app_recreation",1],
    ]],
    ["test_s5_corrections.py", 120, 1, [
        ["tests/test_s5_corrections.py::test_persistent_unexpected_failure_fails_only_owned_user",6],
        ["tests/test_s5_corrections.py::test_unexpected_model_failure_does_not_hide_failed_state_persistence_error",1],
        ["tests/test_s5_corrections.py::test_long_retry_after_allows_explicit_retry_but_stops_adapter_retries",2],
        ["tests/test_s5_corrections.py::test_valid_late_model_reply_persists_under_owning_attempt",1],
        ["tests/test_s5_corrections.py::test_nul_in_chat_input_is_rejected_before_persisting_or_generating",1],
        ["tests/test_s5_corrections.py::test_nul_in_model_output_fails_user_without_assistant_insert",1],
        ["tests/test_s5_corrections.py::test_conversation_offset_accepts_postgres_bigint_max_and_rejects_next_value",1],
        ["tests/test_s5_corrections.py::test_completion_commit_failure_rolls_back_user_and_reply",1],
    ]],
    ["test_generation_transactions_pg.py", 180, 1, [
        ["tests/test_generation_transactions_pg.py::test_named_key_backstop_rolls_back_entire_admission",2],
        ["tests/test_generation_transactions_pg.py::test_other_unique_violation_is_not_replayed",1],
        ["tests/test_generation_transactions_pg.py::test_real_lock_timeout_refusal_is_safe_and_read_only",2],
        ["tests/test_generation_transactions_pg.py::test_unconfirmed_commit_reconciles_actual_durable_state",6],
        ["tests/test_generation_transactions_pg.py::test_distinct_send_fifo_and_capacity_race",4],
        ["tests/test_generation_transactions_pg.py::test_concurrent_retry_has_one_durable_transition",2],
        ["tests/test_generation_transactions_pg.py::test_terminal_vs_recovery_lock_orders",4],
        ["tests/test_generation_transactions_pg.py::test_real_pg_clock_exact_retry_boundary",3],
        ["tests/test_generation_transactions_pg.py::test_all_replays_at_full_capacity_are_read_only",1],
        ["tests/test_generation_transactions_pg.py::test_legacy_failed_retry_preserves_keyless_user_and_history",1],
        ["tests/test_generation_transactions_pg.py::test_retry_claim_and_reply_faults_leave_recoverable_same_user",1],
        ["tests/test_generation_transactions_pg.py::test_fake_inference_result_cannot_write_after_replacement",2],
    ]],
    ["test_generation_constraints_pg.py", 180, 1, [
        ["tests/test_generation_constraints_pg.py::test_real_check_violation_rolls_back_counter_and_message",18],
        ["tests/test_generation_constraints_pg.py::test_real_legacy_nulls_assistant_fields_and_counter",1],
        ["tests/test_generation_constraints_pg.py::test_real_unique_race_commit_or_rollback",8],
    ]],
    ["test_generation_workers_pg.py", 60, 1, [
        ["tests/test_generation_workers_pg.py::test_real_workers_orphan_independence_resource_release_and_restart",1],
    ]],
]
# CHILD is supplied by the common PowerShell text block.
def require(ok,label):
    if not ok:
        print("PARENT CHECK FAILED:",label,flush=True)
        raise RuntimeError(label)
# Allowlist only OS essentials; no inherited PG*, proxy, provider, dotenv,
# runtime URL, pytest plugin/config, agent or unrelated secret variables.
os_keys={"SYSTEMROOT","WINDIR","PATH","TEMP","TMP","LOCALAPPDATA","APPDATA","USERPROFILE",
         "COMSPEC","SYSTEMDRIVE","HOMEDRIVE","HOMEPATH","PROCESSOR_ARCHITECTURE",
         "NUMBER_OF_PROCESSORS","PATHEXT","OS"}
env0={k:v for k,v in os.environ.items() if k.upper() in os_keys}
env0["GIT_OPTIONAL_LOCKS"]="0"
env0["PYTEST_DISABLE_PLUGIN_AUTOLOAD"]="1"
PRIVATE_URL=os.environ.get("TEST_DATABASE_URL")
require(bool(PRIVATE_URL),"explicit credential prompt required")
require(MODE in ("A","B"),"invalid stage")
require(pathlib.Path.cwd().resolve()==BACKEND.resolve(),"wrong cwd")
require(pathlib.Path(sys.executable).resolve()==(BACKEND/".venv/Scripts/python.exe").resolve(),"wrong interpreter")
def git(*args):
    p=subprocess.run(["git","-C",str(ROOT),*args],env=env0,stdout=subprocess.PIPE,stderr=subprocess.PIPE,timeout=15)
    require(p.returncode==0,"git checkpoint command failed")
    return p.stdout.decode("utf-8","strict").rstrip("\r\n")
def checkpoint(label):
    require(pathlib.Path(git("rev-parse","--show-toplevel")).resolve()==ROOT.resolve(),"wrong root")
    require(git("remote","get-url","origin")==ORIGIN,"origin mismatch")
    require(git("branch","--show-current")=="main","branch mismatch")
    require(git("rev-parse","HEAD")==HEAD and git("rev-parse","origin/main")==HEAD,"commit mismatch")
    git("diff","--quiet",F4,"HEAD")
    require(sorted(git("status","--porcelain=v1","--untracked-files=all").splitlines())==STATUS,"working status drift")
    require(not git("diff","--cached","--name-only"),"staged diff")
    for name,wanted in HASHES.items():
        require(hashlib.sha256((ROOT/name).read_bytes()).hexdigest()==wanted,"hash mismatch: "+name)
    git("diff","--check");git("diff","--cached","--check")
    print(label,"PASS: main/F4, 24 modified + 10 untracked, 34/34 hashes, staged empty, whitespace OK",flush=True)
def child_job(job, timeout, expected=(), workers=()):
    use_pg=job in ("cutover","pgcheck","pgtest")
    env=dict(env0)
    if use_pg: env["TEST_DATABASE_URL"]=PRIVATE_URL
    # The child code travels through stdin; no secret or DSN in argv or code.
    source="MODE="+repr(MODE)+"\nJOB="+repr(job)+"\nEXPECTED="+repr(list(expected))+"\nALLOW_WORKERS="+repr(list(workers))+"\n"+CHILD
    print("START",job,"deadline",timeout,"expected",sum(x[1] for x in expected),flush=True)
    start=time.monotonic()
    p=subprocess.Popen([sys.executable,"-I","-B","-u","-"],stdin=subprocess.PIPE,stdout=subprocess.PIPE,
                       stderr=subprocess.STDOUT,cwd=str(BACKEND),env=env)
    expired=False
    try:
        data,_=p.communicate(source.encode("utf-8"),timeout=timeout)
    except subprocess.TimeoutExpired:
        expired=True
        p.kill()
        data,_=p.communicate()
    except BaseException:
        p.kill();p.communicate();raise
    # Only trusted runner protocol records. Raw pytest/driver/traceback/logs
    # are never emitted (including timeout output); report known nodes and
    # safe phase/metadata instead.
    # Controlled child emit omits credentials; no raw child output is printed.
    safe=[]
    for line in data.decode("utf-8","replace").splitlines():
        if not line.startswith("M4|"): continue
        parts=line.split("|",2)
        if len(parts)!=3 or parts[1] not in {"GUARD","PAIR","CHECK_FAILED","STOP","SCHEMA","MIGRATION_IDENTITY",
            "CONNECTION_IDENTITY","WARNINGS","CATALOG_0002","CATALOG_0003","CATALOG_DIGEST","CATALOG_OBJECT","DEPARSE","DEPARSE_HASH","MIGRATION_BEGIN",
            "MIGRATION_RETURNED","CUTOVER_PASS","SYNTHETIC_PASS","COLLECTED","NODE_PASS","NODE_NOT_PASS","TEST_SUMMARY",
            "PG_PID_COUNT","CHILD_PASS"}: continue
        try: payload=json.loads(parts[2])
        except Exception: continue
        safe.append((parts[1],payload))
        print("M4|"+parts[1]+"|"+json.dumps(payload,ensure_ascii=True,separators=(",",":")),flush=True)
    if expired:
        print("WATCHDOG STOP: exact owned child killed and reaped; no further DB actions",flush=True)
        raise RuntimeError("watchdog timeout")
    print("WATCHDOG EXIT",job,p.returncode,"elapsed",round(time.monotonic()-start,2),flush=True)
    require(p.returncode==0 and safe[-1:]==[("CHILD_PASS",[job])],"child did not complete successfully")
    if expected:
        wanted=sum(n for _,n in expected)
        reports=[a for k,a in safe if k=="TEST_SUMMARY"]
        require(len(reports)==1 and reports[0][:4]==[0,wanted,wanted,0],"exact test evidence missing")
        require(sum(k=="NODE_PASS" for k,_ in safe)==wanted and not any(k=="NODE_NOT_PASS" for k,_ in safe),"case evidence mismatch")
    return sum(n for _,n in expected)
ok=False
passed_offline=passed_pg=0
try:
    checkpoint("PREFLIGHT")
    if MODE=="A":
        child_job("cutover",45)
        print("A COMPLETE: verification successful; B NOT EXECUTED",flush=True)
    else:
        # Entire B separately authorized only after recorded verified A.
        child_job("pgcheck",30)
        for i,(label,deadline,pg,selectors) in enumerate(BATCHES):
            if i==2:
                child_job("synthetic",25)
            allow=[n for n,_ in selectors if n in {
                "tests/test_generation_runtime_offline.py::test_two_busy_workers_available_stop_and_independent_disposal",
                "tests/test_generation_runtime_offline.py::test_one_live_worker_is_available_and_worker_fault_logs_are_sanitized",
                "tests/test_generation_runtime_offline.py::test_shared_join_budget_and_no_new_cohort_while_lingering",
                "tests/test_chat_retry.py::test_real_workers_two_slots_automatic_next_and_restart",
                "tests/test_generation_workers_pg.py::test_real_workers_orphan_independence_resource_release_and_restart"}]
            print("BATCH",i+1,label,flush=True)
            if pg:
                child_job("pgcheck",30)
                n=child_job("pgtest",deadline,selectors,allow)
                child_job("pgcheck",30)
                passed_pg+=n
            else:
                passed_offline+=child_job("offline",deadline,selectors,allow)
            print("CONFIRMED COMPLETE BATCHES",passed_offline,"offline;",passed_pg,"PG with zero-row postflight",flush=True)
        child_job("pgcheck",30)
        require((passed_offline,passed_pg)==(210,96),"full expected counts")
        print("B COMPLETE: 306/306, zero failed/skipped/xfail/violations, final strict 0003 zero rows",flush=True)
    ok=True
except BaseException as exc:
    print("STOP:",type(exc).__name__,"review preceding safe markers; no retry/repair/automatic post-check",flush=True)
    if MODE=="A":
        print("Migration outcome UNKNOWN unless CUTOVER_PASS + watchdog success observed; no new DB action.",flush=True)
    else:
        print("Complete batches:",passed_offline,"of 210 offline;",passed_pg,"of 96 PG. Remaining unverified.",flush=True)
finally:
    try:
        checkpoint("POSTFLIGHT")
    except BaseException:
        ok=False
        print("POSTFLIGHT STOP: source checkpoint discrepancy",flush=True)
    PRIVATE_URL=None
raise SystemExit(0 if ok else 1)
'@
```

### 4C — Stage wrapper definition (does not run until explicitly invoked)

```powershell
function Invoke-M4ReviewedStage {
    [CmdletBinding()]
    param([Parameter(Mandatory)][ValidateSet('A','B')][string]$Stage)
    $ErrorActionPreference = 'Stop'
    $expected = @{
        A = '4d18125342df0ac192e763d241654233386ec76caf55ea94c4a378efa0960af6'
        B = '9ba7c8f30e091b241eea2f8056a282634fceac0eddbb54e450e2780b3061191f'
    }
    $child = $M4Child.Replace("`r`n", "`n").TrimEnd([char]10)
    $parent = $M4Parent.Replace("`r`n", "`n").TrimEnd([char]10)
    $scriptText = "MODE = '$Stage'`nCHILD = r'''`n" + $child + "`n'''`n" + $parent + "`n"
    $sha = [Security.Cryptography.SHA256]::Create()
    try {
        $actual = [BitConverter]::ToString($sha.ComputeHash([Text.UTF8Encoding]::new($false).GetBytes($scriptText))).Replace('-','').ToLowerInvariant()
    } finally { $sha.Dispose() }
    if ($actual -ne $expected[$Stage]) { throw 'STOP: staged procedure fingerprint differs' }
    if ((Get-Location).Path -ne 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend') {
        throw 'STOP: wrong backend working directory'
    }
    if (-not (Test-Path -LiteralPath '.\.venv\Scripts\python.exe' -PathType Leaf)) { throw 'STOP: existing venv unavailable' }
    if (Test-Path Env:TEST_DATABASE_URL) { throw 'STOP: existing process URL; use a fresh ordinary PowerShell terminal' }
    $confirm = Read-Host "Only after explicit review/authorization and all test DB writers quiesced, type REVIEWED-$Stage-QUIESCED"
    if ($confirm -cne "REVIEWED-$Stage-QUIESCED") { throw 'STOP: confirmation missing' }
    $secure = $null
    $ptr = [IntPtr]::Zero
    $plain = $null
    try {
        $secure = Read-Host 'Enter isolated personal_ai_app password (hidden)' -AsSecureString
        if ($secure.Length -eq 0) { throw 'STOP: empty password' }
        $ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure)
        $plain = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)
        $env:TEST_DATABASE_URL = 'postgresql+psycopg://personal_ai_app:' + [Uri]::EscapeDataString($plain) + '@127.0.0.1:5433/personal_ai_brain_test'
        [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
        $ptr = [IntPtr]::Zero
        $plain = $null
        $scriptText | .\.venv\Scripts\python.exe -I -B -u -
        if ($LASTEXITCODE -ne 0) { throw 'STOP: procedure returned nonzero; report safe output for review' }
    } catch {
        throw 'STOP: stage did not complete; do not retry, repair, or start next stage'
    } finally {
        if ($ptr -ne [IntPtr]::Zero) { [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr) }
        $plain = $null
        if ($null -ne $secure) { $secure.Dispose() }
        if (Test-Path Env:TEST_DATABASE_URL) { Remove-Item -LiteralPath Env:TEST_DATABASE_URL }
    }
}
```

## 5. Procedure A only — NOT YET AUTHORIZED

After separate approval of A and verification of corrected checkpoint, stage §4A–C. Quiescence confirmation phrase is additional guard, not substitute for review/authorization. Execute only this invocation:

```powershell
Invoke-M4ReviewedStage -Stage A
```

Expected only on actual success: PREFLIGHT PASS; guard selfcheck; CONNECTION_IDENTITY personal_ai_brain_test/personal_ai_app/port 5433/19/1s/10s/on/public; strict schema 0002/zero rows/quiescent, CATALOG_0002 baseline; MIGRATION_BEGIN and actual MIGRATION_IDENTITY (read-only verification rolled back before Alembic begins), exact reviewed command.upgrade('0003_generation_queue') once; MIGRATION_RETURNED not yet proof; strict 0003/zero rows/quiescent, CATALOG_0003, exact preserved old metadata and expected additions, CUTOVER_PASS, exact child watchdog exit 0, A COMPLETE and source POSTFLIGHT PASS. A uses native fixed connect_timeout 5s, lock_timeout 1000ms, statement_timeout 10000ms, NullPool (no pool checkout waiting), 45s outer deadline, 15s git per command. All checks must pass. No regression/other DDL. Review output and obtain separate authorization for B. If any failed guard, timeout, unknown commit, unexpected scope/state or deparser spelling, STOP. No automatic rollback claim; no read-only check after failed command except under separately reviewed authorization, no retry or fix.

## 6. Procedure B — NOT YET AUTHORIZED, separate after verified A

After separate review and approval of **successful A**, B and corrected fingerprint, re-stage §4A–C in a fresh ordinary PowerShell terminal; user quiescence and hidden password prompt repeated. Execute only the B invocation:

```powershell
Invoke-M4ReviewedStage -Stage B
```

B does not invoke migration. Initial strict 0003 identity/read-only/zero-row/quiescence preflight. Two offline pure batches; separate synthetic identity/clean lifespan gate before six offline HTTP batches; offline children no DB credential and every psycopg entry denied. PG-only children verify identity, numerical target, 5s connect timeout, 1s lock/3s statement, read-only probe rollback and IDLE before returning any connection, explicit actual fixed worker tests only; fixture engine pool_timeout=2, manager worker dedicated pool size1, no new runtime changes. Each PG batch preceded and followed by independent strict 0003 zero-row/quiescence child check, and final independent check. Exact base selectors and expands, collection fixture membership, report per case, all worker threads joined, no cache/plugins/bytecode, no app.main or production server, model fakes only. Fake SDK stubs permitted by owner test monkeypatch only, actual Groq constructor and HTTP transports denied. 306 expected provisional cases; report actual successful fully completed batches only, not tests unexecuted. A PG test child can report successful cases but if postcheck fails its batch isn't counted as fully verified. Successful output expected B COMPLETE 306/306, zero fail/skip/xfail/violations, final strict 0003/zero rows, source POSTFLIGHT PASS. Warnings category counts only, compare existing known warning. Safe PID evidence includes independently verified actual native connection PIDs; concurrency/pg_blocking_pids assertions in named test cases (not simulated or extra DB query), no assertion evidence claim until actual test pass. If any stage fails, no later tests, no unknown-row cleanup; review previously emitted safe markers and no blind retry. Share only safe structured output.

## 7. Final STOP and readiness

Correction verified statically, no material application defect proven. Both exact isolated procedures prepared and statically compilable, *not executed*. No DB read/probe/connect/DDL/tests/provider, .env read, runtime startup, install, frontend/deployment, source Git writes or source publication. No main/PG16 access, no migration or integration acceptance. Only this report in records repository. Pre/postflight confirmed exact 24+10, one intended prior hash changed and 33 unchanged; source HEAD/origin/main/live remain F4. M4-S1/S2/S3 remain OPEN. ChatGPT High for technical review of both exact commands (A first), Codex High for subsequent bounded integration work after approvals; choose actual available UI model/effort, no assumed model menu. **STOP for ChatGPT review and Ayush's explicit A-only authorization. B separately gated.**
