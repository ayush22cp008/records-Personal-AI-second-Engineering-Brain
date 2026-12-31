# Chat 6 / Node 1 / Day 6 — M4-S2/S3 Read-only verifier final safety audit
31 December 2026 IST | **OFFLINE CORRECTIONS VERIFIED; LIVE SAFETY REVIEW BLOCKED — STOP.**

## 1. Scope and result
[Approved instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/18af5b80748137fc372396dacc0f2ab64ff91718/03_IMPLEMENTATION/prompts/Chat6_Node1_Instruction_M4S2S3_ReadOnlyVerifierFinalSafetyAudit.md); [pinned preparation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/1f16b8386f3eac2e9bfe671585f556d02ed87ec9/03_IMPLEMENTATION/implementation_reports/Chat6_Node1_M4S2S3_IsolatedDBReadOnlyRevalidationPreparation_Report.md); [prior authorization](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/75ca75f090b3bba3d31523f02702ad6d1f6927ae/03_IMPLEMENTATION/prompts/Chat6_Node1_Instruction_M4S2S3_IsolatedDBReadOnlyRevalidationPreparation.md). The prior offline preparation is accepted in scope only. No new database state evidence. Last verified 0002_align_check_names; actual isolated state unknown. F4 checkpoint exact pre/post.

**Verified correction:** predecessor counted seven SELECT constants but did not deterministically pin their contents. Now exact SQL source AST, source file fingerprint, seven source call hashes and six named verifier hashes checked before any connection; runtime SQL literal set compared and frozen; exact Reader gate remains. Timeout normalization now semantic, integer-only with documented units, exact typed meaning; normalized output fixed. All 35 synthetic cases passed.

**New unresolved safety issue (documented static risk; not evidence of an existing malicious object):** prior reviewed `search_path=public` means implicit pg_catalog followed by public. PG19's installed docs typeconv-func.html and typeconv-oper.html say distinct-signature candidates are considered irrespective of path order, and exact type matching can prefer a more-specific candidate. Example: schema guard calls unqualified `cardinality(co.conkey)`, with conkey int2[] and builtin cardinality(anyarray); hypothetical user-schema exact-typed overload could be selected. Other polymorphic calls/operators also deserve review. A STABLE/IMMUTABLE builtin audit does not prove the runtime resolution is to that builtin under the current path. Server read-only blocks ordinary writes but not all possible side effects (sql-set-transaction.html explicitly distinguishes high-level read-only from all disk writes); it cannot establish arbitrary user-defined function/operator safety. No evidence the isolated test DB actually contains such overloads; no live inspection authorized. Cannot silently strengthen to pg_catalog-only and claim exact catalog expectations remain valid: current_schema/effective schemas would change, and schema_guard expects unqualified FOREIGN KEY REFERENCES names in deparser text; PG19 documentation describes decompiled text but does not promise the exact qualification/spelling under a changed path. No guess and no changes to schema_guard allowed. Additional SQL verification outside the 13 pinned slots not authorized here. **Live hold intentionally added before credentials in wrapper, before child launch in parent, and before dispatch in child.** Recommend ChatGPT/Ayush review a separately scoped resolution: catalog-only search path with strictly reviewed exact schema representation under that path, or audited exact qualification/semantic preservation of all function/operator bindings. Do not simply remove hold, trust path ordering or broaden query scope. No executable live-ready procedure asserted.

## 2. Exact SQL audit
Inspected all seven _rows calls of fingerprinted backend/tests/schema_guard.py and six original verifier constants via Python AST, without importing or running application/migration/test code. SHA256 of decoded literal UTF-8 bytes including leading/trailing whitespace and LF. **13 statement slots, 12 unique strings** because REV_SQL and schema_6 are byte-identical. Prior SQL text unchanged. Every statement is a single SELECT with no writable CTE, SELECT INTO, FOR UPDATE/SHARE or other explicit row-lock clause, multiple statements, DDL/DML, write function or setting-changing function in the literal. Ordinary SELECT may take AccessShare locks; this is not a no-lock guarantee. No unsafe query accepted by literal allowlist. Values are fixed catalog/data reads, no arbitrary interpolation. Runtime name resolution caveat above applies; no assurance of arbitrary user-defined server objects.

