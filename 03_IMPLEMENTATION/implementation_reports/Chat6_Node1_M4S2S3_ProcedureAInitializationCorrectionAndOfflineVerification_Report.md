# Chat 6 / Node 1 / Day 6 — M4-S2/S3 Procedure A initialization correction and offline verification
31 December 2026 IST | **CORRECTED PROCEDURE PREPARED AND OFFLINE-VERIFIED — STOP. Not live execution authorization.**

## 1. Authority, scope, diagnosis
[Approved correction instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/e2d3c3632f9c5146082d60dbf86893de95d93d00/03_IMPLEMENTATION/prompts/Chat6_Node1_Instruction_M4S2S3_ProcedureAInitializationCorrectionAndOfflineVerification.md); [accepted investigation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/af6bf820ed672d5416bf710dd350d21dd260afdf/05_DEBUGGING/investigations/Chat6_Node1_M4S2S3_ProcedureAInitializationFailure_Investigation_Report.md); [pinned original](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/20c17bc4e80d52e8bad05adfb232f5e386ced351/03_IMPLEMENTATION/implementation_reports/Chat6_Node1_M4S2S3_WorkerTestCorrectionAndIsolatedPGProcedure_Report.md), §4A–C, §5–6. Optional user-side diagnostic skipped by explicit decision. Prior reproduced failure: SQLAlchemy 2.0.59 compat.py:54 calls platform.machine(); CPython 3.11.7 Windows platform.py:958/856/371/284 attempts a shell subprocess. Audit denies before process creation. Historical raw exception remains unobserved; no evidence of password error, DB state unknown.

