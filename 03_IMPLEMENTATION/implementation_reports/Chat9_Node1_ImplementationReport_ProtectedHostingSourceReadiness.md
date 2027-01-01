# Chat 9, Node 1 — Protected hosting source readiness

**Status:** Local source implementation and verification passed. Paused for Ayush's review before source publication or staging. Cloud access protection and production dependency verification are open.

[Approved instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/46f62dea5395de3f70066de689d1f640bf64dbb2/03_IMPLEMENTATION/prompts/Chat9_Node1_Instruction_ProtectedHostingSourceReadiness.md) · [Approved hosting plan](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/9de2c811c9f68b86b6a669e3c03c5f8258695db7/03_IMPLEMENTATION/plans/Chat9_Node1_DeploymentReadinessPlan_VercelLocalGroq.md)

## Configuration and access contract

| Service | Configuration and behavior |
|---|---|
| Local | Existing loopback startup remains the default. The browser omits credentials and addresses `http://127.0.0.1:8000`. FastAPI retains exact loopback Host, existing allowed Origin and F9 write validation. The hosted gateway is disabled in local mode. |
| Vercel Next.js | Set `NEXT_PUBLIC_APP_MODE=hosted`, `FRONTEND_ORIGIN`, `HOSTED_API_ORIGIN`, and `HOSTED_GATEWAY_TOKEN`. Omit `NEXT_PUBLIC_API_BASE_URL`. Hosted build configuration fails closed if required settings are missing or malformed, or known upstream/credential variables use the public prefix. Use `frontend/`, `npm ci`, and `npm run build`. |
| Render FastAPI | Set `APP_MODE=hosted`, `FRONTEND_ORIGIN`, `HOSTED_API_AUTHORITY`, `HOSTED_GATEWAY_TOKEN`, `DATABASE_URL`, `GROQ_API_KEY`, and the approved `GROQ_MODEL`. Use `backend/`, `pip install -r requirements.txt`, and `uvicorn app.main:app --host 0.0.0.0 --port "$PORT" --workers 1`. Keep one always-on API instance. Supply an exact HTTPS browser origin, the API's exact DNS authority and the same server-only gateway token on both sides. |

Hosted browser calls retain the platform cookie via same-origin requests. The Next handler allowlists list, create, history, Send and bodyless Retry. It checks the canonical Host, write Origin, JSON semantics and allowed list query parameters. It forwards the unchanged approved body or query with a server-generated Bearer header to the configured HTTPS upstream. Browser cookies, browser Authorization and proxy headers are excluded. Redirects are disabled. Cancellation propagates upstream and an eight-second deadline includes consuming the response. Responses use `no-store`. Known application errors retain status and safe typed metadata, while unexpected error bodies are replaced with safe text. Timeout and transport results remain uncertain in the existing Send outbox flow.