| Slot | Exact SHA-256 | Purpose/read-only semantics |
|---|---|---|
| schema_1 | `1d6bc972186788d0884dcf7a8025a8ec788e1ae65865a3ce28710a115406c669` | Identity subset: transaction_read_only, actual DB/user/port and server_version_num. current_setting reads GUC; current_database/current_user and inet_server_port read connection metadata; int cast. |
| schema_2 | `1ce01f839254b8dd86e486c43d303c96b752cb14cbc450533842cd664f5cc4c1` | List public relation name/kind from pg_class joined to pg_namespace; filters relation kinds. Catalog-only joins and comparisons. |
| schema_3 | `15a0f490cb50ad14e8063e34dcc89fddf53f831f2e8bff378344f891cbb14195` | Column metadata via pg_class/namespace/attribute/attrdef. format_type renders type name; pg_get_expr deparses stored default, does not evaluate default. Joins and filters dropped columns. |
| schema_4 | `a0124e5ce67cf334caa05cf6bfb801934c6568dc55c53408a2810dbb11930ebf` | Constraints/NOT NULL inventory via pg_constraint/class/namespace/attribute. pg_get_constraintdef reconstructs DDL text, does not execute it; cardinality counts conkey array elements. Array subscript and catalog joins. **Unqualified cardinality is resolution-risk blocker below.** |
| schema_5 | `1a1a1b27a9fda48363f68efa4e02d91e824de1ae52f12c191a9174a1765227a9` | Index inventory via pg_index/class/namespace. pg_get_indexdef/pg_get_expr reconstruct catalog text/predicate, no predicate execution or DDL. Booleans/names only. |
| schema_6 | `b0413f4c5d328d1b7fc7c7e4208a218dfca9e31ae6217d54085ad4bff02c0a02` | Read version_num from explicitly qualified public.alembic_version. Prior verifier checks ordinary owned tables and no RLS before reading it. |
| schema_7 | `33759fc136789f8a042e84fc0ca11ce5136724d83f3243d07718f696afbec159` | Two scalar subqueries count rows from qualified conversations/messages; read-only aggregate, no locking clause. |
| IDENTITY_SQL | `58614ba7e7eedcc3b350a3fd8c90071d1585298c0dd6bde02497b4abecc2b492` | Actual server identity/current/session user/port/address/version, current/default read-only, timeouts/isolation/search path/current/effective schemas, row_security and DB owner via scalar pg_database subquery. Functions are metadata readers; host returns text without mask; array_to_string formats names. |
| QUIET_SQL | `c987269af221ae369d36af0533b62c336653f7c0e61de594b95941405b6ac8f6` | Count other same-database sessions from pg_stat_activity (documented view over pg_stat_get_activity and catalog joins), excluding pg_backend_pid; sample not lock. |
| TABLES_SQL | `fbb1bac1c70c49a16f661e52cc405326b4944dda381cf7db948ca88fd5443013` | List public ordinary table names/kinds/owners/RLS/force-RLS flags; pg_get_userbyid resolves role name. Catalog joins, filters and ORDER BY only. |
| RELATIONS_SQL | `6fd6afe0dd06fe9b706ea64867e2dba8d6b72d3097e1c43f825187dd0717e275` | Exact public relation/index names/kinds from pg_class/namespace; catalog-only. |
| REV_SQL | `b0413f4c5d328d1b7fc7c7e4208a218dfca9e31ae6217d54085ad4bff02c0a02` | Same exact version_num SELECT as schema_6; duplicate slot intentionally pinned separately. |
| ZERO_SQL | `33032f6502e8a7242f4b7a3abb0d274b9dd66e171c1bee7687aebb8575edad88` | Three scalar count subqueries for conversation rows, message rows and PENDING/PROCESSING rows; no DML/explicit locks. |

Exact 13 strings (decoded SQL literal strings; JSON escaping makes embedded newlines/trailing whitespace unambiguous):
```json
{
  "schema_1": "\n        SELECT current_setting('transaction_read_only'), current_database(),\n               current_user, inet_server_port(),\n               current_setting('server_version_num')::int\n    ",
  "schema_2": "\n        SELECT c.relname, c.relkind\n        FROM pg_catalog.pg_class c\n        JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace\n        WHERE n.nspname = 'public' AND c.relkind IN ('r','p','v','m','f','S')\n    ",
  "schema_3": "\n        SELECT c.relname, a.attname,\n               pg_catalog.format_type(a.atttypid, a.atttypmod), a.attnotnull,\n               pg_catalog.pg_get_expr(d.adbin, d.adrelid)\n        FROM pg_catalog.pg_class c\n        JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace\n        JOIN pg_catalog.pg_attribute a ON a.attrelid = c.oid\n        LEFT JOIN pg_catalog.pg_attrdef d\n            ON d.adrelid = c.oid AND d.adnum = a.attnum\n        WHERE n.nspname = 'public' AND c.relkind = 'r'\n          AND a.attnum > 0 AND NOT a.attisdropped\n    ",
  "schema_4": "\n        SELECT c.relname, co.conname, co.contype,\n               pg_catalog.pg_get_constraintdef(co.oid, true),\n               co.convalidated, co.condeferrable, co.condeferred,\n               a.attname, cardinality(co.conkey)\n        FROM pg_catalog.pg_constraint co\n        JOIN pg_catalog.pg_class c ON c.oid = co.conrelid\n        JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace\n        LEFT JOIN pg_catalog.pg_attribute a\n            ON a.attrelid = c.oid AND a.attnum = co.conkey[1] AND co.contype = 'n'\n        WHERE n.nspname = 'public'\n    ",
  "schema_5": "\n        SELECT t.relname, i.relname, x.indisunique, x.indisprimary,\n               x.indisvalid, x.indisready, pg_catalog.pg_get_indexdef(i.oid),\n               pg_catalog.pg_get_expr(x.indpred, x.indrelid)\n        FROM pg_catalog.pg_index x\n        JOIN pg_catalog.pg_class t ON t.oid = x.indrelid\n        JOIN pg_catalog.pg_class i ON i.oid = x.indexrelid\n        JOIN pg_catalog.pg_namespace n ON n.oid = t.relnamespace\n        WHERE n.nspname = 'public'\n    ",
  "schema_6": "SELECT version_num FROM public.alembic_version",
  "schema_7": "\n        SELECT (SELECT count(*) FROM public.conversations),\n               (SELECT count(*) FROM public.messages)\n    ",
  "IDENTITY_SQL": "SELECT current_database(), current_user, session_user,\n    inet_server_port(), host(inet_server_addr()), current_setting('server_version_num')::int,\n    current_setting('lock_timeout'), current_setting('statement_timeout'),\n    current_setting('transaction_read_only'), current_setting('default_transaction_read_only'),\n    current_setting('transaction_isolation'), current_setting('search_path'),\n    current_schema(), array_to_string(current_schemas(true),','), current_setting('row_security'),\n    (SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname=current_database())",
  "QUIET_SQL": "SELECT count(*) FROM pg_stat_activity WHERE datname=current_database() AND pid<>pg_backend_pid()",
  "TABLES_SQL": "SELECT c.relname,c.relkind,pg_get_userbyid(c.relowner),c.relrowsecurity,c.relforcerowsecurity\n    FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace\n    WHERE n.nspname='public' AND c.relkind IN ('r','p','v','m','f','S') ORDER BY c.relname",
  "RELATIONS_SQL": "SELECT c.relname,c.relkind FROM pg_catalog.pg_class c\n    JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace\n    WHERE n.nspname='public' AND c.relkind IN ('r','p','i','I','v','m','f','S') ORDER BY c.relname",
  "REV_SQL": "SELECT version_num FROM public.alembic_version",
  "ZERO_SQL": "SELECT (SELECT count(*) FROM public.conversations),(SELECT count(*) FROM public.messages),(SELECT count(*) FROM public.messages WHERE status IN ('PENDING','PROCESSING'))"
}
```

