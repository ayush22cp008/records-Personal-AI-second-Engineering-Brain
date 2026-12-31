# Chat 6 / Node 1 / Day 6 — M4-S2/S3 isolated DB read-only revalidation preparation
31 December 2026 IST | **PREPARED AND OFFLINE-VERIFIED — STOP FOR REVIEW. No live authorization.**

## 1. Scope and evidence
[Approved instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/75ca75f090b3bba3d31523f02702ad6d1f6927ae/03_IMPLEMENTATION/prompts/Chat6_Node1_Instruction_M4S2S3_IsolatedDBReadOnlyRevalidationPreparation.md), [accepted correction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/be52a34ba37b4a9b853e7c4d9b8fe569527d52d1/03_IMPLEMENTATION/implementation_reports/Chat6_Node1_M4S2S3_ProcedureAInitializationCorrectionAndOfflineVerification_Report.md), [accepted investigation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/af6bf820ed672d5416bf710dd350d21dd260afdf/05_DEBUGGING/investigations/Chat6_Node1_M4S2S3_ProcedureAInitializationFailure_Investigation_Report.md). Read project control and exact prior fingerprints; newer instruction controls. No successful historical migration inferred. Last independently verified revision 0002_align_check_names; actual state **unknown**. No A retry or B authorization.

## 2. Distinct read-only verifier design
- Separate child, parent and wrapper; no A/B jobs, migration dispatch, Alembic command, app startup, provider or pytest. Audit and denial import finder prohibit network/DNS, process/shell, dotenv files/import, app/Alembic/pytest/provider imports. No socketpair exception needed. Accepted scoped Windows platform cache discovery uses real native OS version and restores original helper with zero-violation checks; pinned local CPython 3.11.7, psycopg 3.3.11 binary and SQLAlchemy 2.0.59, fail closed on mismatch.
- Parent uses fresh child environment only OS essentials plus explicit in-memory TEST_DATABASE_URL; child refuses any extra settings (including inherited PG/DB/provider variables). Fixed numerical 127.0.0.1:5433, personal_ai_brain_test, personal_ai_app, postgresql+psycopg, nonempty password, no query options. URL decoded then canonical psycopg make_conninfo and parse equality, no hidden kwargs/override. Password supplied only after explicit reviewed/quiesced confirmation, hidden prompt, never in code/argv/output; parent and child clear process URL and wrapper clears secure/BSTR/plain references. No .env or fallback target. In-memory secrets cannot be guaranteed fully erased from Python/PowerShell immutable string storage; short-lived owned processes, no persistent files.
- One guarded private native attempt directly, no Connection.connect retry loop, public/async connections and generator connect denied; exact conninfo, one attempt/start, 5s timeout, host AND hostaddr fixed, gssencmode=disable, sslmode=disable (strictly numerical local loopback; avoids negotiation/fallback; local trust assumption), no DNS. Guarded generator permits only that single exact native call window. Private API compatibility inspected; actual libpq connection and server acceptance unverified.
- **Read-only from first SQL:** native startup options explicitly default_transaction_read_only=on, lock_timeout=1000ms, statement_timeout=3000ms, search_path=public, row_security=off. Before any identity SELECT require idle/non-autocommit, set psycopg read_only=True and isolation_level=REPEATABLE_READ, disable automatic prepares; verify actual generated BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY via installed driver method. No context-manager auto-commit. Only allowlisted fixed exact SELECT statements (own immutable constants plus seven strings in the fingerprint-verified schema_guard._verify); no arbitrary SELECT, dynamic SQL, write, DDL, migration, repair or cleanup SQL. Driver rollback ends only this read-only transaction, close always, no historical migration rollback. 40s parent watchdog, kills/reaps exact owned child, no automatic retry.
- First identity confirms database/user/session user/owner, IP/port, PG19 version range, timeouts, transaction/default read-only, repeatable-read, search path/current schema, row security off. Then one sampled zero other same-database sessions check (PID excluded), exact regular owned tables with no RLS, exact recognized single revision, actual existing strict schema_guard for that revision (tables, columns/defaults/not-null/constraints/indexes/deparser), exact revision relation names/kinds with 0003 additions absent/present as applicable, zero conversation/message/unresolved rows. This is point-in-time under repeatable read, not an exclusive lock or guarantee against new sessions; manual quiescence remains mandatory throughout. Extra objects/schema mismatch, unknown/multiple revision, rows, identity/timeout/nonquiescence or exception STOP. No retry or inferred result.
- Safe fixed protocol: GUARD, INIT, IDENTITY (only exact verified identity + numeric PG19 version), OUTCOME revision and fixed strict/zero/quiescent fields + SHA-256 of fixed SQL/result evidence (not a preservation baseline), CHILD_PASS. CHECK_FAILED labels and STOP phase/exception classes allowlisted, all other M4R records rejected, raw output suppressed. Success requires exact ordered complete protocol and process exit 0, then source POSTFLIGHT PASS and explicit parent REVALIDATION COMPLETE. No raw catalog/deparser/rows, passwords, exception messages/locals/tracebacks. Actual strict 0003 does **not** prove historical cutover or prior metadata preservation. No automatic next live action.

## 3. Offline evidence (no real connection or dispatch)
In-memory existing venv, each fresh isolated child with 20s probe watchdog and allowlisted env/dummy percent-encoded synthetic password. Exact proposed child text compiled, but for every probe both raw_attempt and raw_start replaced by unconditional denial and live dispatch truncated. Synthetic FakeReader generates expected rows from the **existing** revision-specific schema guard constants and executes actual classify/schema-check logic. No actual PostgreSQL, schema evidence, app or provider. Native/guard path probes intentionally invoke only hard-denied wrappers or synthetic audit events. Actual driver BaseConnection._get_tx_start_command tested on fake IDLE connection; configured READ ONLY REPEATABLE READ before first query. No external query issued.