Hosted FastAPI verifies the exact Host and service credential before application handlers. It requires the configured Origin and JSON for writes. The exact-host `GET /api/v1/health` returns only status. OpenAPI, docs and the development model route are absent. The existing queue and real worker lifespan remain unchanged. The authorized browser audience shares hosted conversation history. Vercel Authentication with **All Deployments** is the intended browser access boundary, including deployment URLs, aliases and the gateway itself. Local testing did not establish this platform boundary. [Vercel Deployment Protection](https://vercel.com/docs/deployment-protection)

## Verification

| Check | Evidence |
|---|---|
| Backend regressions | **332 passed, 1 existing Starlette TestClient deprecation warning**, exit 0. The added coverage checks hosted configuration and direct authorization denial, forged proxy headers, wrong Host/Origin, JSON writes, minimal health and disabled developer/docs endpoints. A deterministic fake with real isolated PostgreSQL and the real worker exercised create, 202 Send, stored failure, 409 failed replay, bodyless Retry on the original ID, a linked reply and 200 completed replay. |
| Isolated PostgreSQL | Fresh read-only preflight and independent read-only postflight confirmed exact PG19 IPv4 target `127.0.0.1:5433/personal_ai_brain_test`, role `personal_ai_app`, exact `0003_generation_queue`, zero application rows and zero competing sessions. The guard used only the explicit test URL and pinned physical IPv4 routing. Fixture cleanup was restricted to owned conversations. The main database was outside scope. |
| Frontend regressions | **46 passed**, exit 0. Retained 29 local tests and added 17 gateway checks. A same-origin client exercised the actual route handler against a deterministic mocked upstream for create, Send, bodyless Retry and linked history. Other tests cover route/method and Host/Origin restrictions, absent configuration, credential/header filtering, error sanitization, timeout and cancellation. |
| Builds and typecheck | Hosted and local Next.js 15.5.31 production builds passed, and standalone typecheck passed. Scanned 19 hosted browser assets with synthetic server values and found neither gateway token nor upstream origin. The first attempted local rebuild immediately after the hosted scan hit Windows `EPERM` in generated `.next` output. A command-specific outside-sandbox rebuild passed and left the build in local mode. |
| Source checks | Tracked and untracked patch whitespace checks passed. Dependency manifests and npm lockfile match the baseline, and the index is empty. |

## F10 dependency advisory review

- **Frontend lockfile, Linux x64 target flags.** Used Node 24.21.0 and npm on Windows against the unchanged lockfile. The full audit reported **1 moderate, 2 high and 2 critical package findings**. The production-only `--omit=dev` audit reported **zero findings** for the resolved runtime tree. This is advisory lookup evidence, with native Linux frontend build and deployed artifact inspection still pending. The runtime lock includes Next 15.5.31 and React/React DOM 19.3.1.
- **Frontend development follow-up.** The affected lock entries are Vitest 3.2.7, `@vitest/mocker` 3.2.7, Tinypool 1.1.1, jsdom 26.1.0 and parse5 7.3.0. npm proposes major upgrades to Vitest 5.1.2 and jsdom 31.3.0. Review compatibility and retest in a separate dependency change. Keep the test tooling out of the deployed runtime. [Vitest advisory](https://github.com/advisories/GHSA-82fw-gwwq-j7x9) · [Additional Vitest advisory](https://github.com/advisories/GHSA-qxg6-89mg-rqv8) · [Tinypool advisories](https://github.com/advisories/GHSA-5gmw-xhrv-c9v3), [second advisory](https://github.com/advisories/GHSA-85c8-ppgw-ccpr) · [parse5 advisory](https://github.com/advisories/GHSA-wp8c-jm64-5g84)
- **Backend Linux x86_64, CPython 3.14.4 on Ubuntu WSL.** A metadata-only binary-wheel dry run of unchanged `requirements.txt` resolved 38 packages without installation, including Linux uvloop 0.24.0. OSV flagged pytest 8.4.2 under GHSA-6w46-j5rx-g56g and PYSEC-2026-1845. The GitHub advisory lists 9.0.3 as patched, outside the repo's current `<9` range. Pytest is currently included in the default backend requirements. Separately review moving tests out of the deployment dependency set and upgrading the test environment. The Python manifest has ranged requirements rather than a complete lock. Pin the Render interpreter and recheck the actual resolution, installed image and native wheel dependencies before release. [pytest advisory](https://github.com/advisories/GHSA-6w46-j5rx-g56g) · [Additional OSV advisory](https://osv.dev/vulnerability/PYSEC-2026-1845)
- **Existing Windows Python 3.11.7 venv.** OSV checked 41 installed packages and also flagged the local setuptools 65.5.0 bootstrap alongside pytest. Setuptools was absent from the Linux requirements resolution. Review the local build toolchain separately. No dependency upgrades were made.

## Protected staging checks after approval

1. Confirm the approved reviewed commit, workspace/region/cost, Linux runtimes, final dependency set, dedicated managed PostgreSQL target and backup/rollback procedure before provisioning or migration. Keep staging credentials and data separate from the local main database.
2. Set Vercel Authentication to **All Deployments**, review the team and member access, remove unintended exceptions or bypass rules, and inventory all assigned production, preview, generated and alias URLs. Use a fresh unauthenticated client on every reachable hostname. Check the root page, direct history/list gateway GETs and a synthetic gateway POST with the corresponding Origin. Verify a platform login challenge/denial and absence of application data or an API mutation. Repeat with an authorized identity on the approved canonical origin. Treat successful local host checks as separate from platform authentication.
3. Verify Render's HTTP health check presents the configured API Host and returns just status. Render documents that this Host is its service subdomain or a verified custom domain. Check that direct API reads and writes without the service token are denied, forged proxy headers do not authorize a request, and cross-origin writes fail through the hosted frontend. Confirm upstream values and credentials are absent from browser code, headers, logs and responses. [Render Health Checks](https://render.com/docs/health-checks)
4. With a fake provider on the separately approved staging database, verify create, 202 Send, polling, same-key reconciliation, Retry, reload, and PENDING recovery across stop/start. Verify that host deploy/restart operations do not overlap worker cohorts. Verify database TLS/privileges, managed backups, recovery and owned-fixture postflight. Obtain separate approval for any hosted live provider call.

## Source inventory

Source `main`, local HEAD, local tracking main and live main matched `548df74de7ebd97c18eedc89cf8b94963d0d0b29` at preflight. Local HEAD and tracking main still match. The six known backend operational files and local environment file were preserved. The patch remains local and unstaged.

| Path | Working-tree status | SHA-256 |
|---|---|---|
| `README.md` | `M` | `B8C94CC9C4675B51BCA4761485601897E16866CD44C4A0358BEAFD12AB592CB0` |
| `backend/.env.example` | `M` | `F3D8DDC5BDE1ABE07D74D5DA4E4E3B5904B9ECFDCED0EF8E11D7D57283809F1E` |
| `backend/app/api/hosted_access.py` | `??` | `694A7328A5F22DE0042D69D88ED8FCBA62B948B450F00D6A3F068314FCEAA720` |
| `backend/app/application.py` | `M` | `13B15B80FEA630F019B14C7BCE175FAD7D0F6BDE9A58CD322DC3011FB52BCE7F` |
| `backend/app/config.py` | `M` | `A72218DEA4F7B334D2997C97E978F2337506749A639824442394E0701159A045` |
| `backend/tests/test_hosted_access.py` | `??` | `AA3DB198E168CC6782FF958E6E906C8EB0D132B95894172E478DCA88E81D5262` |
| `frontend/.env.example` | `M` | `889F9ACFFEAF9B8E9C2B3A3CD4A056B09CAB31757C8A5EC0CFE996B87D28E06C` |
| `frontend/next.config.ts` | `M` | `8DC79B1558F08C8C4348C3ECDF5EB390FA1B24E0B790B5C811CBBCBB6D418BD6` |
| `frontend/src/app/api/v1/[...resource]/route.ts` | `??` | `9529EA47DD971FDEF74543200D6DC1AC7D93C87A577317E11B0ED37956C7B153` |
| `frontend/src/app/api/v1/hosted-gateway.test.ts` | `??` | `3888B7B102E6503A65BD570EE62E7CEFF710A0A91AD55E91E0163516882405A2` |
| `frontend/src/lib/conversations.ts` | `M` | `6B731ABCC2CDFCACA26A99F6860459FEE827F59CF6651D2B1511174655EB5373` |
| `frontend/src/lib/hosting-config.ts` | `??` | `0232F5A88D0331E32CD1B70E3FF27261B843A16D7A5C8882951DC37E23B66695` |