**Installed catalog evidence:** PostgreSQL 19 installation at C:/Program Files/PostgreSQL/19/include/server/pg_config.h defines PG_VERSION 19.0 and PG_VERSION_NUM 190000; share/postgres.bki built-in pg_proc rows, headers pg_proc.h flags confirm s=stable, i=immutable. Metadata readers current_database, current_schema/current_schemas, inet_server_addr/port, current_setting, pg_get_userbyid, pg_backend_pid, format_type, pg_get_expr/constraintdef/indexdef, array_to_string are stable; host, cardinality and count aggregate immutable. pg_stat_get_activity stable; system_views.sql lines 939–965 view selects activity and joins pg_database/pg_authid. Docs functions-info, functions-net, functions-admin, functions-array, functions-aggregate describe read/display functions (no setting modification, no expression execution by deparser). This proves intended builtin semantics, not actual resolution in unverified public path. Catalog equality/operators and type casts are comparisons/format operations when bound to builtins. No side-effectful builtin called. Unknown runtime overload risk is held, not assumed away.

## 3. PostgreSQL 19 identity/representation review (offline)
Read installed HTML under C:/Program Files/PostgreSQL/19/doc/src/sgml/html, sample config, catalog headers and BKI; no external database access. Docs are version-matched installation evidence, not live server output.

| Field | Evidence / handling |
|---|---|
| current_database, current_user, session_user | functions-info: database name, effective/session user; require exact personal_ai_brain_test / personal_ai_app / personal_ai_app string. DB owner pg_database.datdba via pg_get_userbyid, exact role. catalog-pg-database documents datdba ownership. |
| Address, port, PG version | functions-info: server accepted IP/port, NULL for Unix socket; functions-net host outputs address text without mask. Exact 127.0.0.1, typed 5433 int; numeric current_setting server_version_num cast int requires PG19 range 190000–199999; installed header version only. |
| Lock/statement timeouts | runtime-config-client, sample config: unit ms absent explicit suffix. functions-admin: current_setting text equivalent SHOW; config-setting valid us,ms,s,min,h,d and explicit string units. Not assuming server canonical text formatting. Integer-only parser converts exactly to milliseconds, no float/exponent/sign/fraction/extra text, capped input; accepted meaning 1000 and 3000 ms only. Emit canonical validated 1s/3s; reject nonstring, nonintegral or drift. |
| transaction_read_only and default_transaction_read_only | runtime-config-client and sql-set-transaction: default sets each new transaction; BEGIN READ ONLY sets access before query; current_setting text on checked independently for both. Psycopg 3.3.11 generates exact BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY (offline fake driver check). No commit, rollback/close only own verifier transaction; no other writes. |
| isolation | runtime-config-client enum repeatable read, sql-set-transaction snapshot semantics. Exact text repeatable read. |
| search_path/current schema/effective schemas | runtime-config-client and ddl-schemas: pg_catalog implicitly first if absent, current_schema is first explicit searchable schema, current_schemas(true) includes implicit ones ordered. Target startup search_path public; exact public/public/pg_catalog,public and no extra schemas or temp. Documented expected representation, actual unknown; unresolved name resolution issue above. |
| row_security | runtime-config-client off raises error rather than silently applying row policy; verify off and ordinary owned tables no relrowsecurity/relforcerowsecurity (catalog-pg-class). |
| Catalog schema | catalog-pg-constraint documents not-null constraints and conkey int2[]; catalog-pg-attribute/class/index/namespace/attrdef describe expected fields. functions-info states deparser reconstruction, not original DDL; actual whitespace/parenthesization/qualification not promised. Preserve exact prior revision-specific strict comparisons, stop on mismatch. |
| Quiescence | monitoring-stats identifies datname/PID; system_views.sql confirms view join, current role visibility/documented stats limitations. One point-in-time sample, not exclusive lock; manual session quiescence required. |

