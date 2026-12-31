# Chat 6 / Node 1 / Day 6 — M4-S2/S3 manual offline HTTP verification procedure

**31 December 2026 IST — PREPARED FOR CHATGPT REVIEW ONLY. DO NOT EXECUTE UNTIL AYUSH APPROVES THE REVIEWED EXACT RUNNER.** Preparation only, never source correction or runtime acceptance. No new test result claimed.

## 1. Authority and verified checkpoint

[Approved preparation instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/73937cc2ed564f06b21e6229d8c7c7704e4907e6/03_IMPLEMENTATION/prompts/Chat6_Node1_Instruction_M4S2S3_ManualOfflineHTTPVerificationPreparation.md), [partial source report / exact 30 SHA256](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/cdf5120cf9abec026312db63ed02e3943e5b5131/03_IMPLEMENTATION/implementation_reports/Chat5_Node1_M4S2S3_ConsolidatedBackendImplementation_Report.md), [investigation](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/7d903f2cb66cb5364c30d1e22e28164d1c2651b9/05_DEBUGGING/investigations/Chat6_Node1_M4S2S3_OfflineVerificationBlocker_Investigation_Report.md), [manual comparison status](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/57a0becef3e2bca1693396288601a85b664b1ff2/00_PROJECT_CONTROL/CURRENT_STATUS.md), [original design authority](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/7c174c2713bbc72eab1c19464e684a282987fb80/03_IMPLEMENTATION/prompts/Chat5_Node1_Instruction_M4S2S3_ConsolidatedBackendImplementation.md), current PROJECT_STATE/CURRENT_STATUS and General Project Setup.

Managed preflight and postflight rechecked source root C:/Users/ayush/Desktop/personal_ai_second_engineering_brain, correct origin, main, HEAD/origin/main/live GitHub main `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`; F4 tree comparison to `a9d14ebf6d14a03983248556e3799922997c305f` exit 0; exact 23 modified tracked + seven untracked paths and all 30 SHA256 matched stopped report, staged diff empty, tracked and cached whitespace checks exit 0. Existing backend venv preserved, no source, test, dependency, DB or provider change. Only this procedure published in records.

Historical verified investigation: 111 + 51 = 162 completed offline non-HTTP nodes (0 failed/skipped, one existing Starlette/httpx import warning). Managed standalone guarded socketpair blocked at socket.accept. Ayush's separate authorized normal PowerShell diagnostic C passed (guard markers and endpoint roundtrip, watchdog exit 0 / 0.62s, as recorded/reviewed in CURRENT_STATUS). Environment-dependent difference is VERIFIED; exact underlying cause UNKNOWN. The earlier two failing assertions are UNKNOWN; no source defect inferred. No rerun of that standalone socketpair as separate step; next diagnostic is synthetic TestClient with explicit lifespan.

## 2. Complete prior-selection reconciliation

The stopped report selected 28 file/node selectors, including the mixed database-foundation file, health/dev whole files, and specific safe nodes. Based on their actual current definitions and prior completed counts, the original intended inventory is 162 non-HTTP + **48 remaining HTTP** = 210 expected distinct tests. The 48 is a statically derived expected expansion, NOT execution/collection evidence. Runtime collection is restricted to explicit function selectors, validates exact per-selector expansions and rejects any DB fixture. No previous intended HTTP node excluded; no extra new project test. Previous broad selectors for the health/dev files and mixed DB foundation expanded explicitly.

| Prior completed inventory | Count | Evidence |
|---|---:|---|
| test_f4_constraint_alignment.py + test_generation_schema.py | 95 | Previous batch A; fake migration/catalog/SQL only |
| test_generation_runtime_offline.py | 16 | Previous batch A; fake managers/threads |
| test_db_foundation.py (5 non-HTTP tests) | 5 | Previous batch B; only lazy-health TestClient node remains |
| test_config.py | 16 | Previous batch B |
| test_groq_adapter.py | 21 | Previous batch B; mock SDK |
| test_prompts_service.py | 4 | Previous batch B; fake model |
| test_chat.py::test_openapi_async_contract | 1 | Previous batch B; schema construction no request |
| test_s5_corrections.py::test_config_parse_traceback_does_not_echo_invalid_value (2), test_configurable_model_id_still_accepted (1), test_groq_constructor_failure_has_safe_configuration_error (1) | 4 | Previous batch B |
| **Total** | **162** | Completed previously; not rerun here |

