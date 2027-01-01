# Chat 9 / Node 1 — Deployment readiness plan for a private Vercel URL

**Decision requested:** Approve the proposed hosting and access design before Codex changes source or provisions resources.

[Local Groq acceptance and closure](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/46fdbd7e47d7d22833183c998f5dbb89a2400e61/06_APPROVALS/approved/Chat9_Node1_AcceptanceAndClosure_LocalGroqCheckpoint.md) established one real Groq reply and reload persistence at source `548df74de7ebd97c18eedc89cf8b94963d0d0b29`. The baseline frontend client and API intentionally enforce loopback. The API has neither authentication nor user isolation. Hosting requires an explicit hosted mode with access controls.

## Proposed first release

| Component | Proposed setup |
|---|---|
| Browser and frontend | One private Next.js project on Vercel, rooted at `frontend/` in the source repo. Protect all deployment and alias URLs with Vercel Authentication. Verify the actual team, plan, access list and generated URL before release. |
| Browser-to-API | Use same-origin HTTPS calls to a Next.js server-side gateway. Restrict its forwarding to the required API routes and methods, enforce the approved session/access boundary and exact-origin checks on writes, and disable caching of chat responses. Keep the API endpoint and service credential server-side. |
| FastAPI and worker | Start with one always-on Render web service, one API process and the existing worker cohort in the FastAPI lifespan. Protect the service endpoint with verified server-to-server credentials and keep operational endpoints minimal. Requests stay short because PostgreSQL holds the queue and the long-lived API service runs the worker. Validate graceful shutdown, bounded concurrency and restart recovery on the actual host. |
| PostgreSQL | Use a fresh managed Render PostgreSQL 19 instance in the API region, subject to approval of the plan and version. Use private connectivity, TLS where supported by the selected connection mode, separate migration/runtime privileges, and managed backups. Retain the verified local database and conversation on the local machine. |
| Groq | Keep the Groq key solely on the backend. Retain `openai/gpt-oss-120b`, set a bounded usage budget and use a fake provider until the hosted live-smoke gate. |

Vercel monorepo root selection and URL protection are documented below. Request Functions have a maximum duration, so retain the existing lifespan worker on the always-on service. Render lists PostgreSQL 19 for new instances and recommends PostgreSQL 18 for sensitive workloads pending the first PG19 minor release. Recheck patch availability before provisioning and review compatibility and rerun relevant tests if the approved database version changes. Confirm the workspace, region, recurring cost for always-on compute and backups, and access coverage with Ayush before creating resources.

[Vercel monorepos](https://vercel.com/docs/monorepos) · [Vercel deployment protection](https://vercel.com/docs/deployment-protection) · [Vercel Function duration limits](https://vercel.com/docs/functions/limitations) · [Render FastAPI hosting](https://render.com/hosting/fastapi) · [Render PostgreSQL version support](https://render.com/docs/postgresql-upgrading) · [Render recovery and backups](https://render.com/docs/postgresql-backups)

## Execution checkpoints for Codex

1. **Readiness changes.** After approval, pin the source baseline and audit locked dependencies in the intended Linux build, including the deferred F10 advisory review. Implement the hosted gateway and API access policy with fail-closed startup and preserve local loopback behavior. Add checks for anonymous access, direct API calls, exact hosts/origins and write validation. Confirm credentials are absent from frontend assets, public variables, build logs and responses. Review any dependency remediation separately if scope changes.
2. **Protected staging.** After infrastructure approval, verify account, project, region, cost, commit and access scope. Create fresh hosted database resources, apply the pinned Alembic chain under exact-target migration approval, and verify revision, schema, privileges and empty app tables. Deploy the approved commit to a protected URL with a fake provider. Verify unauthenticated requests are denied on the frontend, alias URLs and API, that allowed calls have safe errors, and that send, reload, retry and recovery across a worker restart preserve linked messages. Verify backups and the rollback procedure. Keep staged deployments isolated from local credentials and data.
3. **Release and live verification.** After staging review and explicit release approval, bind the intended protected URL and recheck access on every reachable hostname. Obtain approval for one hosted Groq send. Ayush opens the URL, sends a message and sees the saved reply after reload. Record the exact commits and service targets, masked status and postflight. On failure, remove access to the faulty release or return to the last verified deployments with schema compatibility checked before rollback.

This planning checkpoint does not provision services, change source, touch a database, deploy, or invoke Groq. M5 remains separate.