No actual PG19 query, connection, output, identity, deparser spelling or row state inferred. The test harness fake results are synthetic. Prior accepted path and schema comparisons left intact until separate safety decision. No workaround that weakens proofs.

## 4. Correction delta and offline evidence
- Child verifies exact schema_guard bytes before import, parses AST for exactly seven literal _rows(connection,...) calls including non-SELECT substitutions, validates imported module path and runtime SELECT literal set equals fingerprint-pinned AST set. Exact seven sorted SHA256 and six named SHA256; require 12 unique, immutable frozenset. Existing Reader exact string/membership gate preserved. No SQL text changed; no application/test/dependency/config changes.
- Strict typed identity, semantically exact documented timeout units; canonical safe identity payload preserves parent approved format. Remaining identity meaning unchanged. Source fingerprint checks and safe label additions. Original startup read-only, explicit BEGIN mode, one native attempt and target, credentials, clean environment, quiescence and strict catalog/zero rows; no commit; guarded cleanup and deadlines unchanged.
- Live hold at three boundaries. Prepared artifact is for technical review and intentionally incapable of live dispatch. Previously staged preparation must not be run either.
- Repeated prior 25 tests with raw_attempt/raw_start hard denied, truncation before dispatch, fresh isolated venv child, synthetic dummy URL, 20s watchdog, allowlisted env. Added ten cases: normalization valid/invalid typed timeout/address/isolation/read-only/path/row_security, unsafe SELECT, multiple SQL statements, missing/extra/substituted schema pins, substituted/missing/extra verifier pins, explicit hold. Actual harness exit 0. 
| Cases | Actual safe result |
|---|---|
| 1–4 init, strict 0002/0003 synthetic classification, read-only transaction command | 4 exits 0, GUARD/INIT; synthetic identity validated for both revisions |
| 5–12 unknown/multiple/partial/rows/busy/identity/writable/extra relation | 8 exits 1, exact respective check labels |
| 13–17 native stub/start/target/write/subprocess | 5 exits 1, denial/check; no actual native access |
| 18–25 bad host/port/database/user/query/empty password/driver/PGHOST | 8 exits 1 |
| 26 semantic integer units and strict drift rejection | exit 0; validated exact expected ms, rejected drift/extras (multiple assertions) |
| 27–28 unapproved SELECT pg_sleep and multiple statements | exit 1 fixed read-only query; no cursor |
| 29–31 missing/extra/substituted schema literal set | exit 1 exact schema SQL pins, no INIT |
| 32–34 changed/missing/extra verifier statement | exit 1 exact verifier SQL pins, no INIT |
| 35 explicit child hold | exit 1 public schema resolution review hold |
| Protocol | 7/7 malformed rejected, final gate success/failure assertions passed |
| Watchdog | exact synthetic sleeping child 0.1s timeout killed/reaped; passed |

All 35 expected synthetic cases passed; 5 positive/30 expected denials. Exact child/parent/composed AST parse passed; wrapper PowerShell Parser.ParseInput 0 errors; hashes below. No live dispatch or credentials. User-side actual hold/invocation not executed. Offline injected hold tests child safe failure, parent and wrapper outer holds inspected statically; no attempt to run live procedure.

| Canonical artifact | SHA-256 |
|---|---|
| child | `b0593c17d3751b91dffdab10d322f309414de9c62ee4b1d5e6ddca3279f79ac5` |
| parent | `2b274c193d1779fea4f0b3a1d1c91e16374366edc6155c5a2127b861dc648fd5` |
| composed | `ee9ee549f1538d66bac86c98e75da2f0dd912ba9d90087b28eda606b99a08f7f` |
| wrapper | `67df2724c553181db5e5506ff0d886d8fff1292e7066ba5b1cddf3654bf11bfd` |
UTF-8 LF, no terminal LF per body; composed exact CHILD raw triple literal with one leading/trailing newline plus parent one terminal LF. These **supersede for audit only**, NOT live authorization. Old preparation hashes must not be used.