| Cases | Observed |
|---|---|
| 1 initialization | Exit 0 GUARD/INIT, exact conninfo round trip |
| 2,3 strict 0002 and strict 0003 | Exit 0, expected synthetic classification; typed fake identity only |
| 4 read-only command | Exit 0, exact driver's generated BEGIN checked on fake |
| 5,6 unknown/multiple revision | Exit 1 recognized single revision |
| 7 partial catalog | Exit 1 strict 0002 catalog |
| 8 rows/unresolved | Exit 1 zero rows and unresolved |
| 9 busy | Exit 1 isolated quiescence |
| 10,11 wrong identity/writable | Exit 1 actual identity and read-only |
| 12 extra relation | Exit 1 exact revision relations |
| 13 native attempt | Exit 1 AssertionError from hard-denied delegate |
| 14 out-of-window native start | Exit 1 one exact native start |
| 15 alternate native parameters | Exit 1 exact native parameters |
| 16 write SQL | Exit 1 fixed read-only query (no cursor) |
| 17 subprocess audit | Exit 1 AssertionError, no subprocess launch |
| 18–24 hostile host/port/DB/role/query/empty password/driver | All exit 1 exact isolated target |
| 25 inherited PGHOST | Exit 1 isolated environment |
| malformed/unsafe protocol | 7/7 rejected |
| final gate | exact synthetic success accepted; nonzero/missing/trailing STOP rejected |
| watchdog | separate synthetic sleeping child, 0.1s deadline: exact owned child killed/reaped, nonzero failure gate |

All 25 cases met expected assertions, harness exit 0. AST parse exact child/parent/composed script OK; PowerShell wrapper parser errors 0. No live verifier executed. The native startup semantics, isolation, catalog/deparser formatting and actual PostgreSQL session/role access remain unverified until separately authorized. No known source drift or offline blocker. No claim of historical migration preservation; hash is snapshot fingerprint only.

### Canonical SHA-256
UTF-8 LF, no terminal LF for child/parent/function bodies. Composed script exactly `CHILD = r'''\n` + child + `\n'''\n` + parent + one terminal LF.
| Artifact | SHA-256 |
|---|---|
| child | `de87aefad9bb6d0a1e7e3a588a0666a295da0acc2c85d2962631bbf3d92cdf49` |
| parent | `b1b65b56b3d2e79d78a692743023fad3db491a9748c2e9ceb632fbb4f73e487c` |
| composed | `c1d76ce885ce3708064bc66b5bb8a729aa6679b06bc2623ded223dc9a712ef0e` |
| wrapper | `e17ba8bfb6bf29b619751222b0395e3445ff87478a7948898407741c25a731e6` |

## 4. Exact proposed ordinary PowerShell procedure (NOT AUTHORIZED TO EXECUTE)
After independent review and only after explicit Ayush approval of **one read-only verifier**, use fresh ordinary PowerShell. First stop/quiesce all test DB writers and sessions; no application, test workers, terminals querying test DB. Do not use previously staged A/B text. Exact order:
1. Set-Location -LiteralPath 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend'
2. Paste §4A only (text assignment).
3. Paste §4B only (text assignment).
4. Paste §4C only (function definition). Staging does not connect.
5. Only following separate live approval, execute §4D once. Confirmation and hidden password are separate prompts. No password in terminal command. If mismatch/error/STOP/timeout, STOP and share only safe output; no retry.