| Batch | Remaining HTTP purpose | Expected expanded | Child deadline |
|---|---|---:|---:|
| 1 | health/lazy DB | 2 | 45s |
| 2 | development route | 6 | 45s |
| 3 | chat validation and uncertainty | 15 | 60s |
| 4 | retry validation | 2 | 45s |
| 5 | S5 safe faults | 11 | 60s |
| 6 | conversation routes | 12 | 60s |
| | **Total** | **48** | |

Exact selectors and expansions (all correspond to existing source):

**Batch 1: health/lazy DB**
- `tests/test_db_foundation.py::test_health_works_without_database_url_and_with_database_url_lazily` — 1
- `tests/test_health.py::test_health_endpoint_returns_ok` — 1

**Batch 2: development route**
- `tests/test_dev_route.py::test_dev_route_disabled_outside_development` — 4
- `tests/test_dev_route.py::test_dev_route_enabled_in_development_returns_response` — 1
- `tests/test_dev_route.py::test_dev_route_maps_model_error_safely` — 1

**Batch 3: chat validation and uncertainty**
- `tests/test_chat.py::test_chat_route_is_available_without_configured_database` — 2
- `tests/test_chat.py::test_invalid_chat_is_rejected_before_database_or_model_access` — 8
- `tests/test_chat.py::test_missing_fields` — 3
- `tests/test_chat.py::test_commit_uncertainty_is_safe_offline` — 2

**Batch 4: retry validation**
- `tests/test_chat_retry.py::test_retry_route_validates_uuid_and_is_safe_without_database` — 2

**Batch 5: S5 safe faults**
- `tests/test_s5_corrections.py::test_unsupported_database_driver_is_rejected_before_engine_creation` — 4
- `tests/test_s5_corrections.py::test_missing_supported_driver_is_safe_and_lazy` — 1
- `tests/test_s5_corrections.py::test_development_validation_does_not_echo_rejected_input` — 3
- `tests/test_s5_corrections.py::test_dev_unexpected_generation_error_preserves_safe_error_shape` — 3

**Batch 6: conversation routes**
- `tests/test_conversations.py::test_invalid_request_is_safe_before_database_access` — 5
- `tests/test_conversations.py::test_create_validation_and_missing_database` — 1
- `tests/test_conversations.py::test_database_error_does_not_expose_details` — 1
- `tests/test_conversations.py::test_unexpected_database_error_is_safe` — 1
- `tests/test_conversations.py::test_invalid_database_url_returns_safe_503` — 3
- `tests/test_conversations.py::test_database_pool_timeout_returns_safe_503` — 1

### Fixture/import and offline safety inspection

- Inspected test_db_foundation, health, dev route, chat, retry, S5 corrections, conversation tests, conftest, app.application, db.session. Existing conftest has **no autouse fixture**; isolated_database reads explicit TEST_DATABASE_URL or .env and creates actual PostgreSQL engine, so it and transitive chat_database/retry_database dependencies are excluded. No generic file or suite collection. Test modules may define DB-dependent tests, but their fixture bodies won't execute; explicit selection and runtime fixture/collection gate defend this. Actual PostgreSQL migrations and regression, even isolated, excluded; all unselected cases remain unexecuted.
- Batch 1 health: explicit synthetic settings; lazy-health engine mock; TestClient used without context, so no production lifespan, route independent from DB/provider. Batch 2 dev route: non-dev route absent, dev service is fake response/error; ordinary TestClient without context. Batch 3 and 4: app_with_fake uses explicit settings, ModelService(fake) and StepWorkers; permitted context-managed test-only fake lifespan, missing DB URL, mocked CommitUnconfirmed for uncertainty. Batch 5: driver rejection/engine mock, fake model and StepWorkers, malformed/dev validation; unexpected factory/SDK failure explicitly mocked or fake invocation, non-context TestClient for that test. Batch 6: injected StepWorkers and fake service; malformed input or unconfigured DB, engine failure mocks, invalid URL parse/driver rejection; pool-timeout case uses synthetic localhost DSN to construct a lazy engine but Session.execute is mocked before checkout. No actual DB connection is needed. Global guard denies any attempted native connect; a caught guard exception still fails the runner. URLs and credentials in tests are synthetic; runner output redacts URI/DSN and key-shaped strings including parameterized pytest node IDs. 
- app.application factory is import-safe with explicit settings; app.main import denied. GenerationWorkers.start denied (actual production cohort must not start). Assertion/fixture-only fake lifespan remains allowed. No live server or browser, no actual app config load; no network transport. No project imports at stage 1. Stage 1 verifies Starlette's in-process _TestClientTransport (read-only installed source confirms module), synthetic route response, startup and shutdown markers, no project imports, and no denied guard action. 
- Guard design carries diagnostic C exact Python Windows AF_INET SOCK_STREAM ephemeral self-pair only, with thread-local ownership, audit verifies one listener bound to 127.0.0.1 port 0, one connection to that freshly captured listener endpoint, and exact returned connected socket pair. No arbitrary loopback, fixed port, DNS, connect_ex or external HTTP; `psycopg.connect`/Connection.connect/AsyncConnection.connect, real httpx transports, Groq constructor, dotenv lookups/loading and .env audit open denied. Guard self-check invokes denial functions/policy directly, not real connection or actual file open; clear only expected self-check count, any subsequent violation fails child even if application catches it. Each project child also blocks production worker start before collection. Tests can replace guard-protected factories with their own already-inspected mocks; no real connectivity substitution. Child receives process-local credential/model/DB/proxy environment stripping by key names, no displayed values; isolated interpreter -I, bytecode/cache/plugin autoload disabled, explicit verified backend path only when project tests start.