## 5. Complete corrected staging for review (LIVE HOLD)
Exact full copy/paste text below, staged only. Do not invoke either old or new procedure. Stage definitions only if reviewer requests; no DB access or password. Order: ordinary PowerShell backend, §5A, §5B, §5C. These text assignments/function definition do not execute. 
### 5A child text
```powershell
$M4RevalidationChild = @'
import sys,os,json,re,socket,importlib.abc,hashlib,ast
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
schema_path=os.path.realpath(os.path.join(os.getcwd(),"tests","schema_guard.py"))
with open(schema_path,"rb") as schema_file:
    schema_bytes=schema_file.read()
require(hashlib.sha256(schema_bytes).hexdigest()=="65fb2c0eee7f2e490c7662724ee48f2d08400d65909777998b77970a48cdfec3","reviewed schema source")
tree=ast.parse(schema_bytes)
verify_nodes=[n for n in tree.body if isinstance(n,ast.FunctionDef) and n.name=="_verify"]
require(len(verify_nodes)==1,"reviewed schema query AST")
calls=[n for n in ast.walk(verify_nodes[0]) if isinstance(n,ast.Call) and isinstance(n.func,ast.Name) and n.func.id=="_rows"]
require(len(calls)==7 and all(len(n.args)==2 and not n.keywords and isinstance(n.args[0],ast.Name) and n.args[0].id=="connection" and isinstance(n.args[1],ast.Constant) and type(n.args[1].value) is str for n in calls),"reviewed schema query AST")
schema_sql=tuple(n.args[1].value for n in calls)
from tests import schema_guard as sg
require(os.path.realpath(sg.__file__)==schema_path,"reviewed schema source")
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
# Pin the exact seven _rows call literals and six named verifier constants.
# REV_SQL is identical to one schema guard statement: 13 slots / 12 unique SQL texts.
PINNED_SCHEMA=["15a0f490cb50ad14e8063e34dcc89fddf53f831f2e8bff378344f891cbb14195","1a1a1b27a9fda48363f68efa4e02d91e824de1ae52f12c191a9174a1765227a9","1ce01f839254b8dd86e486c43d303c96b752cb14cbc450533842cd664f5cc4c1","1d6bc972186788d0884dcf7a8025a8ec788e1ae65865a3ce28710a115406c669","33759fc136789f8a042e84fc0ca11ce5136724d83f3243d07718f696afbec159","a0124e5ce67cf334caa05cf6bfb801934c6568dc55c53408a2810dbb11930ebf","b0413f4c5d328d1b7fc7c7e4208a218dfca9e31ae6217d54085ad4bff02c0a02"]
PINNED_VERIFIER={"IDENTITY_SQL":"58614ba7e7eedcc3b350a3fd8c90071d1585298c0dd6bde02497b4abecc2b492","QUIET_SQL":"c987269af221ae369d36af0533b62c336653f7c0e61de594b95941405b6ac8f6","TABLES_SQL":"fbb1bac1c70c49a16f661e52cc405326b4944dda381cf7db948ca88fd5443013","RELATIONS_SQL":"6fd6afe0dd06fe9b706ea64867e2dba8d6b72d3097e1c43f825187dd0717e275","REV_SQL":"b0413f4c5d328d1b7fc7c7e4208a218dfca9e31ae6217d54085ad4bff02c0a02","ZERO_SQL":"33032f6502e8a7242f4b7a3abb0d274b9dd66e171c1bee7687aebb8575edad88"}
def sql_hash(q):
    return hashlib.sha256(q.encode("utf-8")).hexdigest()
def pin_sql(schema,verifier):
    require(len(schema)==7 and all(type(q) is str for q in schema)
            and sorted(sql_hash(q) for q in schema)==PINNED_SCHEMA,"exact schema SQL pins")
    require(set(verifier)==set(PINNED_VERIFIER) and all(type(q) is str and sql_hash(q)==PINNED_VERIFIER[k] for k,q in verifier.items()),"exact verifier SQL pins")
    out=frozenset(schema)|frozenset(verifier.values())
    require(len(out)==12,"exact distinct SQL set")
    return out
VERIFIER_SQL={name:globals()[name] for name in PINNED_VERIFIER}
ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)
# AST catches non-SELECT substitutions/additions; runtime constants must match.
SCHEMA_QUERIES=frozenset(q for q in sg._verify.__code__.co_consts if type(q) is str and q.lstrip().startswith("SELECT "))
require(SCHEMA_QUERIES==frozenset(schema_sql),"exact runtime schema SQL")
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
def timeout_ms(value):
    # Documented integer units; bare numbers use the timeout parameter's ms unit.
    # No floats, signs, whitespace other than one separator, arbitrary text or coercion.
    if type(value) is not str or len(value)>20: return None
    m=re.fullmatch(r"([0-9]+)(?: ?(us|ms|s|min|h|d))?",value)
    if not m: return None
    us=int(m.group(1))*{"us":1,"ms":1000,"s":1000000,"min":60000000,"h":3600000000,"d":86400000000}[m.group(2) or "ms"]
    return us//1000 if us%1000==0 else None
def identity_ok(row):
    return (type(row) is tuple and len(row)==16 and type(row[3]) is int
            and all(type(row[k]) is str for k in range(16) if k not in (3,5))
            and row[:5]==("personal_ai_brain_test","personal_ai_app","personal_ai_app",5433,"127.0.0.1")
            and type(row[5]) is int and 190000<=row[5]<200000
            and timeout_ms(row[6])==1000 and timeout_ms(row[7])==3000
            and row[8:]==("on","on","repeatable read","public","public","pg_catalog,public","off","personal_ai_app"))
def classify(reader):
    records=reader.exec_driver_sql(IDENTITY_SQL)
    require(len(records)==1 and identity_ok(records[0]),"actual identity and read-only")
    emit("IDENTITY",*records[0][:6],"1s","3s",*records[0][8:])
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
# end of initialization; no live dispatch until public-schema resolution is reviewed
require(False,"public schema resolution review hold")
'@
```