### 4A — child assignment (staging only)
```powershell
$M4RevalidationChild = @'
import sys,os,json,re,socket,importlib.abc,hashlib
sys.dont_write_bytecode=True
sys.path.insert(0,os.getcwd())
_m4_phase="guards"
violations=[]
def emit(kind,*data):
    print("M4R|"+kind+"|"+json.dumps(data,ensure_ascii=True,separators=(",",":")),file=sys.__stdout__,flush=True)
def require(ok,label):
    if not ok:
        violations.append(1)
        emit("CHECK_FAILED",label)
        raise RuntimeError("guarded check failed")
def forbidden(*args,**kwargs):
    violations.append(1)
    raise AssertionError("guard denied")
def audit(event,args):
    if event in ("socket.bind","socket.connect","socket.getaddrinfo","socket.gethostbyname","socket.gethostbyaddr","socket.getnameinfo","subprocess.Popen","os.system","os.startfile","os.exec","os.spawn","os.posix_spawn"):
        forbidden()
    if event=="open" and isinstance(args[0],(str,bytes,os.PathLike)):
        name=os.path.basename(os.fsdecode(args[0])).lower()
        if name==".env" or name.startswith(".env."): forbidden()
sys.addaudithook(audit)
socket.socket.connect=socket.socket.connect_ex=socket.create_connection=socket.socketpair=forbidden
class DenyImports(importlib.abc.MetaPathFinder):
    def find_spec(self,fullname,path=None,target=None):
        if fullname.split(".")[0] in ("app","alembic","pytest","dotenv","groq","httpx","requests"):
            forbidden()
sys.meta_path.insert(0,DenyImports())
_m4_phase="driver"
import psycopg
from psycopg.conninfo import conninfo_to_dict,make_conninfo
require(psycopg.__version__=="3.3.11" and psycopg.pq.__impl__=="binary","reviewed driver")
raw_attempt=psycopg.Connection._connect_attempt
raw_start=psycopg.generators.connect_start
psycopg.connect=psycopg.Connection.connect=psycopg.AsyncConnection.connect=forbidden
psycopg.Connection._connect_attempt=psycopg.AsyncConnection._connect_attempt=forbidden
psycopg.generators.connect_start=psycopg.generators.connect=forbidden
_m4_phase="selfcheck"
require(not violations,"no violations before selfcheck")
for probe in (lambda:audit("socket.connect",()),lambda:audit("socket.bind",()),lambda:audit("socket.getaddrinfo",()),lambda:audit("subprocess.Popen",()),lambda:audit("os.system",()),lambda:audit("open",(".env",)),lambda:socket.socketpair(),lambda:psycopg.connect(),lambda:psycopg.Connection.connect(),lambda:psycopg.AsyncConnection.connect(),lambda:psycopg.Connection._connect_attempt(""),lambda:psycopg.generators.connect_start(""),lambda:DenyImports().find_spec("app.main"),lambda:DenyImports().find_spec("dotenv"),lambda:DenyImports().find_spec("groq")):
    require(not violations,"no violations before selfcheck")
    try: probe()
    except AssertionError:
        require(len(violations)==1,"selfcheck denial")
        violations.pop()
    else: require(False,"selfcheck denial")
emit("GUARD","selfcheck passed")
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
require(sys.platform=="win32","reviewed Windows runtime")
_m4_phase="target"
from sqlalchemy.engine import make_url
import sqlalchemy
require(sqlalchemy.__version__=="2.0.59","reviewed SQLAlchemy")
OS_KEYS={"SYSTEMROOT","WINDIR","PATH","TEMP","TMP","LOCALAPPDATA","APPDATA","USERPROFILE","COMSPEC","SYSTEMDRIVE","HOMEDRIVE","HOMEPATH","PROCESSOR_ARCHITECTURE","NUMBER_OF_PROCESSORS","PATHEXT","OS"}
require(all(k.upper() in OS_KEYS|{"TEST_DATABASE_URL"} for k in os.environ),"isolated environment")
OPTS="-c default_transaction_read_only=on -c lock_timeout=1000 -c statement_timeout=3000 -c search_path=public -c row_security=off"
def parse_target(value):
    try:
        t=make_url(value) if value else None
        ok=(t is not None and t.drivername=="postgresql+psycopg" and t.host=="127.0.0.1" and t.port==5433 and t.database=="personal_ai_brain_test" and t.username=="personal_ai_app" and type(t.password) is str and bool(t.password) and "\x00" not in t.password and not t.query)
    except Exception: ok=False
    require(ok,"exact isolated target")
    return {"host":"127.0.0.1","hostaddr":"127.0.0.1","port":"5433","dbname":"personal_ai_brain_test","user":"personal_ai_app","password":t.password,"connect_timeout":"5","options":OPTS,"gssencmode":"disable","sslmode":"disable"}
params=parse_target(os.environ.pop("TEST_DATABASE_URL",None))
conninfo=make_conninfo("",**params)
require(conninfo_to_dict(conninfo)==params,"exact native parameters")
attempts=starts=0
native_window=False
def checked_start(value):
    global starts
    require(native_window and attempts==1 and starts==0 and not violations,"one exact native start")
    require(conninfo_to_dict(value)==params,"exact native parameters")
    starts+=1
    return raw_start(value)
def checked_attempt(cls,value,*,timeout):
    global attempts,native_window
    require(cls is psycopg.Connection and attempts==0 and not native_window and not violations,"one exact native attempt")
    require(timeout==5 and conninfo_to_dict(value)==params,"exact native parameters")
    attempts+=1
    native_window=True
    try: return raw_attempt(value,timeout=timeout)
    finally: native_window=False
psycopg.Connection._connect_attempt=classmethod(checked_attempt)
psycopg.generators.connect_start=checked_start
_m4_phase="schema"
from tests import schema_guard as sg
require(not violations,"initialization zero violations")
IDENTITY_SQL="""SELECT current_database(), current_user, session_user,
    inet_server_port(), host(inet_server_addr()), current_setting('server_version_num')::int,
    current_setting('lock_timeout'), current_setting('statement_timeout'),
    current_setting('transaction_read_only'), current_setting('default_transaction_read_only'),
    current_setting('transaction_isolation'), current_setting('search_path'),
    current_schema(), array_to_string(current_schemas(true),','), current_setting('row_security'),
    (SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname=current_database())"""
QUIET_SQL="SELECT count(*) FROM pg_stat_activity WHERE datname=current_database() AND pid<>pg_backend_pid()"
TABLES_SQL="""SELECT c.relname,c.relkind,pg_get_userbyid(c.relowner),c.relrowsecurity,c.relforcerowsecurity
    FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace
    WHERE n.nspname='public' AND c.relkind IN ('r','p','v','m','f','S') ORDER BY c.relname"""
RELATIONS_SQL="""SELECT c.relname,c.relkind FROM pg_catalog.pg_class c
    JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace
    WHERE n.nspname='public' AND c.relkind IN ('r','p','i','I','v','m','f','S') ORDER BY c.relname"""
REV_SQL="SELECT version_num FROM public.alembic_version"
ZERO_SQL="SELECT (SELECT count(*) FROM public.conversations),(SELECT count(*) FROM public.messages),(SELECT count(*) FROM public.messages WHERE status IN ('PENDING','PROCESSING'))"
# Reviewed schema_guard._verify consists only of fixed SELECT strings.
# Accept precisely those constants, not an arbitrary SELECT prefix.
SCHEMA_QUERIES={q for q in sg._verify.__code__.co_consts if type(q) is str and q.lstrip().startswith("SELECT ")}
require(len(SCHEMA_QUERIES)==7,"reviewed schema query set")
ALLOWED_SQL=SCHEMA_QUERIES|{IDENTITY_SQL,QUIET_SQL,TABLES_SQL,RELATIONS_SQL,REV_SQL,ZERO_SQL}
class Reader:
    def __init__(self,c):
        self.c=c
        self.evidence=[]
    def exec_driver_sql(self,sql):
        require(type(sql) is str and sql in ALLOWED_SQL and not violations,"fixed read-only query")
        with self.c.cursor() as cur:
            cur.execute(sql,prepare=False)
            result=[tuple(x) for x in cur.fetchall()]
        self.evidence.append((sql,result))
        return result
def identity_ok(row):
    return (len(row)==16 and row[:5]==("personal_ai_brain_test","personal_ai_app","personal_ai_app",5433,"127.0.0.1")
            and type(row[5]) is int and 190000<=row[5]<200000
            and row[6:]==("1s","3s","on","on","repeatable read","public","public","pg_catalog,public","off","personal_ai_app"))
def classify(reader):
    records=reader.exec_driver_sql(IDENTITY_SQL)
    require(len(records)==1 and identity_ok(records[0]),"actual identity and read-only")
    emit("IDENTITY",*records[0])
    require(reader.exec_driver_sql(QUIET_SQL)==[(0,)],"isolated quiescence")
    tables=[(name,"r","personal_ai_app",False,False) for name in ("alembic_version","conversations","messages")]
    require(sorted(reader.exec_driver_sql(TABLES_SQL))==tables,"exact ordinary owned tables")
    revs=reader.exec_driver_sql(REV_SQL)
    require(revs in ([("0002_align_check_names",)],[("0003_generation_queue",)]),"recognized single revision")
    rev=revs[0][0]
    if rev=="0002_align_check_names":
        require(sg.verify_0002_schema(reader),"strict 0002 catalog")
        indexes=sg._INDEXES
    else:
        require(sg.verify_isolated_schema(reader),"strict 0003 catalog")
        indexes=sg._INDEXES_0003
    wanted=sorted([(name,"r") for name in ("alembic_version","conversations","messages")]+[(name,"i") for _,name in indexes])
    require(sorted(reader.exec_driver_sql(RELATIONS_SQL))==wanted,"exact revision relations")
    require(reader.exec_driver_sql(ZERO_SQL)==[(0,0,0)],"zero rows and unresolved")
    require(not violations,"verification zero violations")
    return rev
def configure_readonly(c):
    require(not c.autocommit and c.info.transaction_status==psycopg.pq.TransactionStatus.IDLE,"idle connection")
    c.read_only=True
    c.isolation_level=psycopg.IsolationLevel.REPEATABLE_READ
    c.prepare_threshold=None
    require(c.read_only is True and c.isolation_level==psycopg.IsolationLevel.REPEATABLE_READ and c._get_tx_start_command()==b"BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY","read-only transaction command")
def verify_once():
    global conninfo,params,_m4_phase
    _m4_phase="connect"
    c=psycopg.Connection._connect_attempt(conninfo,timeout=5)
    try:
        require(attempts==1 and starts==1,"one native connection")
        configure_readonly(c)
        _m4_phase="verify"
        reader=Reader(c)
        revision=classify(reader)
        digest=hashlib.sha256(json.dumps(reader.evidence,ensure_ascii=True,default=str,separators=(",",":")).encode()).hexdigest()
    finally:
        prior_phase=_m4_phase
        _m4_phase="close"
        try: c.rollback()
        finally: c.close()
        conninfo=None
        params={}
        _m4_phase=prior_phase
    _m4_phase="close"
    require(c.closed and not violations,"closed without violations")
    emit("OUTCOME",revision,"strict","zero rows","quiescent",digest)
    emit("CHILD_PASS","read-only revalidation")
emit("INIT","ready")
# end of initialization; only separate approved invocation dispatches
verify_once()
'@
```