## 3. Procedure conditions and expected output

**Pending review, not currently authorized for execution.** After ChatGPT independently reviews the exact code and Ayush explicitly approves it, use ordinary VS Code PowerShell (not Codex managed process), current directory exactly `C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend`. Existing venv must be present. Do not edit any 30 files or stage/commit, launch old/new app, run DB/migration, create new DB, access credentials or install dependencies; no actual PostgreSQL or provider call required. No user must change firewall, OS security or sandbox. If any precondition differs, STOP. User copy/pastes the whole single block below as one procedure only after review, shares sanitized console output (no private environment values). No remote Git network call in manual runner; Codex verified live remote pre/post preparation. Manual verifies local cached origin/main and exact local files only.

Expected:
1. PREFLIGHT PASS (30/30 SHA256, 23+7 paths, empty staged diff, whitespace).
2. Guard self-check pass; stage 1 paired socket markers, synthetic response verified, clean context exit; watchdog exit 0. Any unexpected error/nonzero/timeout prevents every stage 2 child.
3. Six independent child batches stage 2, each exact collection count, verbose node IDs (URL-like IDs redacted), pytest summary, BATCH EVIDENCE, watchdog code 0, elapsed wall time. Fail fast with -x and no skipped/xfail accepted. Partial results are not treated as completed batches. A caught guard violation still blocks later work.
4. POSTFLIGHT PASS even if a child failed; otherwise STOP with integrity failure. On all successful nodes expected `MANUAL OFFLINE HTTP VERIFICATION PASS: 48/48 project nodes; stage 1 and checkpoint checks passed`. Expected total 210 distinct offline nodes across previous and future execution only if all 48 actually pass, not a present claim. 
5. Failure output: explicit first current batch, node/assertion/guard or faulthandler short stack, watchdog nonzero/timeout, completed whole successful batch count, unexecuted following batches, postflight and STOP (not complete). On timeout only exact owned child is killed and reaped; parent collects output. Child traceback timer 15s minimal and deadline-10s for each batch. User should not repeat, change guards or repair tests; report evidence to ChatGPT and stop. Full successful HTTP verification still does not authorize M4 acceptance or PG runtime.

## 4. Single consolidated PowerShell paste (REVIEW ONLY)