### 5B parent text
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
LABELS=["reviewed driver","no violations before selfcheck","selfcheck denial","reviewed Windows runtime","native version metadata","no violations before platform discovery","native platform discovery","no violations after platform discovery","reviewed SQLAlchemy","isolated environment","exact isolated target","exact native parameters","one exact native start","one exact native attempt","initialization zero violations","reviewed schema source","reviewed schema query AST","exact schema SQL pins","exact verifier SQL pins","exact distinct SQL set","exact runtime schema SQL","public schema resolution review hold","fixed read-only query","actual identity and read-only","isolated quiescence","exact ordinary owned tables","recognized single revision","strict 0002 catalog","strict 0003 catalog","exact revision relations","zero rows and unresolved","verification zero violations","idle connection","read-only transaction command","one native connection","closed without violations"]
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
    require(False,"public schema resolution review hold")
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

### 5C wrapper definition (explicit hold before confirmation/password)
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
    if ($actual -ne 'ee9ee549f1538d66bac86c98e75da2f0dd912ba9d90087b28eda606b99a08f7f') { throw 'STOP: staged revalidation fingerprint differs' }
    if ((Get-Location).Path -ne 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend') { throw 'STOP: wrong backend working directory' }
    if (-not (Test-Path -LiteralPath '.\.venv\Scripts\python.exe' -PathType Leaf)) { throw 'STOP: existing venv unavailable' }
    if (Test-Path Env:TEST_DATABASE_URL) { throw 'STOP: existing process URL; use fresh ordinary PowerShell' }
    throw 'STOP: unresolved public-schema resolution risk; live verification remains blocked before password prompt'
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

### 5D separate invocation boundary — NOT AUTHORIZED
`Invoke-M4ReadOnlyRevalidation` is the former intended invocation name; **DO NOT invoke**. This version is intentionally held and would stop before confirmation or password; removing hold not authorized. After separate review and resolution, a newly fingerprinted approved procedure is required; only then could one live read-only verification be considered, with quiescence and separate confirmation/hidden password prompts. Strict 0003 never proves historical cutover/preservation. Unknown/mismatch/timeout remains unverified. No automatic next action.

## 6. Source checkpoint pre/post
Root C:/Users/ayush/Desktop/personal_ai_second_engineering_brain, origin https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain.git, branch main, HEAD/origin/main `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`; live main compare identical ahead/behind 0. F4 tree compare a9d14ebf6d14a03983248556e3799922997c305f exit 0. Exact 24 modified + 10 untracked, staged empty, both whitespace checks exit 0; 34/34 hashes identical; pre/post output identical. No source write or Git source operation changing state.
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
# For each path: Get-FileHash -Algorithm SHA256 -LiteralPath '<path>'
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

## 7. STOP and next approval gate
No PostgreSQL access (including readonly), actual verifier/A/B, migration, repair, test DB query, real password/.env, provider/app startup, source/dependency/config changes, local writes, source publication/frontend or privilege expansion. Main development DB untouched by scope. Actual isolated state unknown; last verified revision 0002. M4-S1/S2/S3 open. Only this report published. **Do not approve live invocation on this evidence.** Review unresolved function/operator resolution and strict deparser compatibility, decide narrowly scoped hardening with no live access. ChatGPT High independent technical review; Codex High for subsequent separately authorized correction. No retry/A/B.

## Appendix — reproducibility (offline only; do not rerun without authorization)
Static SQL evidence: Python ast.parse exact source via pathlib read_text and pinned child text, ast.walk _verify for _rows literals and child module assignments for named verifier constants, hashlib.sha256(q.encode("utf-8")). No import or execution for static extraction. Read-only Get-Content tests/schema_guard.py and installed PG19 headers, BKI, sample config, system_views.sql; Python stdlib HTMLParser extracted local document paragraphs with whitespace collapse. No live access or network documentation retrieval. 
Exact in-memory harness transmitted as ASCII hex chunks of 2000 chars with END terminator to backend existing venv:
```powershell
.\.venv\Scripts\python.exe -I -B -u -c 'import getpass; exec(bytes.fromhex(str().join(iter(lambda:getpass.getpass(chr(62)),chr(69)+chr(78)+chr(68)))))'
```
getpass used solely to suppress echo of synthetic script text, not password. Harness begins `import sys,os,json,re,subprocess,hashlib,ast,time` then `child=<Python literal of exact §5A body>` and `parent=<Python literal of exact §5B body>`, remainder:
```python
composed="CHILD = r'''\n"+child+"\n'''\n"+parent+"\n"
for label,value in (("CHILD",child),("PARENT",parent),("COMPOSED",composed)):
    ast.parse(value)
    print(label,hashlib.sha256(value.encode()).hexdigest(),flush=True)
exec(parent[parent.index("PHASES="):parent.index("def run_once(")],globals())
safe_child=child.replace("raw_attempt=psycopg.Connection._connect_attempt","raw_attempt=forbidden").replace("raw_start=psycopg.generators.connect_start","raw_start=forbidden")
assert safe_child!=child
safe_child=safe_child[:safe_child.index("# end of initialization")]
fake="# Only synthetic results; no physical connection.\nclass FakeReader:\n    def __init__(self,rev,drift):\n        self.rev=rev\n        self.drift=drift\n        self.pg3=rev==\"0003_generation_queue\"\n    def exec_driver_sql(self,q):\n        assert q in ALLOWED_SQL\n        if q==IDENTITY_SQL:\n            row=(\"personal_ai_brain_test\",\"personal_ai_app\",\"personal_ai_app\",5433,\"127.0.0.1\",190000,\"1s\",\"3s\",\"on\",\"on\",\"repeatable read\",\"public\",\"public\",\"pg_catalog,public\",\"off\",\"personal_ai_app\")\n            if self.drift==\"identity\": row=row[:4]+(\"127.0.0.2\",)+row[5:]\n            if self.drift==\"writable\": row=row[:8]+(\"off\",)+row[9:]\n            return [row]\n        if q==QUIET_SQL: return [(1 if self.drift==\"busy\" else 0,)]\n        if q==TABLES_SQL: return [(n,\"r\",\"personal_ai_app\",False,False) for n in (\"alembic_version\",\"conversations\",\"messages\")]\n        if q==REV_SQL:\n            if self.drift==\"unknown\": return [(\"unknown\",)]\n            if self.drift==\"multiple\": return [(self.rev,),(\"0003_generation_queue\",)]\n            return [(self.rev,)]\n        cols=sg._COLUMNS_0003 if self.pg3 else sg._COLUMNS\n        cons=sg._CONSTRAINTS_0003 if self.pg3 else sg._CONSTRAINTS\n        nn=sg._NOT_NULL_0003 if self.pg3 else sg._NOT_NULL\n        ix=sg._INDEXES_0003 if self.pg3 else sg._INDEXES\n        if q==RELATIONS_SQL:\n            rows=[(n,\"r\") for n in (\"alembic_version\",\"conversations\",\"messages\")]+[(n,\"i\") for _,n in ix]\n            return rows+[(\"unexpected\",\"i\")] if self.drift==\"extra\" else rows\n        if q==ZERO_SQL: return [(0,1,1)] if self.drift==\"rows\" else [(0,0,0)]\n        if \"SELECT current_setting('transaction_read_only')\" in q: return [(\"on\",\"personal_ai_brain_test\",\"personal_ai_app\",5433,190000)]\n        if \"SELECT c.relname, c.relkind\" in q: return [(n,\"r\") for n in (\"alembic_version\",\"conversations\",\"messages\")]\n        if \"SELECT c.relname, a.attname\" in q:\n            rows=[(*k,*v) for k,v in cols.items()]\n            return rows[:-1] if self.drift==\"partial\" else rows\n        if \"SELECT c.relname, co.conname\" in q:\n            return [(*k,*v,True,False,False,None,0) for k,v in cons.items()]+[(*k,\"n\",\"NOT NULL \"+v,True,False,False,v,1) for k,v in nn.items()]\n        if \"SELECT t.relname, i.relname\" in q:\n            rows=[]\n            for (t,n),(u,p,keys,pred) in ix.items():\n                definition=f\"CREATE {'UNIQUE ' if u else ''}INDEX {n} ON public.{t} USING btree ({keys})\"\n                if pred is not None: definition+=\" WHERE \"+pred\n                rows.append((t,n,u,p,True,True,definition,pred))\n            return rows\n        if \"SELECT (SELECT count(*) FROM public.conversations)\" in q: return [(0,0)]\n        raise AssertionError(\"unmapped synthetic query\")\nif PROBE_CASE in (\"strict2\",\"strict3\",\"unknown\",\"multiple\",\"partial\",\"rows\",\"busy\",\"identity\",\"writable\",\"extra\"):\n    rev=\"0003_generation_queue\" if PROBE_CASE==\"strict3\" else \"0002_align_check_names\"\n    drift=\"\" if PROBE_CASE.startswith(\"strict\") else PROBE_CASE\n    result=classify(FakeReader(rev,drift))\n    assert result==rev\nelif PROBE_CASE==\"units\":\n    row=(\"personal_ai_brain_test\",\"personal_ai_app\",\"personal_ai_app\",5433,\"127.0.0.1\",190000,\"1000 ms\",\"3000000us\",\"on\",\"on\",\"repeatable read\",\"public\",\"public\",\"pg_catalog,public\",\"off\",\"personal_ai_app\")\n    assert identity_ok(row)\n    assert identity_ok(row[:6]+(\"1000\",\"3s\")+row[8:])\n    for bad in (\"1001ms\",\"1.0s\",\"1000001us\",\"1s \",\"-1s\",\"1 sec\",\"1s; SELECT 1\",1000,None):\n        assert not identity_ok(row[:6]+(bad,)+row[7:])\n    assert not identity_ok(row[:3]+(5433.0,)+row[4:])\n    assert not identity_ok(row[:8]+(\"off\",)+row[9:])\n    assert not identity_ok(row[:9]+(\"off\",)+row[10:])\n    assert not identity_ok(row[:10]+(\"read committed\",)+row[11:])\n    assert not identity_ok(row[:11]+(\"pg_catalog,public\",)+row[12:])\n    assert not identity_ok(row[:13]+(\"public\",)+row[14:])\n    assert not identity_ok(row[:14]+(\"on\",)+row[15:])\n    assert pin_sql(schema_sql,VERIFIER_SQL)==ALLOWED_SQL\nelif PROBE_CASE==\"unsafe_select\":\n    Reader(None).exec_driver_sql(\"SELECT pg_sleep(1)\")\nelif PROBE_CASE==\"multiple_sql\":\n    Reader(None).exec_driver_sql(REV_SQL+\"; DELETE FROM public.messages\")\nelif PROBE_CASE==\"native\":\n    psycopg.Connection._connect_attempt(conninfo,timeout=5)\nelif PROBE_CASE==\"native_start\":\n    psycopg.generators.connect_start(conninfo)\nelif PROBE_CASE==\"wrong_native\":\n    psycopg.Connection._connect_attempt(make_conninfo(\"\",**{**params,\"port\":\"5432\"}),timeout=5)\nelif PROBE_CASE==\"write\":\n    Reader(None).exec_driver_sql(\"DELETE FROM public.messages\")\nelif PROBE_CASE==\"read_only_command\":\n    from psycopg._connection_base import BaseConnection\n    class Fake:\n        autocommit=False\n        read_only=None\n        isolation_level=None\n        deferrable=None\n        _begin_statement=b\"\"\n        prepare_threshold=5\n        info=type(\"Info\",(),{\"transaction_status\":psycopg.pq.TransactionStatus.IDLE})()\n        _get_tx_start_command=BaseConnection._get_tx_start_command\n    fake=Fake()\n    configure_readonly(fake)\n    assert fake.read_only and fake._get_tx_start_command()==b\"BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY\"\nelif PROBE_CASE==\"guard\":\n    sys.audit(\"subprocess.Popen\",None,None,None,None)\nelif PROBE_CASE==\"init\":\n    assert conninfo_to_dict(conninfo)==params\nelse: raise AssertionError(\"unexpected probe\")\nprint(\"PROBE|PASS\",flush=True)"
keys={"SYSTEMROOT","WINDIR","PATH","TEMP","TMP","LOCALAPPDATA","APPDATA","USERPROFILE","COMSPEC","SYSTEMDRIVE","HOMEDRIVE","HOMEPATH","PROCESSOR_ARCHITECTURE","NUMBER_OF_PROCESSORS","PATHEXT","OS"}
base={k:os.environ[k] for k in os.environ if k.upper() in keys}
url="postgresql+psycopg://personal_ai_app:synthetic%40dummy%25@127.0.0.1:5433/personal_ai_brain_test"
cases=[(name,url,{},0 if name in ("init","strict2","strict3","read_only_command") else 1) for name in ("init","strict2","strict3","read_only_command","unknown","multiple","partial","rows","busy","identity","writable","extra","native","native_start","wrong_native","write","guard")]
cases += [("init",bad,{},1) for bad in (url.replace("127.0.0.1","localhost"),url.replace("5433","5432"),url.replace("personal_ai_brain_test","personal_ai_brain"),url.replace("personal_ai_app","postgres"),url+"?sslmode=require",url.replace("synthetic%40dummy%25",""),url.replace("postgresql+psycopg","postgresql"))]
cases.append(("init",url,{"PGHOST":"example.invalid"},1))
cases.extend((name,url,{},expected) for name,expected in (("units",0),("unsafe_select",1),("multiple_sql",1),("pin_missing",1),("pin_extra",1),("pin_substitute",1),("pin_verifier_substitute",1),("pin_verifier_missing",1),("pin_verifier_extra",1),("hold",1)))
for i,(name,uri,extra,expected) in enumerate(cases):
    env={**base,"TEST_DATABASE_URL":uri,**extra}
    probe=safe_child
    if name=="pin_missing": probe=probe.replace("ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)","ALLOWED_SQL=pin_sql(schema_sql[:-1],VERIFIER_SQL)")
    if name=="pin_extra": probe=probe.replace("ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)","ALLOWED_SQL=pin_sql(schema_sql+('DELETE FROM public.messages',),VERIFIER_SQL)")
    if name=="pin_substitute": probe=probe.replace("ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)","ALLOWED_SQL=pin_sql(schema_sql[:-1]+('SELECT pg_sleep(1)',),VERIFIER_SQL)")
    if name=="pin_verifier_substitute": probe=probe.replace("ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)","ALLOWED_SQL=pin_sql(schema_sql,{**VERIFIER_SQL,'REV_SQL':'SELECT 1'})")
    if name=="pin_verifier_missing": probe=probe.replace("ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)","ALLOWED_SQL=pin_sql(schema_sql,{k:v for k,v in VERIFIER_SQL.items() if k!='REV_SQL'})")
    if name=="pin_verifier_extra": probe=probe.replace("ALLOWED_SQL=pin_sql(schema_sql,VERIFIER_SQL)","ALLOWED_SQL=pin_sql(schema_sql,{**VERIFIER_SQL,'EXTRA':'SELECT 1'})")
    if name=="hold": probe+='\nrequire(False,"public schema resolution review hold")'
    src="PROBE_CASE="+repr(name)+"\n"+probe+"\n"+fake
    proc=subprocess.Popen([sys.executable,"-I","-B","-u","-"],stdin=subprocess.PIPE,stdout=subprocess.PIPE,stderr=subprocess.STDOUT,env=env)
    data,code=watch(proc,child_source(src).encode(),20)
    records=decode_protocol(data)
    passed=b"PROBE|PASS" in data
    print("CASE",i+1,name,code,[(k,v if k!="IDENTITY" else "synthetic validated") for k,v in records],flush=True)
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
Wrapper static parse [System.Management.Automation.Language.Parser]::ParseInput($wrapped,[ref]$tokens,[ref]$errors) and SHA256 UTF8Encoding(false) LF-normalized. No execution.