### 4B — parent assignment (staging only)
```powershell
$M4RevalidationParent = @'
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
def require(ok,label):
    if not ok:
        print("PARENT CHECK FAILED:",label,flush=True)
        raise RuntimeError("parent check")
os_keys={"SYSTEMROOT","WINDIR","PATH","TEMP","TMP","LOCALAPPDATA","APPDATA","USERPROFILE","COMSPEC","SYSTEMDRIVE","HOMEDRIVE","HOMEPATH","PROCESSOR_ARCHITECTURE","NUMBER_OF_PROCESSORS","PATHEXT","OS"}
env0={k:os.environ[k] for k in os.environ if k.upper() in os_keys}
git_env={**env0,"GIT_OPTIONAL_LOCKS":"0"}
def git(*args):
    p=subprocess.run(["git","-C",str(ROOT),*args],env=git_env,stdout=subprocess.PIPE,stderr=subprocess.PIPE,timeout=15)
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
PHASES=["bootstrap","guards","driver","selfcheck","platform","target","schema","connect","verify","close"]
EXCEPTIONS=["AssertionError","RuntimeError","ImportError","ModuleNotFoundError","AttributeError","TypeError","ValueError","SyntaxError","NameError","KeyError","IndexError","OSError","FileNotFoundError","PermissionError","TimeoutError","OperationalError","InterfaceError","DatabaseError","IntegrityError","ProgrammingError","NotImplementedError","SystemExit","KeyboardInterrupt","MemoryError","UnknownException"]
LABELS=["reviewed driver","no violations before selfcheck","selfcheck denial","reviewed Windows runtime","native version metadata","no violations before platform discovery","native platform discovery","no violations after platform discovery","reviewed SQLAlchemy","isolated environment","exact isolated target","exact native parameters","one exact native start","one exact native attempt","initialization zero violations","reviewed schema query set","fixed read-only query","actual identity and read-only","isolated quiescence","exact ordinary owned tables","recognized single revision","strict 0002 catalog","strict 0003 catalog","exact revision relations","zero rows and unresolved","verification zero violations","idle connection","read-only transaction command","one native connection","closed without violations"]
REVISIONS=["0002_align_check_names","0003_generation_queue"]
def child_source(child):
    return "_m4_code="+repr(child)+"\n"+"_m4_phase=\"bootstrap\"\ntry:\n    exec(compile(_m4_code,\"M4Revalidate.py\",\"exec\"),globals())\nexcept BaseException as error:\n    kind=type(error).__name__\n    if kind not in [\"AssertionError\",\"RuntimeError\",\"ImportError\",\"ModuleNotFoundError\",\"AttributeError\",\"TypeError\",\"ValueError\",\"SyntaxError\",\"NameError\",\"KeyError\",\"IndexError\",\"OSError\",\"FileNotFoundError\",\"PermissionError\",\"TimeoutError\",\"OperationalError\",\"InterfaceError\",\"DatabaseError\",\"IntegrityError\",\"ProgrammingError\",\"NotImplementedError\",\"SystemExit\",\"KeyboardInterrupt\",\"MemoryError\",\"UnknownException\"]: kind=\"UnknownException\"\n    if _m4_phase not in [\"bootstrap\",\"guards\",\"driver\",\"selfcheck\",\"platform\",\"target\",\"schema\",\"connect\",\"verify\",\"close\"]: _m4_phase=\"bootstrap\"\n    out='M4R|STOP|[\"'+_m4_phase+'\",\"'+kind+'\"]'\n    if \"sys\" in globals(): print(out,file=sys.__stdout__,flush=True)\n    else: print(out,flush=True)\n    raise SystemExit(1) from None\n"
def protocol_error():
    raise RuntimeError("unsafe or malformed protocol")
def valid_record(kind,p):
    if type(p) is not list: return False
    fixed={"GUARD":["selfcheck passed"],"INIT":["ready"],"CHILD_PASS":["read-only revalidation"]}
    if kind in fixed: return p==fixed[kind]
    if kind=="STOP": return len(p)==2 and p[0] in PHASES and p[1] in EXCEPTIONS
    if kind=="CHECK_FAILED": return len(p)==1 and p[0] in LABELS
    if kind=="IDENTITY":
        return len(p)==16 and type(p[3]) is int and p[:5]==["personal_ai_brain_test","personal_ai_app","personal_ai_app",5433,"127.0.0.1"] and type(p[5]) is int and 190000<=p[5]<200000 and p[6:]==["1s","3s","on","on","repeatable read","public","public","pg_catalog,public","off","personal_ai_app"]
    if kind=="OUTCOME":
        return len(p)==5 and p[0] in REVISIONS and p[1:4]==["strict","zero rows","quiescent"] and type(p[4]) is str and re.fullmatch(r"[a-f0-9]{64}",p[4]) is not None
    return False
def decode_protocol(data):
    safe=[]
    for line in data.decode("utf-8","replace").splitlines():
        if not line.startswith("M4R|"): continue
        parts=line.split("|",2)
        if len(parts)!=3 or len(line)>10000: protocol_error()
        try:
            payload=json.loads(parts[2],parse_constant=lambda _:protocol_error())
            if not valid_record(parts[1],payload): protocol_error()
        except Exception: protocol_error()
        safe.append((parts[1],payload))
    return safe
def success_protocol(safe,code):
    return code==0 and [k for k,_ in safe]==["GUARD","INIT","IDENTITY","OUTCOME","CHILD_PASS"]
def watch(p,source,deadline):
    try: data,_=p.communicate(source,timeout=deadline)
    except subprocess.TimeoutExpired:
        p.kill();p.communicate()
        print("WATCHDOG STOP: exact owned child killed and reaped",flush=True)
        raise RuntimeError("watchdog deadline")
    except BaseException:
        p.kill();p.communicate()
        raise
    return data,p.returncode

def run_once(private_url):
    env={**env0,"TEST_DATABASE_URL":private_url}
    p=subprocess.Popen([sys.executable,"-I","-B","-u","-"],stdin=subprocess.PIPE,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,cwd=str(BACKEND),env=env)
    print("START one read-only revalidation deadline 40s",flush=True)
    data,code=watch(p,child_source(CHILD).encode("utf-8"),40)
    safe=decode_protocol(data)
    # Do not print outcome as accepted evidence unless all checks and final marker pass.
    good=success_protocol(safe,code)
    for kind,payload in safe:
        if kind in ("OUTCOME","CHILD_PASS") and not good: continue
        print("M4R|"+kind+"|"+json.dumps(payload,ensure_ascii=True,separators=(",",":")),flush=True)
    print("WATCHDOG EXIT",code,flush=True)
    require(good,"successful complete verifier")
    return safe[3][1][0]
ok=False
revision=None
private_url=None
try:
    require(pathlib.Path.cwd().resolve()==BACKEND.resolve(),"wrong cwd")
    require(pathlib.Path(sys.executable).resolve()==(BACKEND/".venv/Scripts/python.exe").resolve(),"wrong interpreter")
    private_url=os.environ.pop("TEST_DATABASE_URL",None)
    require(bool(private_url),"explicit credential prompt required")
    checkpoint("PREFLIGHT")
    revision=run_once(private_url)
    ok=True
except BaseException:
    print("STOP: read-only verification unverified; no retry or next action",flush=True)
finally:
    private_url=None
    try: checkpoint("POSTFLIGHT")
    except BaseException:
        ok=False
        print("POSTFLIGHT STOP: source checkpoint discrepancy",flush=True)
if ok:
    print("REVALIDATION COMPLETE:",revision,"strict; no evidence of historical preservation; await separate review",flush=True)
else:
    print("REVALIDATION STOP: unverified",flush=True)
raise SystemExit(0 if ok else 1)
'@
```