```powershell
@'
import os, sys, subprocess, time, pathlib, hashlib, re, traceback
ROOT = pathlib.Path(r"C:\Users\ayush\Desktop\personal_ai_second_engineering_brain")
BACKEND = ROOT / "backend"
HEAD = "59360390e4dcdbe8559b9c7afa7fb4d52cf3be88"
F4 = "a9d14ebf6d14a03983248556e3799922997c305f"
ORIGIN = "https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain.git"
EXPECTED_HASHES = dict([
  [
    "backend/.env.example",
    "adba59d24d9e950487da85e682865cb0fa9b7ca4e7bbdefbfe9e26f64ce68c13"
  ],
  [
    "backend/alembic/versions/0003_generation_queue.py",
    "bb901c51093e01b4445330ea39b24c14c5c108dbed300700bc3ed0271e781a81"
  ],
  [
    "backend/app/api/chat_routes.py",
    "1e827c2159b00d0ad1ec1bba81417e9f234ac609477fc76f5c331f5fcd91fa7c"
  ],
  [
    "backend/app/api/conversation_errors.py",
    "9cec47bd91b5645785377cf5af8092391b37c33b7622672135c5e2dda66d8611"
  ],
  [
    "backend/app/application.py",
    "272008fb789f05e1454fffb475d28c168cf241eb9ca6690944dc3a8d44c06f37"
  ],
  [
    "backend/app/db/models.py",
    "7a401eeac2763d4d7591716fdb6ff89f5ccd3c017a8fa210bf8b9eac8e908795"
  ],
  [
    "backend/app/db/session.py",
    "fd980be5de70cdde592f159a390bdd4bd5779f9ef395adf213f94276a5059528"
  ],
  [
    "backend/app/main.py",
    "03ad5e069ec644b11b5f50750b3266ec22b245e2cadcf1c58aa562064cf28f2f"
  ],
  [
    "backend/app/repositories/chat.py",
    "1ec3a768299a7cd1677e3c86c20504b2a7e1ee5305dca54b2142f879452b90c1"
  ],
  [
    "backend/app/repositories/conversations.py",
    "05eac98096582821fee2ca0948413b03e2ed1effd040164b6107be8fd979fbd1"
  ],
  [
    "backend/app/schemas/chat.py",
    "54a4d916c8bd66349599d76b2773ad2f057392bdfab2daa003ae793f4364e464"
  ],
  [
    "backend/app/schemas/conversations.py",
    "17e9cbf49c577f1ded5dc2340798b2cac487b2765f204435088212632cfdb297"
  ],
  [
    "backend/app/services/chat.py",
    "07ed701a3a596c8685f3847df57a42e35aebb574ec4f47fe52a1a02b601401ae"
  ],
  [
    "backend/app/services/conversations.py",
    "fe2a7e71b7c7cf731c6ddf4460258b2193eb5cec5f527f545d79dd91b8053f4e"
  ],
  [
    "backend/app/services/generation_queue.py",
    "904d2910376831d22ba2a36dbe99a04e299b9aa4dce8f07cdc69a9bf936b00e8"
  ],
  [
    "backend/app/services/generation_state.py",
    "546dc6657638e2d5fd24aec36d01d011a1ab107feb7f1686cfe0c2c396653a24"
  ],
  [
    "backend/app/services/generation_workers.py",
    "569b02c8ce23fabf7cfa6c9ecf0dda5ec3e69e1a13ebd710ac3e3703bf8bd8de"
  ],
  [
    "backend/tests/schema_guard.py",
    "65fb2c0eee7f2e490c7662724ee48f2d08400d65909777998b77970a48cdfec3"
  ],
  [
    "backend/tests/test_chat_retry.py",
    "a93f5fc6ffa8e9faa6b28db26c4905200e60ce3e72b8355c3da3251a12a7986b"
  ],
  [
    "backend/tests/test_chat.py",
    "e6e028e94618c124877b4b9db4980916b0b8608cb38b48ee9f637792ad513b31"
  ],
  [
    "backend/tests/test_config.py",
    "897ca7d468a27c5d596dab512063e52e6872beec580b517b9606dcb35f4f03d1"
  ],
  [
    "backend/tests/test_conversations.py",
    "8ec276cf40861fef3601bfd21d05ae127c387a12f9b851750504aaab8fb04a10"
  ],
  [
    "backend/tests/test_db_foundation.py",
    "5bf85ce25c404499fb9e86906a0580833cee8474ff61654d4457ab6c4b501ef5"
  ],
  [
    "backend/tests/test_dev_route.py",
    "1b404170b8da8bf237ac20aec1ddc75b7568e823685e3856ee0106cd5a393ae6"
  ],
  [
    "backend/tests/test_f4_constraint_alignment.py",
    "7497f030d8fd00819cd907a567b9d22dfca9509986d777181c3710afc2fcc708"
  ],
  [
    "backend/tests/test_generation_runtime_offline.py",
    "4783e6683d09b26ba49cfdb7162c7f16bb987f1a94411c447219358ad76d432c"
  ],
  [
    "backend/tests/test_generation_schema.py",
    "a8a06e5233af958ce80e215b941647d3f3c8832446a6ca268e5d20d9d84020f9"
  ],
  [
    "backend/tests/test_health.py",
    "90617b4649e13015cfb58dcd2204d6d17ae87126b6aef83c017d21b8ce1793a6"
  ],
  [
    "backend/tests/test_s5_corrections.py",
    "5ef509abd932fdba512d3e00239fe36c5389fc531c5aa9938ac5ff58027402b2"
  ],
  [
    "README.md",
    "310ce3261ead8333c06a18b1439abf2fc6f96b5ec82c1549be29dbc82787d667"
  ]
])
EXPECTED_STATUS = sorted([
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
  "?? backend/tests/test_generation_runtime_offline.py",
  "?? backend/tests/test_generation_schema.py"
])
BATCHES = [
  [
    "health/lazy DB",
    45,
    [
      [
        "tests/test_db_foundation.py::test_health_works_without_database_url_and_with_database_url_lazily",
        1
      ],
      [
        "tests/test_health.py::test_health_endpoint_returns_ok",
        1
      ]
    ]
  ],
  [
    "development route",
    45,
    [
      [
        "tests/test_dev_route.py::test_dev_route_disabled_outside_development",
        4
      ],
      [
        "tests/test_dev_route.py::test_dev_route_enabled_in_development_returns_response",
        1
      ],
      [
        "tests/test_dev_route.py::test_dev_route_maps_model_error_safely",
        1
      ]
    ]
  ],
  [
    "chat validation and uncertainty",
    60,
    [
      [
        "tests/test_chat.py::test_chat_route_is_available_without_configured_database",
        2
      ],
      [
        "tests/test_chat.py::test_invalid_chat_is_rejected_before_database_or_model_access",
        8
      ],
      [
        "tests/test_chat.py::test_missing_fields",
        3
      ],
      [
        "tests/test_chat.py::test_commit_uncertainty_is_safe_offline",
        2
      ]
    ]
  ],
  [
    "retry validation",
    45,
    [
      [
        "tests/test_chat_retry.py::test_retry_route_validates_uuid_and_is_safe_without_database",
        2
      ]
    ]
  ],
  [
    "S5 safe faults",
    60,
    [
      [
        "tests/test_s5_corrections.py::test_unsupported_database_driver_is_rejected_before_engine_creation",
        4
      ],
      [
        "tests/test_s5_corrections.py::test_missing_supported_driver_is_safe_and_lazy",
        1
      ],
      [
        "tests/test_s5_corrections.py::test_development_validation_does_not_echo_rejected_input",
        3
      ],
      [
        "tests/test_s5_corrections.py::test_dev_unexpected_generation_error_preserves_safe_error_shape",
        3
      ]
    ]
  ],
  [
    "conversation routes",
    60,
    [
      [
        "tests/test_conversations.py::test_invalid_request_is_safe_before_database_access",
        5
      ],
      [
        "tests/test_conversations.py::test_create_validation_and_missing_database",
        1
      ],
      [
        "tests/test_conversations.py::test_database_error_does_not_expose_details",
        1
      ],
      [
        "tests/test_conversations.py::test_unexpected_database_error_is_safe",
        1
      ],
      [
        "tests/test_conversations.py::test_invalid_database_url_returns_safe_503",
        3
      ],
      [
        "tests/test_conversations.py::test_database_pool_timeout_returns_safe_503",
        1
      ]
    ]
  ]
]
GUARD = r'''import os, sys, socket, threading, faulthandler, importlib.abc
# Immutable child-only isolation. Environment values are never displayed.
for key in tuple(os.environ):
    upper = key.upper()
    if (upper.startswith(("PG", "POSTGRES_", "DB_", "SQLALCHEMY_", "GROQ_", "OPENAI_", "ANTHROPIC_", "GEMINI_", "DATABASE_", "TEST_DATABASE_", "MODEL_"))
        or upper in {"APP_NAME", "APP_ENV", "HTTP_PROXY", "HTTPS_PROXY", "ALL_PROXY", "NO_PROXY",
                     "PYTEST_ADDOPTS", "PYTEST_PLUGINS", "GOOGLE_API_KEY", "API_KEY"}):
        os.environ.pop(key, None)
os.environ["PYTEST_DISABLE_PLUGIN_AUTOLOAD"] = "1"
sys.dont_write_bytecode = True
violations = []
def forbidden(*args, **kwargs):
    violations.append("OFFLINE GUARD: prohibited operation")
    raise AssertionError("OFFLINE GUARD: prohibited operation")
local = threading.local()
original_pair = socket.socketpair
original_connect = socket.socket.connect
def audit(event, args):
    state = getattr(local, "pair", None)
    if event == "socket.bind":
        sock, address = args
        if state is None or state["listener"] is not None or address != ("127.0.0.1", 0) or sock.family != socket.AF_INET or sock.type != socket.SOCK_STREAM:
            forbidden()
        state["listener"] = sock
        print("GUARD: internal pair ephemeral loopback bind only", flush=True)
    elif event == "socket.connect":
        sock, address = args
        if state is None or state["listener"] is None or state["client"] is not None or sock is state["listener"] or sock.family != socket.AF_INET or sock.type != socket.SOCK_STREAM or address != state["listener"].getsockname() or address[0] != "127.0.0.1" or address[1] == 0:
            forbidden()
        state["client"] = sock
        print("GUARD: exact freshly bound pair listener connect only", flush=True)
    elif event in ("socket.getaddrinfo", "socket.gethostbyname", "socket.gethostbyaddr", "socket.getnameinfo"):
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
            a.close()
            b.close()
            raise
        print("GUARD: returned socket endpoints verified paired", flush=True)
        return a, b
    finally:
        local.pair = None
socket.socketpair = internal_pair
def checked_connect(sock, address):
    if getattr(local, "pair", None) is None:
        forbidden()
    return original_connect(sock, address)
socket.socket.connect = checked_connect
socket.socket.connect_ex = socket.create_connection = forbidden
import dotenv, dotenv.main, psycopg, httpx, groq
dotenv.load_dotenv = dotenv.dotenv_values = dotenv.find_dotenv = forbidden
dotenv.main.load_dotenv = dotenv.main.dotenv_values = dotenv.main.find_dotenv = forbidden
psycopg.connect = psycopg.Connection.connect = psycopg.AsyncConnection.connect = forbidden
httpx.HTTPTransport.handle_request = httpx.AsyncHTTPTransport.handle_async_request = forbidden
groq.Groq = forbidden
class DenyProductionMain(importlib.abc.MetaPathFinder):
    def find_spec(self, fullname, path=None, target=None):
        if fullname == "app.main":
            forbidden()
sys.meta_path.insert(0, DenyProductionMain())
def selfcheck():
    # Invoke policy/blocked wrappers directly, not actual connections or file reads.
    probes = (
        lambda: checked_connect(None, ("127.0.0.1", 1)),
        lambda: audit("socket.bind", (None, ("127.0.0.1", 0))),
        lambda: audit("socket.getaddrinfo", ()),
        lambda: audit("open", (".env", "r", 0)),
        lambda: dotenv.load_dotenv(),
        lambda: psycopg.connect(),
        lambda: psycopg.AsyncConnection.connect(),
        lambda: httpx.HTTPTransport.handle_request(None, None),
        lambda: httpx.AsyncHTTPTransport.handle_async_request(None, None),
        lambda: groq.Groq(),
    )
    for probe in probes:
        before = len(violations)
        try:
            probe()
        except AssertionError as exc:
            assert str(exc) == "OFFLINE GUARD: prohibited operation" and len(violations) == before + 1
        else:
            raise AssertionError("OFFLINE GUARD SELF-CHECK FAILED")
    assert len(violations) == len(probes)
    violations.clear()  # Only deliberately denied self-check probes, before tests.
    print("GUARD SELF-CHECK PASS", flush=True)
selfcheck()
'''
MINIMAL = r'''from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.testclient import TestClient
events = []
@asynccontextmanager
async def lifespan(app):
    events.append("startup")
    try:
        yield
    finally:
        events.append("shutdown")
app = FastAPI(lifespan=lifespan)
@app.get("/synthetic")
def synthetic():
    return {"status": "synthetic-ok"}
print("STAGE 1: before synthetic TestClient context", flush=True)
with TestClient(app) as client:
    assert type(client._transport).__module__ == "starlette.testclient"
    response = client.get("/synthetic")
    assert response.status_code == 200 and response.json() == {"status": "synthetic-ok"}
    print("STAGE 1: synthetic response verified", flush=True)
assert events == ["startup", "shutdown"]
assert not violations and not any(n == "app" or n.startswith("app.") for n in sys.modules)
print("STAGE 1 PASS: clean context exit; no project imports", flush=True)
'''
PYTEST_CODE = r'''# Explicitly expose only the current verified backend path under -I.
sys.path.insert(0, os.getcwd())
from app.services.generation_workers import GenerationWorkers
GenerationWorkers.start = forbidden  # Production cohort may never start in this diagnostic.
import pytest
from collections import Counter
class OfflineSelection:
    def __init__(self):
        self.passed = 0
        self.bad = 0
    @pytest.hookimpl(trylast=True)
    def pytest_collection_modifyitems(self, items):
        counts = Counter()
        for item in items:
            if set(item.fixturenames) & {"isolated_database", "chat_database", "retry_database"}:
                raise pytest.UsageError("OFFLINE GUARD: DB fixture selected")
            # Base node selector excludes param suffix (including synthetic URLs).
            counts[item.nodeid.split("[", 1)[0]] += 1
        if counts != Counter(dict(EXPECTED)):
            raise pytest.UsageError("OFFLINE GUARD: unexpected collected nodes/counts")
        print("COLLECTION CHECK PASS:", sum(counts.values()), flush=True)
    def pytest_runtest_logreport(self, report):
        if report.when == "call" and report.passed and not getattr(report, "wasxfail", False):
            self.passed += 1
        if report.failed or report.skipped or getattr(report, "wasxfail", False):
            self.bad += 1
    @pytest.hookimpl(trylast=True)
    def pytest_runtest_teardown(self, item, nextitem):
        if violations:
            pytest.fail("OFFLINE GUARD: prohibited operation attempted", pytrace=False)
selection = OfflineSelection()
code = pytest.main(["-vv", "-x", "--tb=short", "-p", "no:cacheprovider",
                    *[name for name, count in EXPECTED]], plugins=[selection])
print("BATCH EVIDENCE: confirmed call passes", selection.passed, "failed/skipped/xfail reports", selection.bad, "guard violations", len(violations), flush=True)
if code or violations or selection.bad or selection.passed != sum(n for _, n in EXPECTED):
    raise SystemExit(int(code) or 1)
'''
sys.dont_write_bytecode = True
os.environ["GIT_OPTIONAL_LOCKS"] = "0"
def sanitize(value):
    # All inputs are synthetic; additionally redact URL/DSN and token-like strings in output.
    value = re.sub(r"""(?i)\b[a-z][a-z0-9+.-]*://[^\s\]\)'"<>]+""", "<redacted-url>", value)
    value = re.sub(r"(?i)\b(?:gsk_[a-z0-9_-]+|sk-[a-z0-9_-]+|synthetic-test-key|synthetic-key)\b", "<redacted-key>", value)
    return value
def git(*args):
    # No fetch, remote request, index write or working-tree edit.
    r = subprocess.run(["git", "-C", str(ROOT), *args], stdout=subprocess.PIPE,
                       stderr=subprocess.PIPE, timeout=15)
    if r.returncode:
        print("GIT CHECK FAILED:", " ".join(args), "exit", r.returncode, flush=True)
        print(sanitize((r.stdout + r.stderr).decode("utf-8", "replace")), flush=True)
        raise RuntimeError("Git checkpoint check failed")
    return r.stdout.decode("utf-8", "strict").strip("\r\n")
def require(condition, reason):
    if not condition:
        raise RuntimeError(reason)
def checkpoint(label):
    require(pathlib.Path.cwd().resolve() == BACKEND.resolve(), "Not running from expected backend")
    require(pathlib.Path(sys.executable).resolve() == (BACKEND / ".venv" / "Scripts" / "python.exe").resolve(),
            "Wrong Python interpreter")
    require(pathlib.Path(git("rev-parse", "--show-toplevel")).resolve() == ROOT.resolve(), "Wrong source root")
    require(git("remote", "get-url", "origin") == ORIGIN, "Origin mismatch")
    require(git("branch", "--show-current") == "main", "Branch mismatch")
    require(git("rev-parse", "HEAD") == HEAD and git("rev-parse", "origin/main") == HEAD, "HEAD/origin-main mismatch")
    git("diff", "--quiet", F4, "HEAD")
    actual_status = sorted(git("status", "--porcelain=v1", "--untracked-files=all").splitlines())
    require(actual_status == EXPECTED_STATUS, "Working status drift (expected 23 modified + 7 untracked)")
    require(not git("diff", "--cached", "--name-only"), "Staged changes detected")
    for path, expected in EXPECTED_HASHES.items():
        p = ROOT / path
        require(p.is_file(), "Missing expected path: " + path)
        require(hashlib.sha256(p.read_bytes()).hexdigest() == expected, "SHA256 mismatch: " + path)
    git("diff", "--check")
    git("diff", "--cached", "--check")
    print(label + " PASS: main/HEAD/origin-main/F4, 23 modified + 7 untracked, 30/30 SHA256, staged empty, whitespace checks", flush=True)
def run_child(label, body, timeout, trace_after):
    child = "import faulthandler\nfaulthandler.dump_traceback_later(" + str(trace_after) + ", repeat=False)\n" + GUARD + "\n" + body
    print("START", label, "timeout_seconds", timeout, flush=True)
    start = time.monotonic()
    proc = subprocess.Popen([sys.executable, "-I", "-B", "-u", "-c", child],
                            stdout=subprocess.PIPE, stderr=subprocess.STDOUT, cwd=str(BACKEND))
    expired = False
    try:
        output, _ = proc.communicate(timeout=timeout)
    except subprocess.TimeoutExpired:
        expired = True
        proc.kill()  # owned child only
        output, _ = proc.communicate()
    except BaseException:
        proc.kill()
        proc.communicate()
        raise
    print(sanitize(output.decode("utf-8", "replace")), end="", flush=True)
    elapsed = round(time.monotonic() - start, 2)
    if expired:
        print("WATCHDOG TIMEOUT:", label, "owned child killed and reaped; elapsed_seconds", elapsed, flush=True)
        return False
    print("WATCHDOG EXIT:", label, "code", proc.returncode, "elapsed_seconds", elapsed, flush=True)
    return proc.returncode == 0
ok = False
completed = 0
next_index = 0
stage1_passed = False
try:
    checkpoint("PREFLIGHT")
    # Stage 1: no project import. Stage 2 is not started unless this child exits 0.
    stage1_passed = run_child("STAGE 1 synthetic TestClient", MINIMAL, 25, 15)
    if not stage1_passed:
        raise RuntimeError("Stage 1 failed; all 48 project HTTP tests unexecuted")
    for index, (label, timeout, selectors) in enumerate(BATCHES):
        next_index = index + 1  # following groups not executed if this batch fails/interrupted
        count = sum(n for _, n in selectors)
        print("STAGE 2 BATCH", index + 1, label, "expected_expanded", count, flush=True)
        body = "EXPECTED = " + repr(selectors) + "\n" + PYTEST_CODE
        try:
            batch_ok = run_child("BATCH " + str(index + 1) + " " + label, body, timeout, timeout-10)
        except BaseException:
            print("STOP: interrupted or unstarted current batch", index+1, flush=True)
            raise
        if not batch_ok:
            next_index = index + 1
            print("STOP: failed/partial batch", index+1, "see named pytest results; do not count unfinished cases", flush=True)
            raise RuntimeError("Stage 2 batch failed")
        completed += count
        next_index = index + 1
        print("COMPLETED BATCH", index+1, "confirmed cases", count, flush=True)
    ok = True
except BaseException as exc:
    print("STOP:", type(exc).__name__, sanitize(str(exc)), flush=True)
finally:
    try:
        checkpoint("POSTFLIGHT")
    except BaseException as exc:
        ok = False
        print("POSTFLIGHT STOP:", type(exc).__name__, sanitize(str(exc)), flush=True)
    print("Completed whole successful HTTP batches:", completed, "of 48", flush=True)
    remainder = BATCHES[next_index:] if stage1_passed else BATCHES
    for label, timeout, selectors in remainder:
        print("UNEXECUTED BATCH:", label, "expected nodes", sum(n for _, n in selectors), flush=True)
    if ok:
        print("MANUAL OFFLINE HTTP VERIFICATION PASS: 48/48 project nodes; stage 1 and checkpoint checks passed", flush=True)
    else:
        print("MANUAL OFFLINE HTTP VERIFICATION STOP: NOT a completed pass", flush=True)
raise SystemExit(0 if ok else 1)

'@ | .\.venv\Scripts\python.exe -I -B -
```