## 2. Targeted correction versus pinned original (only staged runner text)
- **Child after selfcheck:** guarded platform discovery for Windows CPython 3.11.7. Before and after, assert zero violations. Original platform.py:263–296 shell helper and :363–374 native fallback were inspected. Use the real `sys.getwindowsversion().platform_version` triple (the stdlib's existing fallback source), validated numeric and version-specific. Temporarily substitute only `platform._syscmd_ver` for the single standard `platform.uname()` cache-population call; the substitute provides native version and preserves supplied system/release. Check system, version, nonempty machine; restore original helper in finally. No subprocess allowed, guard remains in place, no globally invented platform identity, no unguarded SQLAlchemy pre-import. Standard uname cache is populated with native version (can differ from shell-reported version; no claim of exact shell equivalence), machine from existing stdlib logic. On this Windows venv compatibility proven offline. Other Windows Python versions fail closed; non-Windows branch does not use this override and is not tested. Shared B offline branch benefits because SQLAlchemy may first be imported later during dispatched tests; only initialization verified, not those later imports/tests.
- **Child bootstrap and dispatch:** remove late-only handler, use parent-generated outer try around compile/exec of entirety of child, including initial import. Phase labels and exception classes from fixed lists; unknown class becomes UnknownException. Nonzero exit, no raw exception, message, traceback, DSN, locals, or environment. No source location in STOP to avoid arbitrary file data. Original child guard remains; explicit subprocess/os.system selfcheck and fail if preexisting violations prior to selfcheck/DSN clear; clear only exact expected probe increments. Ready marker requires zero violations. No guard violations ignored. All original job bodies, selector sets, DB and native constraints, schema/ownership/quiescence, exact revision, migration and preservation checks retained. 
- **Parent**: child_source uses trusted literal config and complete protected compile/exec. Strict payload validation for all protocol kinds, including fixed phase/status, known selector and ordinal, typed counts/IDs, warning allowlist, digest format, exact isolated identity; malformed/unknown M4 records (including extra fields, duplicate JSON keys, NaN) fail closed before any record is printed. Non-protocol raw child output remains discarded. Only exact owned child killed/reaped on watchdog; STOP/CHECK_FAILED prohibits success; single GUARD/INIT/final CHILD_PASS and cutover marker sequence required alongside zero exit; existing exact-case evidence checks preserved. Environment builds allowlist without reading unrelated env values. No changes to deadlines or orchestration.
- **Evidence representation decision:** strict live catalog verification and exact old metadata preservation are unchanged; to avoid allowing arbitrary strings through the parent, raw catalog/deparser text is replaced by complete catalog SHA256 + category row counts, discrepancy key/row/deparser hashes, numeric object IDs, fixed categories. Index expected expression digest now hashes the reviewed schema guard tuple rather than reconstructed SQL; actual digest hashes deparser text (not equal by construction). These are diagnostic fingerprints, not a replacement for strict catalog checks. WARNING categories are allowlisted, others counted as OtherWarning; NODE_NOT_PASS file basename restricted to selected test filenames else unavailable. This loses raw SQL/known object name detail and potentially precise unknown warning category, intentionally safer; reviewer must accept evidence-format change. No migration, application, DB test, or worker logic altered.
- **PowerShell wrapper:** only stage composition hashes replaced. Existing confirmation, credential prompt, canonical isolated target, postflight, cleanup and no retry unchanged. Old A/B hashes must never be used. No authorized invocation yet.

## 3. Offline evidence (executed, no live jobs)
Used existing backend venv Windows CPython 3.11.7. Probe harness parses full corrected child, parent and exact composed A/B text. Each fresh subprocess used `-I -B -u -`, stdin, 20s bounded communicate and owned-child kill/reap on interruption, clean OS allowlist, dummy percent-encoded credential only for synthetic PG branch. A/B mode/job selections were **inert initialization branch selectors**, dispatch truncated before any actual job. Explicit extra audit additionally denies all socket bind/connect/DNS/subprocess/os.system and app/Alembic/pytest import; raw_connect/raw_attempt replaced by unconditional denial; psycopg.generators.connect_start and connect replaced by denial. No actual engine connect, database, provider, application startup or test execution. No real secret or .env read. A and B initialized through full definition phase, including previously failing SQLAlchemy import, target parsing, six negative DSN checks, positive parser check, private guard install, schema_guard imports and ready/no violations; offline B branch verified no DB credential and ready. Neither B test collection nor actual dispatch ran.

| Probe | Exit | Safe evidence |
|---|---:|---|
| A_INIT | 0 | GUARD selfcheck passed; INIT ready |
| B_PG_INIT | 0 | GUARD; INIT ready |
| B_OFFLINE_INIT | 0 | GUARD; INIT ready |
| EARLY | 1 | STOP bootstrap ImportError (dummy exception message suppressed) |
| GUARD | 1 | GUARD; INIT; STOP ready AssertionError (simulated audit event via original audit, no process attempted) |
| NATIVE | 1 | GUARD; INIT; STOP ready AssertionError (valid dummy parameters hit raw native denial stub, not libpq) |
| EARLY_VIOLATION | 1 | CHECK_FAILED no violations before selfcheck; STOP selfcheck RuntimeError (deliberately injected/caught denial still fails) |
| PROTOCOL_REJECT | 8/8 | Unknown marker, invalid INIT, arbitrary exception name, duplicate keys, unsafe catalog value, unauthorized node, unsafe label, invalid JSON rejected |
| SUCCESS_GATE | pass | Cutover missing markers, nonzero exit, STOP + success marker rejected; valid synthetic offline shape accepted. |

All harness assertions passed, exit 0; zero actual A/B jobs. Selfcheck invokes direct prohibited operations/audit simulations only; no live sockets, shell or DB. Raw output captured, only decoded safe records printed. Static parse of both composed scripts and child/parent succeeded; PowerShell Parser.ParseInput wrapper errors 0. First attempt to submit large harness exceeded Windows command transport length (launcher WIN32_ERROR 206; no child execution); noninteractive stdin attempt returned EOF without running probe. Resubmitted identical harness in memory through interactive managed venv Python input as hex chunks with echo disabled, all probes passed. No broader privileges or local file writes.

Canonical SHA-256: UTF-8, LF, no terminal LF for individual staged body and function; complete composition starts MODE line and includes one terminal LF as in wrapper.
| Artifact | SHA256 |
|---|---|
| A | `92b6e7538ba8419aa74fba77e7548b54e638c4a17db152d04bb6d2e0180aee29` |
| B | `800d3ddb94ea38ef6f680f52f7d5a2ff0093e694d5c3753b9d609e65c2106e4b` |
| child | `e764daa820e5988f9110381c53a07d8cab8b076ef0c06f94c707b7cb252e08c5` |
| parent | `f0b953f1ccbb0f260cee2ac7cc36ff617a348d5193d8a79af99e29606c36ea94` |
| wrapper | `086002d417a21bd78b994a1a30b270bb11226485802e5dd6ac2055024cb9d9cf` |

## 4. Exact corrected staging text (NOT authorized to execute A or B)
Copy only §4A, §4B and §4C as separate text assignments/function definitions **after review** in ordinary PowerShell from backend. They have no effect on database until invocation. These replace original reviewed text entirely; do not mix versions, do not use old hashes.

### 4A — corrected child assignment
```powershell
$M4Child = @'
import sys, os, json, socket, threading, importlib.abc, hashlib, re, warnings
from collections import Counter
# MODE, JOB, EXPECTED, ALLOW_WORKERS are supplied by the verified parent.
_m4_phase = "guards"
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
_m4_phase = "drivers"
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
    require(not violations,"no violations before selfcheck")
    probes = [lambda: checked_connect(None, ("127.0.0.1", 5433)),
              lambda: audit("socket.bind", (None, ("127.0.0.1", 0))),
              lambda: audit("socket.getaddrinfo", ()),
              lambda: audit("subprocess.Popen", ()), lambda: audit("os.system", ()),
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
_m4_phase = "selfcheck"
selfcheck()
_m4_phase = "platform"
# CPython 3.11.7 Windows platform.uname normally invokes the shell to
# discover its version. Use the same native API used by its fallback,
# only during cache population under the existing audit guard.
import platform
if sys.platform == "win32":
    require(sys.version_info[:3] == (3,11,7) and platform.python_implementation()=="CPython",
            "reviewed Windows runtime")
    native = sys.getwindowsversion().platform_version
    require(len(native)==3 and all(type(n) is int and n>=0 for n in native),
            "native version metadata")
    native_version = ".".join(map(str,native))
    original_syscmd_ver = platform._syscmd_ver
    def native_syscmd_ver(system="", release="", version="", supported_platforms=("win32","win16","dos")):
        return (system,release,native_version) if sys.platform in supported_platforms else (system,release,version)
    require(not violations,"no violations before platform discovery")
    try:
        platform._syscmd_ver = native_syscmd_ver
        info = platform.uname()
        require(info.system=="Windows" and info.version==native_version and bool(info.machine),
                "native platform discovery")
    finally:
        platform._syscmd_ver = original_syscmd_ver
    require(not violations,"no violations after platform discovery")
_m4_phase = "imports_url"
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
    _m4_phase = "dsn_checks"
    require(not violations,"no violations before DSN checks")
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
    _m4_phase = "schema_imports"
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
        # Emit only fixed category tags, object/key digests and counts.
        # No catalog-provided strings, deparser text or identifiers cross protocol.
        for k,m in keyed(cat).items():
            emit("CATALOG_DIGEST",k,len(m),[(digest(key),digest(row)) for key,row in m.items()])
            for key,row in m.items():
                emit("CATALOG_OBJECT",k,digest(key),[x for x in row if type(x) is int],digest(row))
                if k=="constraints" and key in sg._CONSTRAINTS_0003:
                    emit("DEPARSE_HASH",k,digest(key),digest(row[4]),digest(sg._CONSTRAINTS_0003[key][1]))
                elif k=="indexes" and key in sg._INDEXES_0003:
                    emit("DEPARSE_HASH",k,digest(key),digest(row[11]),digest(sg._INDEXES_0003[key]))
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
    emit("CATALOG_0002",digest(baseline),[len(baseline[k]) for k in ("relations","columns","constraints","indexes")])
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
    emit("CATALOG_0003",digest(after),[len(after[k]) for k in ("relations","columns","constraints","indexes")])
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
            name=warning_message.category.__name__
            warning_counts[name if name in {"DeprecationWarning","PendingDeprecationWarning","RuntimeWarning","UserWarning","ResourceWarning","FutureWarning","SAWarning","SADeprecationWarning","PytestDeprecationWarning","PytestUnknownMarkWarning","PytestWarning"} else "OtherWarning"]+=1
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
                     file if file in {n.split("::")[0].rsplit("/",1)[-1] for n in expected} else "unavailable",
                     line if type(line) is int and 0<line<=1000000 else None)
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
_m4_phase = "ready"
require(not violations,"initialization zero violations")
emit("INIT","ready")
_m4_phase = "dispatch"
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
'@
```

### 4B — corrected parent assignment
```powershell
$M4Parent = @'
import os, sys, subprocess, pathlib, hashlib, json, time, re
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
env0={k:os.environ[k] for k in os.environ if k.upper() in os_keys}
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
PHASES=["bootstrap","guards","drivers","selfcheck","platform","imports_url","dsn_checks","schema_imports","ready","dispatch"]
EXCEPTIONS=["AssertionError","RuntimeError","ImportError","ModuleNotFoundError","AttributeError","TypeError","ValueError","SyntaxError","NameError","KeyError","IndexError","OSError","FileNotFoundError","PermissionError","TimeoutError","OperationalError","InterfaceError","DatabaseError","IntegrityError","ProgrammingError","NotImplementedError","SystemExit","KeyboardInterrupt","MemoryError","UnknownException"]
CATEGORIES=("relations","columns","constraints","indexes")
CHECK_LABELS=set(["no violations before selfcheck","selfcheck denial","reviewed Windows runtime","native version metadata","no violations before platform discovery","native platform discovery","no violations after platform discovery","explicit isolated URL syntax/target","inherited PG variables absent","actual connection identity/ownership/timeouts/read-only/search path","migration actual connection strict 0002","actual migration connection preserved baseline","connection clean","no violations before DSN checks","DSN denial probe","native target selfcheck","no other test DB sessions","new relation names absent","exact revision","zero rows/unresolved","strict installed catalog/deparser","offline no DB credentials","Alembic explicit in-memory URL","no pre-migration guard violations","cutover no guard violations","synthetic transport","synthetic response","synthetic lifecycle no project","exact node selections and counts/fixture membership","guard violations during case","all registered worker threads joined","all required cases passed no skips/xfail","offline no DB","initialization zero violations","final zero guard violations"]) | {"preserve old catalog OIDs/definitions/flags/attnums and exact additions: "+k for k in CATEGORIES}
WARN_NAMES=set(["DeprecationWarning","PendingDeprecationWarning","RuntimeWarning","UserWarning","ResourceWarning","FutureWarning","SAWarning","SADeprecationWarning","PytestDeprecationWarning","PytestUnknownMarkWarning","PytestWarning","OtherWarning"])
def child_source(child,mode,job,expected=(),workers=()):
    return ("MODE="+repr(mode)+"\nJOB="+repr(job)+"\nEXPECTED="+repr(list(expected))+"\nALLOW_WORKERS="+repr(list(workers))+"\n_m4_code="+repr(child)+"\n"+
            "_m4_phase=\"bootstrap\"\ntry:\n    exec(compile(_m4_code,\"M4Child.py\",\"exec\"),globals())\nexcept BaseException as _m4_error:\n    _m4_kind=type(_m4_error).__name__\n    if _m4_kind not in [\"AssertionError\",\"RuntimeError\",\"ImportError\",\"ModuleNotFoundError\",\"AttributeError\",\"TypeError\",\"ValueError\",\"SyntaxError\",\"NameError\",\"KeyError\",\"IndexError\",\"OSError\",\"FileNotFoundError\",\"PermissionError\",\"TimeoutError\",\"OperationalError\",\"InterfaceError\",\"DatabaseError\",\"IntegrityError\",\"ProgrammingError\",\"NotImplementedError\",\"SystemExit\",\"KeyboardInterrupt\",\"MemoryError\",\"UnknownException\"]: _m4_kind=\"UnknownException\"\n    if _m4_phase not in [\"bootstrap\",\"guards\",\"drivers\",\"selfcheck\",\"platform\",\"imports_url\",\"dsn_checks\",\"schema_imports\",\"ready\",\"dispatch\"]: _m4_phase=\"bootstrap\"\n    _m4_out='M4|STOP|[\"'+_m4_phase+'\",\"'+_m4_kind+'\"]'\n    if \"sys\" in globals():\n        print(_m4_out,file=sys.__stdout__,flush=True)\n    else:\n        print(_m4_out,flush=True)\n    raise SystemExit(1) from None\n")
def protocol_error():
    raise RuntimeError("unsafe or malformed child protocol")
def unique_object(pairs):
    obj={}
    for k,v in pairs:
        if k in obj: protocol_error()
        obj[k]=v
    return obj
def valid_record(kind,p,job,expected,mode):
    if type(p) is not list: return False
    def n(x,lo=0,hi=2**63-1): return type(x) is int and lo<=x<=hi
    def sha(x): return type(x) is str and re.fullmatch(r"[a-f0-9]{64}",x) is not None
    def arr(x,length=None): return type(x) is list and (length is None or len(x)==length)
    fixed={"GUARD":["selfcheck passed"],"PAIR":["verified internal ephemeral pair"],"INIT":["ready"],
           "MIGRATION_BEGIN":["single explicit 0003 upgrade"],"MIGRATION_RETURNED":["not yet verified"],
           "CUTOVER_PASS":["0003 verified; old metadata preserved; zero rows; no tests"],
           "SYNTHETIC_PASS":["response and clean exit"],"CHILD_PASS":[job]}
    if kind in fixed: return p==fixed[kind]
    if kind=="STOP": return len(p)==2 and p[0] in PHASES and p[1] in EXCEPTIONS
    if kind=="CHECK_FAILED": return len(p)==1 and type(p[0]) is str and p[0] in CHECK_LABELS
    if kind=="SCHEMA": return len(p)==2 and p[0] in ("0002_align_check_names","0003_generation_queue") and p[1]=="strict catalog; zero rows; quiescent"
    if kind in ("CONNECTION_IDENTITY","MIGRATION_IDENTITY"):
        return len(p)==3 and arr(p[0],9) and p[0][:5]==["personal_ai_brain_test","personal_ai_app","personal_ai_app",5433,"127.0.0.1"] and n(p[0][5],190000,199999) and p[0][6:]==["1s","10s" if mode=="A" else "3s","on"] and n(p[1],1) and p[2]==["personal_ai_app","public","pg_catalog,public"]
    if kind in ("CATALOG_0002","CATALOG_0003"): return len(p)==2 and sha(p[0]) and arr(p[1],4) and all(n(x) for x in p[1])
    if kind=="CATALOG_DIGEST": return len(p)==3 and p[0] in CATEGORIES and n(p[1],0,100000) and arr(p[2],p[1]) and all(arr(x,2) and all(sha(y) for y in x) for x in p[2])
    if kind=="CATALOG_OBJECT": return len(p)==4 and p[0] in CATEGORIES and sha(p[1]) and arr(p[2]) and len(p[2])<=32 and all(n(x,-2**63) for x in p[2]) and sha(p[3])
    if kind=="DEPARSE_HASH": return len(p)==4 and p[0] in ("constraints","indexes") and all(sha(x) for x in p[1:])
    nodes=dict(expected)
    if kind=="COLLECTED": return len(p)==2 and n(p[0]) and p[0]==sum(nodes.values()) and p[1]==("PG" if job=="pgtest" else "offline")
    if kind in ("NODE_PASS","NODE_NOT_PASS"):
        if len(p)!=(2 if kind=="NODE_PASS" else 6) or type(p[0]) is not str or p[0] not in nodes or not n(p[1],1,nodes[p[0]]): return False
        return kind=="NODE_PASS" or (p[2] in ("setup","call","teardown") and p[3] in ("passed","failed","skipped") and p[4] in ({x.split("::")[0].rsplit("/",1)[-1] for x in nodes}|{"unavailable"}) and (p[5] is None or n(p[5],1,1000000)))
    if kind=="WARNINGS": return len(p)==1 and type(p[0]) is dict and set(p[0])<=WARN_NAMES and all(n(x) for x in p[0].values())
    if kind=="TEST_SUMMARY": return len(p)==5 and all(n(x) for x in p)
    if kind=="PG_PID_COUNT": return len(p)==2 and n(p[0]) and arr(p[1],p[0]) and all(n(x,1) for x in p[1]) and len(set(p[1]))==p[0]
    return False
def decode_protocol(data,job,expected,mode):
    safe=[]
    for line in data.decode("utf-8","replace").splitlines():
        if not line.startswith("M4|"): continue
        parts=line.split("|",2)
        if len(parts)!=3 or len(line)>4000000: protocol_error()
        try:
            payload=json.loads(parts[2],object_pairs_hook=unique_object,parse_constant=lambda _: protocol_error())
            if not valid_record(parts[1],payload,job,expected,mode): protocol_error()
        except Exception:
            protocol_error()
        safe.append((parts[1],payload))
    return safe
def success_protocol(safe,job,returncode):
    kinds=[k for k,_ in safe]
    return (returncode==0 and safe[-1:]==[("CHILD_PASS",[job])] and kinds.count("CHILD_PASS")==1
            and kinds.count("GUARD")==1 and kinds.count("INIT")==1
            and kinds.index("GUARD")<kinds.index("INIT")<len(kinds)-1
            and not ({"STOP","CHECK_FAILED"}&set(kinds))
            and (job!="cutover" or all(kinds.count(k)==1 for k in ("MIGRATION_BEGIN","MIGRATION_RETURNED","CUTOVER_PASS")) and
                 kinds.index("INIT")<kinds.index("MIGRATION_BEGIN")<kinds.index("MIGRATION_RETURNED")<kinds.index("CUTOVER_PASS")<len(kinds)-1))

def child_job(job, timeout, expected=(), workers=()):
    use_pg=job in ("cutover","pgcheck","pgtest")
    env=dict(env0)
    if use_pg: env["TEST_DATABASE_URL"]=PRIVATE_URL
    # The child code travels through stdin; no secret or DSN in argv or code.
    source=child_source(CHILD,MODE,job,expected,workers)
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
    # Reject malformed or unsafe protocol before publishing any record.
    safe=decode_protocol(data,job,expected,MODE)
    for kind,payload in safe:
        print("M4|"+kind+"|"+json.dumps(payload,ensure_ascii=True,separators=(",",":")),flush=True)
    if expired:
        print("WATCHDOG STOP: exact owned child killed and reaped; no further DB actions",flush=True)
        raise RuntimeError("watchdog timeout")
    print("WATCHDOG EXIT",job,p.returncode,"elapsed",round(time.monotonic()-start,2),flush=True)
    require(success_protocol(safe,job,p.returncode),"child did not complete successfully")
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

### 4C — corrected wrapper definition (not invocation)
```powershell
function Invoke-M4ReviewedStage {
    [CmdletBinding()]
    param([Parameter(Mandatory)][ValidateSet('A','B')][string]$Stage)
    $ErrorActionPreference = 'Stop'
    $expected = @{
        A = '92b6e7538ba8419aa74fba77e7548b54e638c4a17db152d04bb6d2e0180aee29'
        B = '800d3ddb94ea38ef6f680f52f7d5a2ff0093e694d5c3753b9d609e65c2106e4b'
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

### 4D — invocation boundary (NOT authorized; NO command to execute now)
Only after independent review and separate explicit Ayush decision, verify actual isolated DB state via separately approved read-only revalidation as required by the instruction before any retry. If later A-only retry authorization is granted, use exact corrected staged blocks, quiescence and hidden credential prompt; original invocation would be `Invoke-M4ReviewedStage -Stage A`, with `REVIEWED-A-QUIESCED`. **Do not run now.** B remains separately gated after verified A; no B invocation provided. No automatic retry/repair. Watchdog success and strict schema evidence required; unknown DB outcome remains unknown after any failure.

## 5. Source checkpoint preflight/postflight
Root C:/Users/ayush/Desktop/personal_ai_second_engineering_brain; origin https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain.git; main HEAD and origin/main `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`; GitHub compare main identical ahead/behind 0. F4 tree compare a9d14ebf6d14a03983248556e3799922997c305f exit 0. Both exact 24 modified + 10 untracked, all 34 reviewed SHA256 identical, staged empty, diff and cached diff --check exit 0. Pre/post output identical. Git is read-only no optional locks for status.
```powershell
git rev-parse --show-toplevel
git remote get-url origin
git branch --show-current
git rev-parse HEAD
git rev-parse origin/main
git diff --quiet a9d14ebf6d14a03983248556e3799922997c305f HEAD
git --no-optional-locks status --porcelain=v1 --untracked-files=all
git diff --cached --name-only
git diff --check
git diff --cached --check
# For each exact path below: Get-FileHash -Algorithm SHA256 -LiteralPath '<path>'
```
| Status | Path | Reviewed = pre = post SHA256 |
|---|---|---|
| modified | `README.md` | `c6775e064a5c13d35058a2889acf3c9a6a1d6db3ab854d944a9a7c401f928625` |
| modified | `backend/.env.example` | `a47d689618bb08113e3931adde142b4e7fe76aff2efab67de634796f4c1144f9` |
| untracked | `backend/alembic/versions/0003_generation_queue.py` | `bb901c51093e01b4445330ea39b24c14c5c108dbed300700bc3ed0271e781a81` |
| modified | `backend/app/api/chat_routes.py` | `1e827c2159b00d0ad1ec1bba81417e9f234ac609477fc76f5c331f5fcd91fa7c` |
| modified | `backend/app/api/conversation_errors.py` | `9cec47bd91b5645785377cf5af8092391b37c33b7622672135c5e2dda66d8611` |
| untracked | `backend/app/application.py` | `272008fb789f05e1454fffb475d28c168cf241eb9ca6690944dc3a8d44c06f37` |
| modified | `backend/app/db/models.py` | `7a401eeac2763d4d7591716fdb6ff89f5ccd3c017a8fa210bf8b9eac8e908795` |
| modified | `backend/app/db/session.py` | `fd980be5de70cdde592f159a390bdd4bd5779f9ef395adf213f94276a5059528` |
| modified | `backend/app/main.py` | `03ad5e069ec644b11b5f50750b3266ec22b245e2cadcf1c58aa562064cf28f2f` |
| modified | `backend/app/repositories/chat.py` | `1ec3a768299a7cd1677e3c86c20504b2a7e1ee5305dca54b2142f879452b90c1` |
| modified | `backend/app/repositories/conversations.py` | `05eac98096582821fee2ca0948413b03e2ed1effd040164b6107be8fd979fbd1` |
| modified | `backend/app/schemas/chat.py` | `54a4d916c8bd66349599d76b2773ad2f057392bdfab2daa003ae793f4364e464` |
| modified | `backend/app/schemas/conversations.py` | `17e9cbf49c577f1ded5dc2340798b2cac487b2765f204435088212632cfdb297` |
| modified | `backend/app/services/chat.py` | `07ed701a3a596c8685f3847df57a42e35aebb574ec4f47fe52a1a02b601401ae` |
| modified | `backend/app/services/conversations.py` | `fe2a7e71b7c7cf731c6ddf4460258b2193eb5cec5f527f545d79dd91b8053f4e` |
| untracked | `backend/app/services/generation_queue.py` | `904d2910376831d22ba2a36dbe99a04e299b9aa4dce8f07cdc69a9bf936b00e8` |
| untracked | `backend/app/services/generation_state.py` | `546dc6657638e2d5fd24aec36d01d011a1ab107feb7f1686cfe0c2c396653a24` |
| untracked | `backend/app/services/generation_workers.py` | `569b02c8ce23fabf7cfa6c9ecf0dda5ec3e69e1a13ebd710ac3e3703bf8bd8de` |
| modified | `backend/tests/conftest.py` | `139bf368e26105ca305c31976f4398c880790d1b38ad97662088a781d0d6a226` |
| modified | `backend/tests/schema_guard.py` | `65fb2c0eee7f2e490c7662724ee48f2d08400d65909777998b77970a48cdfec3` |
| modified | `backend/tests/test_chat.py` | `e6e028e94618c124877b4b9db4980916b0b8608cb38b48ee9f637792ad513b31` |
| modified | `backend/tests/test_chat_retry.py` | `a303dbc4066a3bc4ff1fd1528ade3eaa547b1aae181e6f2e36c85052c5a76c36` |
| modified | `backend/tests/test_config.py` | `897ca7d468a27c5d596dab512063e52e6872beec580b517b9606dcb35f4f03d1` |
| modified | `backend/tests/test_conversations.py` | `8ec276cf40861fef3601bfd21d05ae127c387a12f9b851750504aaab8fb04a10` |
| modified | `backend/tests/test_db_foundation.py` | `5bf85ce25c404499fb9e86906a0580833cee8474ff61654d4457ab6c4b501ef5` |
| modified | `backend/tests/test_dev_route.py` | `1b404170b8da8bf237ac20aec1ddc75b7568e823685e3856ee0106cd5a393ae6` |
| modified | `backend/tests/test_f4_constraint_alignment.py` | `7497f030d8fd00819cd907a567b9d22dfca9509986d777181c3710afc2fcc708` |
| untracked | `backend/tests/test_generation_constraints_pg.py` | `a6066ddf2ce267eb89179913881c53dba2d9877e0fdfc0a89f1c9e01ece93227` |
| untracked | `backend/tests/test_generation_runtime_offline.py` | `4783e6683d09b26ba49cfdb7162c7f16bb987f1a94411c447219358ad76d432c` |
| untracked | `backend/tests/test_generation_schema.py` | `a8a06e5233af958ce80e215b941647d3f3c8832446a6ca268e5d20d9d84020f9` |
| untracked | `backend/tests/test_generation_transactions_pg.py` | `82d692916e8c2cd8ea68e7ab9a05dc2b67ca81ad8dd1be036adf7e26b29b8c34` |
| untracked | `backend/tests/test_generation_workers_pg.py` | `6df45d2745ecd84820006bfa0825b3bcb9ebfeda8808ab45f5d0734f8225e6d4` |
| modified | `backend/tests/test_health.py` | `90617b4649e13015cfb58dcd2204d6d17ae87126b6aef83c017d21b8ce1793a6` |
| modified | `backend/tests/test_s5_corrections.py` | `5ef509abd932fdba512d3e00239fe36c5389fc531c5aa9938ac5ff58027402b2` |

## 6. STOP and review recommendation
Offline correction demonstrated only; no PostgreSQL access, credential, .env, provider, app startup, actual A or B invocation, integration test, source/dependency/config change, local source write, source publication, frontend, new privileges, or retry. Last verified isolated revision 0002, actual state unverified. Historical 210 offline passes remain historical; 96 PG cases not run. M4-S1/S2/S3 OPEN. Review exact staged text, evidence-format tradeoff, compatibility pin and synthetic limits; next decision **separate read-only isolated DB-state revalidation scope**, not automatic A retry. ChatGPT High for technical review; Codex High for later separately approved gated work (use actual available model menu). Publish only this record and stop.

## Appendix — exact in-memory verification recipe (evidence, do not rerun)
The harness was transmitted as ASCII hex lines (2000 hex chars each, END terminator) to:
```powershell
.\.venv\Scripts\python.exe -I -B -u -c 'import getpass; exec(bytes.fromhex(str().join(iter(lambda:getpass.getpass(chr(62)),chr(69)+chr(78)+chr(68)))))'
```
No credential entry: getpass input used solely as non-echoing transport for synthetic script text. The initial transport was attempted via PowerShell here-string piped to Python; Windows 206 before execution. Exact harness consists of `import sys,os,subprocess,json,hashlib,ast`, then `child=<Python literal of §4A body>`, `parent=<Python literal of §4B body>`, then below. For compactness the embedded identical protocol literal is referenced by exact parent slice rather than duplicated. This procedure is evidence only, not an invocation authorization.
```python
for mode in ("A","B"):
    staged="MODE = '"+mode+"'\nCHILD = r'''\n"+child+"\n'''\n"+parent+"\n"
    ast.parse(staged)
    print("STAGED",mode,hashlib.sha256(staged.encode()).hexdigest(),flush=True)
ast.parse(child); ast.parse(parent)
print("CHILD",hashlib.sha256(child.encode()).hexdigest())
print("PARENT",hashlib.sha256(parent.encode()).hexdigest())
exec("import json,re\n"+parent[parent.index("PHASES="):parent.index("def child_job(")],globals())
# Every raw native path is replaced before dispatch; stricter audit prohibits
# sockets, subprocess and project startup. No real dispatch body is executed.
stub='''\ndef probe_native_denied(*args,**kwargs):
    raise AssertionError("native path hard denied")
def probe_audit(event,args):
    if event in ("socket.bind","socket.connect","socket.getaddrinfo","socket.gethostbyname","socket.gethostbyaddr","socket.getnameinfo","subprocess.Popen","os.system"):
        probe_native_denied()
    if event=="import" and args[0].split(".")[0] in ("app","alembic","pytest"):
        probe_native_denied()
'''
safe_child=child.replace("sys.addaudithook(audit)","sys.addaudithook(audit)"+stub+"sys.addaudithook(probe_audit)")
safe_child=safe_child.replace("raw_connect = psycopg.Connection.connect","raw_connect = probe_native_denied").replace("raw_attempt = psycopg.Connection._connect_attempt","raw_attempt = probe_native_denied")
safe_child=safe_child.replace("import dotenv, dotenv.main, psycopg, httpx, groq","import dotenv, dotenv.main, psycopg, httpx, groq\npsycopg.generators.connect_start = psycopg.generators.connect = probe_native_denied")
safe_child=safe_child[:safe_child.index('_m4_phase = "dispatch"')]
os_keys={"SYSTEMROOT","WINDIR","PATH","TEMP","TMP","LOCALAPPDATA","APPDATA","USERPROFILE","COMSPEC","SYSTEMDRIVE","HOMEDRIVE","HOMEPATH","PROCESSOR_ARCHITECTURE","NUMBER_OF_PROCESSORS","PATHEXT","OS"}
base_env={k:os.environ[k] for k in os.environ if k.upper() in os_keys}
base_env["PYTEST_DISABLE_PLUGIN_AUTOLOAD"]="1"
cases=[
("A_INIT","A","cutover",safe_child,0,"INIT"),
("B_PG_INIT","B","pgtest",safe_child,0,"INIT"),
("B_OFFLINE_INIT","B","offline",safe_child,0,"INIT"),
("EARLY","A","cutover",'raise ImportError("synthetic private message")\n'+safe_child,1,"STOP"),
("GUARD","A","cutover",safe_child+'\naudit("subprocess.Popen",())\n',1,"STOP"),
("NATIVE","A","cutover",safe_child+'\nguard_connect("",**expected_params)\n',1,"STOP"),
("EARLY_VIOLATION","A","cutover",safe_child.replace('_m4_phase = "selfcheck"','try:\n    audit("subprocess.Popen",())\nexcept AssertionError:\n    pass\n_m4_phase = "selfcheck"'),1,"STOP"),
]
for label,mode,job,source,wanted,last in cases:
    env=dict(base_env)
    if job in ("cutover","pgtest"): env["TEST_DATABASE_URL"]="postgresql+psycopg://personal_ai_app:synthetic%40dummy%25@127.0.0.1:5433/personal_ai_brain_test"
    q=subprocess.Popen([sys.executable,"-I","-B","-u","-"],stdin=subprocess.PIPE,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,env=env)
    try: data,_=q.communicate(child_source(source,mode,job).encode(),timeout=20)
    except BaseException:
        q.kill();q.communicate();raise
    records=decode_protocol(data,job,(),mode)
    print(label,"exit",q.returncode,records,flush=True)
    if q.returncode!=wanted or not records or records[-1][0]!=last:
        raise SystemExit(2)
bad=[b'M4|INIT|["other"]',b'M4|BOGUS|[]',b'M4|STOP|["bootstrap","arbitrary_secret"]',b'M4|WARNINGS|[{"OtherWarning":1,"OtherWarning":2}]',b'M4|CATALOG_OBJECT|["relations","secret",[],"secret"]',b'M4|NODE_PASS|["unapproved",1]',b'M4|CHECK_FAILED|["secret"]',b'M4|INIT|not-json']
for line in bad:
    try: decode_protocol(line,"cutover",(),"A")
    except RuntimeError: pass
    else: raise SystemExit(3)
print("PROTOCOL_REJECT",len(bad),flush=True)
assert not success_protocol([("GUARD",["selfcheck passed"]),("INIT",["ready"]),("CHILD_PASS",["cutover"])],"cutover",0)
assert not success_protocol([("GUARD",["selfcheck passed"]),("INIT",["ready"]),("CHILD_PASS",["offline"])],"offline",1)
assert not success_protocol([("GUARD",["selfcheck passed"]),("INIT",["ready"]),("STOP",["ready","AssertionError"]),("CHILD_PASS",["offline"])],"offline",0)
assert success_protocol([("GUARD",["selfcheck passed"]),("INIT",["ready"]),("CHILD_PASS",["offline"])],"offline",0)
print("SUCCESS_GATE_PASS",flush=True)
```
Wrapper static check: `[System.Management.Automation.Language.Parser]::ParseInput($wrapped,[ref]$tokens,[ref]$errors)` (exact §4C text; errors 0); SHA256 through .NET UTF8Encoding(false) and LF normalization. Full staged hashes computed by harness before child probes. Source/dependency inspection commands: read installed Python stdlib platform.py lines 255–309, 363–397, 827–904 via Get-Content and local SQLAlchemy util/compat.py first 65 lines; Python stdlib path via existing venv `-I -B -c "import sysconfig; print(sysconfig.get_path('stdlib'))"`. No package install.