### 4C — wrapper function (staging only)
```powershell
function Invoke-M4ReadOnlyRevalidation {
    [CmdletBinding()]
    param()
    $ErrorActionPreference = 'Stop'
    $child = $M4RevalidationChild.Replace("`r`n", "`n").TrimEnd([char]10)
    $parent = $M4RevalidationParent.Replace("`r`n", "`n").TrimEnd([char]10)
    $scriptText = "CHILD = r'''`n" + $child + "`n'''`n" + $parent + "`n"
    $sha = [Security.Cryptography.SHA256]::Create()
    try {
        $actual = [BitConverter]::ToString($sha.ComputeHash([Text.UTF8Encoding]::new($false).GetBytes($scriptText))).Replace('-','').ToLowerInvariant()
    } finally { $sha.Dispose() }
    if ($actual -ne 'c1d76ce885ce3708064bc66b5bb8a729aa6679b06bc2623ded223dc9a712ef0e') { throw 'STOP: staged revalidation fingerprint differs' }
    if ((Get-Location).Path -ne 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend') { throw 'STOP: wrong backend working directory' }
    if (-not (Test-Path -LiteralPath '.\.venv\Scripts\python.exe' -PathType Leaf)) { throw 'STOP: existing venv unavailable' }
    if (Test-Path Env:TEST_DATABASE_URL) { throw 'STOP: existing process URL; use fresh ordinary PowerShell' }
    $confirm = Read-Host 'Only after separate approval and quiescing all test DB writers/sessions, type REVIEWED-READONLY-QUIESCED'
    if ($confirm -cne 'REVIEWED-READONLY-QUIESCED') { throw 'STOP: confirmation missing' }
    $secure=$null
    $ptr=[IntPtr]::Zero
    $plain=$null
    try {
        $secure=Read-Host 'Enter isolated personal_ai_app password (hidden)' -AsSecureString
        if ($secure.Length -eq 0) { throw 'STOP: empty password' }
        $ptr=[Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure)
        $plain=[Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)
        $env:TEST_DATABASE_URL='postgresql+psycopg://personal_ai_app:'+[Uri]::EscapeDataString($plain)+'@127.0.0.1:5433/personal_ai_brain_test'
        [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
        $ptr=[IntPtr]::Zero
        $plain=$null
        $scriptText | .\.venv\Scripts\python.exe -I -B -u -
        if ($LASTEXITCODE -ne 0) { throw 'STOP: read-only verifier returned nonzero' }
    } catch {
        throw 'STOP: revalidation unverified; no retry or next action'
    } finally {
        if ($ptr -ne [IntPtr]::Zero) { [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr) }
        $plain=$null
        if ($null -ne $secure) { $secure.Dispose() }
        if (Test-Path Env:TEST_DATABASE_URL) { Remove-Item -LiteralPath Env:TEST_DATABASE_URL }
    }
}
```

### 4D — separate invocation boundary (NOT now authorized)
Once independently reviewed and explicitly approved for one live read-only verification, invoke only:
```powershell
Invoke-M4ReadOnlyRevalidation
```
When asked confirmation, type exactly `REVIEWED-READONLY-QUIESCED` and press Enter. Only when next prompt asks for isolated role password, enter it hidden. These are separate; never enter password in confirmation field. Do not run Procedure A or B, or any other commands following result. In this execution neither invocation nor password prompt occurred.

### Safe outcome interpretation
- **REVALIDATION COMPLETE: 0002_align_check_names strict** with full accepted child protocol, watchdog exit 0 and POSTFLIGHT PASS: current isolated 0002 verified at sampled quiescent read-only snapshot. Review and separately decide whether to approve A retry; not authorization.
- **REVALIDATION COMPLETE: 0003_generation_queue strict**: current isolated 0003 verified at snapshot; **not proof of historical preservation or previously successful cutover**. Do not rerun A. ChatGPT review and Ayush separate decision; not permission for B.
- Any STOP, missing marker, nonzero/timeout, unknown revision, partial schema, nonzero rows or nonquiescence: **unverified**; cannot infer rollback, migration outcome or repair; stop and await review. Only full parent COMPLETE is accepted evidence, provisional OUTCOME alone is insufficient. No automatic live next action.

## 5. Source checkpoint
Pre/post identical: root C:/Users/ayush/Desktop/personal_ai_second_engineering_brain; origin https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain.git; main HEAD/origin/main `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`; live GitHub main identical (ahead/behind 0). F4 tree compare against a9d14ebf6d14a03983248556e3799922997c305f exit 0. Exact 24 modified and 10 untracked, staged empty, diff/cached diff --check exit 0; 34/34 SHA256 identical before/after. No source write, stage, commit, checkout or push.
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
# For each listed path: Get-FileHash -Algorithm SHA256 -LiteralPath '<path>'
```
| Status | Path | SHA-256 reviewed = pre = post |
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

## 6. STOP and next gate
Only this records report published. No PostgreSQL access including read-only, no real secret/.env/provider/app startup/migration/DB test, no source/dependency/config change, no A/B invocation, frontend, repair, retry or privilege expansion. Main DB untouched by scope. Last verified isolated revision 0002; actual state unverified. M4-S1/S2/S3 remain open. ChatGPT High technical review of exact verifier and hashes, Codex High for subsequent separately approved work; use actual available model choices. Await Ayush's explicit decision on **one** live read-only revalidation.

## Appendix: exact offline harness and commands (evidence only)
From backend, read installed dependency source via Get-Content (psycopg connection.py lines 78–179, generators.py lines 61–85, _connection_base.py _start_query/_get_tx_start_command/_set_read_only/_set_isolation_level/_rollback_gen; tests/schema_guard.py from line 146 and definitions). Uses actual psycopg private method and schema guard fingerprint verified. The PowerShell wrapper was parsed using [System.Management.Automation.Language.Parser]::ParseInput($wrapped,[ref]$tokens,[ref]$errors) on exact §4C text; SHA256 through .NET UTF8Encoding(false) LF normalization.

Harness transmitted in memory (ASCII hex chunks 2000 chars, END terminator) to existing venv:
```powershell
.\.venv\Scripts\python.exe -I -B -u -c 'import getpass; exec(bytes.fromhex(str().join(iter(lambda:getpass.getpass(chr(62)),chr(69)+chr(78)+chr(68)))))'
```
No password or real secret: getpass merely suppressed echo of synthetic script text. Exact harness starts `import sys,os,json,re,subprocess,hashlib,ast,time`, then `child=<Python string literal of exact §4A body>` and `parent=<Python string literal of exact §4B body>`; remainder below. No local files. **Evidence only; no rerun authorization.**
```python
composed="CHILD = r'''\n"+child+"\n'''\n"+parent+"\n"
for label,value in (("CHILD",child),("PARENT",parent),("COMPOSED",composed)):
    ast.parse(value)
    print(label,hashlib.sha256(value.encode()).hexdigest(),flush=True)
exec(parent[parent.index("PHASES="):parent.index("def run_once(")],globals())
safe_child=child.replace("raw_attempt=psycopg.Connection._connect_attempt","raw_attempt=forbidden").replace("raw_start=psycopg.generators.connect_start","raw_start=forbidden")
assert safe_child!=child
safe_child=safe_child[:safe_child.index("# end of initialization")]
fake="# Only synthetic results; no physical connection.\nclass FakeReader:\n    def __init__(self,rev,drift):\n        self.rev=rev\n        self.drift=drift\n        self.pg3=rev==\"0003_generation_queue\"\n    def exec_driver_sql(self,q):\n        assert q in ALLOWED_SQL\n        if q==IDENTITY_SQL:\n            row=(\"personal_ai_brain_test\",\"personal_ai_app\",\"personal_ai_app\",5433,\"127.0.0.1\",190000,\"1s\",\"3s\",\"on\",\"on\",\"repeatable read\",\"public\",\"public\",\"pg_catalog,public\",\"off\",\"personal_ai_app\")\n            if self.drift==\"identity\": row=row[:4]+(\"127.0.0.2\",)+row[5:]\n            if self.drift==\"writable\": row=row[:8]+(\"off\",)+row[9:]\n            return [row]\n        if q==QUIET_SQL: return [(1 if self.drift==\"busy\" else 0,)]\n        if q==TABLES_SQL: return [(n,\"r\",\"personal_ai_app\",False,False) for n in (\"alembic_version\",\"conversations\",\"messages\")]\n        if q==REV_SQL:\n            if self.drift==\"unknown\": return [(\"unknown\",)]\n            if self.drift==\"multiple\": return [(self.rev,),(\"0003_generation_queue\",)]\n            return [(self.rev,)]\n        cols=sg._COLUMNS_0003 if self.pg3 else sg._COLUMNS\n        cons=sg._CONSTRAINTS_0003 if self.pg3 else sg._CONSTRAINTS\n        nn=sg._NOT_NULL_0003 if self.pg3 else sg._NOT_NULL\n        ix=sg._INDEXES_0003 if self.pg3 else sg._INDEXES\n        if q==RELATIONS_SQL:\n            rows=[(n,\"r\") for n in (\"alembic_version\",\"conversations\",\"messages\")]+[(n,\"i\") for _,n in ix]\n            return rows+[(\"unexpected\",\"i\")] if self.drift==\"extra\" else rows\n        if q==ZERO_SQL: return [(0,1,1)] if self.drift==\"rows\" else [(0,0,0)]\n        if \"SELECT current_setting('transaction_read_only')\" in q: return [(\"on\",\"personal_ai_brain_test\",\"personal_ai_app\",5433,190000)]\n        if \"SELECT c.relname, c.relkind\" in q: return [(n,\"r\") for n in (\"alembic_version\",\"conversations\",\"messages\")]\n        if \"SELECT c.relname, a.attname\" in q:\n            rows=[(*k,*v) for k,v in cols.items()]\n            return rows[:-1] if self.drift==\"partial\" else rows\n        if \"SELECT c.relname, co.conname\" in q:\n            return [(*k,*v,True,False,False,None,0) for k,v in cons.items()]+[(*k,\"n\",\"NOT NULL \"+v,True,False,False,v,1) for k,v in nn.items()]\n        if \"SELECT t.relname, i.relname\" in q:\n            rows=[]\n            for (t,n),(u,p,keys,pred) in ix.items():\n                definition=f\"CREATE {'UNIQUE ' if u else ''}INDEX {n} ON public.{t} USING btree ({keys})\"\n                if pred is not None: definition+=\" WHERE \"+pred\n                rows.append((t,n,u,p,True,True,definition,pred))\n            return rows\n        if \"SELECT (SELECT count(*) FROM public.conversations)\" in q: return [(0,0)]\n        raise AssertionError(\"unmapped synthetic query\")\nif PROBE_CASE in (\"strict2\",\"strict3\",\"unknown\",\"multiple\",\"partial\",\"rows\",\"busy\",\"identity\",\"writable\",\"extra\"):\n    rev=\"0003_generation_queue\" if PROBE_CASE==\"strict3\" else \"0002_align_check_names\"\n    drift=\"\" if PROBE_CASE.startswith(\"strict\") else PROBE_CASE\n    result=classify(FakeReader(rev,drift))\n    assert result==rev\nelif PROBE_CASE==\"native\":\n    psycopg.Connection._connect_attempt(conninfo,timeout=5)\nelif PROBE_CASE==\"native_start\":\n    psycopg.generators.connect_start(conninfo)\nelif PROBE_CASE==\"wrong_native\":\n    psycopg.Connection._connect_attempt(make_conninfo(\"\",**{**params,\"port\":\"5432\"}),timeout=5)\nelif PROBE_CASE==\"write\":\n    Reader(None).exec_driver_sql(\"DELETE FROM public.messages\")\nelif PROBE_CASE==\"read_only_command\":\n    from psycopg._connection_base import BaseConnection\n    class Fake:\n        autocommit=False\n        read_only=None\n        isolation_level=None\n        deferrable=None\n        _begin_statement=b\"\"\n        prepare_threshold=5\n        info=type(\"Info\",(),{\"transaction_status\":psycopg.pq.TransactionStatus.IDLE})()\n        _get_tx_start_command=BaseConnection._get_tx_start_command\n    fake=Fake()\n    configure_readonly(fake)\n    assert fake.read_only and fake._get_tx_start_command()==b\"BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY\"\nelif PROBE_CASE==\"guard\":\n    sys.audit(\"subprocess.Popen\",None,None,None,None)\nelif PROBE_CASE==\"init\":\n    assert conninfo_to_dict(conninfo)==params\nelse: raise AssertionError(\"unexpected probe\")\nprint(\"PROBE|PASS\",flush=True)"
keys={"SYSTEMROOT","WINDIR","PATH","TEMP","TMP","LOCALAPPDATA","APPDATA","USERPROFILE","COMSPEC","SYSTEMDRIVE","HOMEDRIVE","HOMEPATH","PROCESSOR_ARCHITECTURE","NUMBER_OF_PROCESSORS","PATHEXT","OS"}
base={k:os.environ[k] for k in os.environ if k.upper() in keys}
url="postgresql+psycopg://personal_ai_app:synthetic%40dummy%25@127.0.0.1:5433/personal_ai_brain_test"
cases=[(name,url,{},0 if name in ("init","strict2","strict3","read_only_command") else 1) for name in ("init","strict2","strict3","read_only_command","unknown","multiple","partial","rows","busy","identity","writable","extra","native","native_start","wrong_native","write","guard")]
cases += [("init",bad,{},1) for bad in (url.replace("127.0.0.1","localhost"),url.replace("5433","5432"),url.replace("personal_ai_brain_test","personal_ai_brain"),url.replace("personal_ai_app","postgres"),url+"?sslmode=require",url.replace("synthetic%40dummy%25",""),url.replace("postgresql+psycopg","postgresql"))]
cases.append(("init",url,{"PGHOST":"example.invalid"},1))
for i,(name,uri,extra,expected) in enumerate(cases):
    env={**base,"TEST_DATABASE_URL":uri,**extra}
    src="PROBE_CASE="+repr(name)+"\n"+safe_child+"\n"+fake
    proc=subprocess.Popen([sys.executable,"-I","-B","-u","-"],stdin=subprocess.PIPE,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,env=env)
    data,code=watch(proc,child_source(src).encode(),20)
    records=decode_protocol(data)
    passed=b"PROBE|PASS" in data
    print("CASE",i+1,name,code,records,flush=True)
    assert code==expected and passed==(expected==0) and records and (records[-1][0]=="STOP" if expected else any(k=="INIT" for k,_ in records))
bad=[b'M4R|STOP|["target","some_secret"]',b'M4R|OUTCOME|["unknown","strict","zero rows","quiescent","x"]',b'M4R|IDENTITY|["secret"]',b'M4R|CHECK_FAILED|["secret"]',b'M4R|INIT|not-json',b'M4R|BOGUS|[]',b'M4R|INIT|["ready","extra"]']
for data in bad:
    try: decode_protocol(data)
    except RuntimeError: pass
    else: raise AssertionError("bad protocol accepted")
print("PROTOCOL REJECT",len(bad),flush=True)
identity=["personal_ai_brain_test","personal_ai_app","personal_ai_app",5433,"127.0.0.1",190000,"1s","3s","on","on","repeatable read","public","public","pg_catalog,public","off","personal_ai_app"]
good=[("GUARD",["selfcheck passed"]),("INIT",["ready"]),("IDENTITY",identity),("OUTCOME",["0002_align_check_names","strict","zero rows","quiescent","a"*64]),("CHILD_PASS",["read-only revalidation"])]
assert all(valid_record(k,v) for k,v in good)
assert success_protocol(good,0) and not success_protocol(good,1) and not success_protocol(good[:-1],0) and not success_protocol(good+[("STOP",["close","RuntimeError"])],0)
print("SUCCESS GATE PASS",flush=True)
q=subprocess.Popen([sys.executable,"-I","-B","-u","-"],stdin=subprocess.PIPE,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,env=base)
try: watch(q,b"import time; time.sleep(3)",0.1)
except RuntimeError: assert q.poll() is not None
else: raise AssertionError("watchdog failed")
print("WATCHDOG KILL REAP PASS",flush=True)
```
