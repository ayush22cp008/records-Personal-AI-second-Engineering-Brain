# Chat 9, Node 1 — Render runtime dependency separation

**Status:** Dependency split and Windows verification passed. Paused for review. The actual Linux Render install and audit are staging checks.

[Approved instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/25f6d3be301bfd7de75e7383e4468b15c59a3394/03_IMPLEMENTATION/prompts/Chat9_Node1_Instruction_RenderRuntimeDependencySeparation.md) · [Protected-hosting source inventory](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/07db51c9d3f8b026147ad99c058a86bd7ef17662/03_IMPLEMENTATION/implementation_reports/Chat9_Node1_ImplementationReport_ProtectedHostingSourceReadiness.md)

## Dependency and source checkpoint

- `backend/requirements.txt` remains the sole Render install manifest. It retains FastAPI, Uvicorn, dotenv, Groq, HTTPX, SQLAlchemy, Alembic and psycopg at their existing constraints. HTTPX is the Groq runtime HTTP transport. `backend/requirements-test.txt` includes the runtime manifest and adds `pytest>=9.0.3,<10.0`. The resolved pytest `9.2.0` is above the patched floor. [pytest advisory](https://github.com/advisories/GHSA-6w46-j5rx-g56g)
- Intended Render staging runtime is CPython **3.11.18 on Linux x86_64**, selected with `PYTHON_VERSION=3.11.18` to stay on the locally verified 3.11 minor with a security-patched release. Windows verification used existing CPython **3.11.7**, pip **23.2.1**, AMD64 (`Windows-10-10.0.26300-SP0`). [Render version configuration](https://render.com/docs/python-version) · [CPython 3.11.18](https://www.python.org/downloads/release/python-31118/)
- Local HEAD, tracking main and live source main matched `548df74de7ebd97c18eedc89cf8b94963d0d0b29` at preflight. The index was empty and all 12 reviewed fingerprints matched. Postflight confirmed the 11 non-README hosted paths byte-for-byte, the intended README setup overlap, unchanged frontend dependency files, clean whitespace and an empty index. The six operational files and ignored environment file were preserved.

| Path | Status | SHA-256 |
|---|---|---|
| `README.md` | `M` | `28E2B10D5A03091F054C9969BA3228293BB01D914E3008363B7F154538B8336F` |
| `backend/requirements.txt` | `M` | `FCDE07ED476EAFDA78C867D9611C81B536828FE484B383D18550B9E723BE57C2` |
| `backend/requirements-test.txt` | `??` | `C3CAEB17FEE45CDF421B45A6127922EB8D2D6DD735846C5DDA10C792FDE74E86` |

## Windows verification

Created separate fresh runtime and test venvs with `python -m venv` outside the checkout. Ran these commands from `backend/` using the respective venv interpreter and PyPI with local pip configuration disabled.

| Environment | Exact install and result |
|---|---|
| Runtime | `python -E -B -m pip install --disable-pip-version-check --no-cache-dir -r requirements.txt` exited 0. `pip check` found no broken requirements. pytest and its test-only packages were absent. |
| Test | `python -E -B -m pip install --disable-pip-version-check --no-cache-dir -r requirements-test.txt` exited 0. `pip check` found no broken requirements. pytest 9.2.0 and its test-only dependencies were present. |

Runtime imports passed. `python -m alembic --version` reported 1.20.1 and `python -m alembic heads` reported `0003_generation_queue`. Hosted ASGI startup and shutdown passed with synthetic settings, a stubbed queue step and an injected fake model. The real worker cohort started and was quiescent on exit. Health, unauthenticated denial and disabled docs were verified. No database or Groq calls occurred in that smoke. The first sandboxed startup stalled and was interrupted. The command-specific outside-sandbox run passed.

Ayush separately authorized the full guarded test-environment regression. Its read-only preflight confirmed PG19 at `127.0.0.1:5433/personal_ai_brain_test`, role `personal_ai_app`, exact `0003_generation_queue`, zero application rows and zero competing sessions. The fresh pytest 9.2.0 environment ran the fake-provider suite. **332 passed, 1 existing Starlette TestClient deprecation warning**, exit 0. Owned-fixture cleanup and independent read-only postflight confirmed the same exact schema, zero application rows and zero competing sessions. The main database was outside scope.

## Installed distributions

**Runtime (35, including bootstrap):** `alembic==1.20.1`, `annotated-doc==0.0.7`, `annotated-types==0.9.0`, `anyio==4.17.0`, `certifi==2026.11.20`, `click==8.5.1`, `distro==1.9.0`, `fastapi==0.170.9`, `greenlet==3.5.6`, `groq==0.37.1`, `h11==0.16.0`, `httpcore==1.0.9`, `httptools==0.9.0`, `httpx==0.29.0`, `idna==3.22`, `mako==1.4.3`, `markupsafe==3.0.4`, `opentelemetry-api==1.46.2`, `pip==23.2.1`, `psycopg==3.3.11`, `psycopg-binary==3.3.11`, `pydantic==2.14.4`, `pydantic-core==2.50.5`, `python-dotenv==1.2.5`, `pyyaml==6.0.5`, `setuptools==65.5.0`, `sniffio==1.3.1`, `sqlalchemy==2.0.59`, `starlette==1.11.2`, `typing-extensions==4.16.0`, `typing-inspection==0.4.5`, `tzdata==2026.6`, `uvicorn==0.58.0`, `watchfiles==1.3.0`, `websockets==17.4`.

**Test (41):** the same 35 names at the same versions, plus `colorama==0.4.6`, `iniconfig==2.3.1`, `packaging==26.4`, `pluggy==1.7.0`, `pygments==2.21.1`, `pytest==9.2.0`.

## Advisories and protected staging

OSV PyPI querybatch at **2027-01-02 04:01 IST** checked all 41 installed name/version pairs. It returned no findings for the application runtime or test-only distributions. It flagged the following venv bootstrap tools in both Windows environments, which are outside the application manifest:

- `pip 23.2.1`: `GHSA-4xh5-x5gv-qwph`, `GHSA-58qw-9mgm-455v`, `GHSA-6vgw-5pg2-w6jp`, `GHSA-jp4c-xjxw-mgf9`, `GHSA-mq26-g339-26xf`, `GHSA-qwm4-qh6w-59xr`, `GHSA-wf93-45jw-7689`, `PYSEC-2023-228`, `PYSEC-2026-1795`, `PYSEC-2026-1796`, `PYSEC-2026-196`, `PYSEC-2026-2875`, `PYSEC-2026-2876`, `PYSEC-2026-3721`.
- `setuptools 65.5.0`: `GHSA-5rjg-fvgr-3xxf`, `GHSA-cx63-2mw6-8hw5`, `GHSA-h35f-9h28-mq5c`, `GHSA-r9hx-vwmv-q579`, `GHSA-xmj3-9gf7-h52w`, `PYSEC-2022-43012`, `PYSEC-2025-49`, `PYSEC-2026-1918`, `PYSEC-2026-3447`.

The prior Linux x86_64 metadata-only resolution used Python 3.14.4 and the old combined requirements. Shared runtime versions matched the fresh Windows runtime. The earlier Linux resolution included `uvloop 0.24.0` and the former pytest 8.4.2 test graph. The fresh Windows runtime includes `tzdata 2026.6` and the two venv bootstrap tools, which were absent from the earlier Linux requirements resolution. That dry run did not install the Render runtime. [Prior F10 Linux comparison](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/07db51c9d3f8b026147ad99c058a86bd7ef17662/03_IMPLEMENTATION/implementation_reports/Chat9_Node1_ImplementationReport_ProtectedHostingSourceReadiness.md#f10-dependency-advisory-review)

At protected staging, capture the actual Render Python version, architecture, installed runtime inventory and native wheel tags. Verify the install uses only `requirements.txt` and excludes pytest and its test-only dependencies. Run `pip check`, scan the installed Linux runtime and build tools, and compare with these Windows inventories and the prior Linux dry run. Review bootstrap advisories separately before staged acceptance. Source publication, provisioning, remote migrations, deployment and real Groq calls did not occur.