## 5. Actual verification of preparation and STOP gate

**VERIFIED static only:** read-only inspection of selected fixtures/imports and installed TestClient transport; parsed runner via existing Python ast.parse (not evaluated), literal-extracted child bodies, parsed minimal child and each of six project variants, asserted 30 expected paths and 48 count with no repeated selectors. Initial static checker itself failed on literal_eval of the sorted status expression; corrected checker only. Final AST check exit 0: `STATIC AST PASS: parent, synthetic child, six project child variants; 30 paths and 48 intended cases; no code executed`. No actual runner, socketpair or TestClient diagnostic, pytest, collection or test execution in this preparation. Thus semantic runtime/collection behavior is UNKNOWN until approved user run. The chosen isolated interpreter flag and strict guard/postflight checks may expose new harness issues; they are intended to fail closed, not to imply successful execution. Output URL redaction preserves node base and pytest evidence while withholding literal DSNs. Existing original two failed assertions remain unidentified. 
Postflight exact 30/30 hashes, status 23 modified/7 untracked, HEAD/origin/main/live main, F4 tree, staged empty, diff/cached whitespace all matched. No source/test file edits, no database/provider, real server, migrations, dependency changes, source commits/pushes, PR, deployment. No additional reports/files.

**STOP for ChatGPT review and Ayush's approval of the exact manual procedure.** If manual result fails, separate evidence review and corrective authorization. M4-S1/S2/S3 remain open; original coverage/docs and real migration/integration still gated. Recommended ChatGPT High for review; Codex Medium for bounded verification preparation or High for later complex reviewed fixes.
