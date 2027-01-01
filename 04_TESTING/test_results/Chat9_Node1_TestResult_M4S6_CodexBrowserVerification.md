# Chat 9, Node 1 — M4-S6 guarded browser verification

**Status:** Codex's four persistent browser cases passed. Ayush's guarded desktop and narrow-viewport spot check is pending. Formal M4 acceptance remains open.

[Approved instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/9a3a96ad10c3d74b26880ed981ee1981763e428e/03_IMPLEMENTATION/prompts/Chat9_Node1_Instruction_M4S6_CodexBrowserVerification.md) · [Original AC1–AC7 criteria](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/31926c5ad505c24af15a5143c73b1e97b58d359a/03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md#m4-acceptance-criteria-all-require-actual-evidence) · [Accepted handoff evidence](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/f97d9378f1a6f661f0599baed0fb252fc5a11d90/01_BRAIN_HANDOFFS/ChatGPT/Chat8_Node1_End_Handoff.md)

## Source and guarded environment

- [Source commit](https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/commit/548df74de7ebd97c18eedc89cf8b94963d0d0b29) matched local HEAD, tracking main and live main. The tracked working tree and index were clean. Only the six known backend operational artifacts were untracked. The local environment file was preserved.
- Headless Chrome `159.0.8154.113` used the real production Next frontend at `http://127.0.0.1:3000` and FastAPI at `http://127.0.0.1:8000`. An isolated browser route sent requests over actual HTTP and added an ephemeral authorization header for the run. FastAPI used the production worker implementation with its explicit injected fake model factory. The route blocked external browser origins. The fake accepted only fixed synthetic messages.
- From the local environment file, the runner loaded only `TEST_DATABASE_URL`. It retained the configured `localhost` alias and pinned libpq's `hostaddr` to `127.0.0.1` in the controlled processes. Physical connections confirmed PostgreSQL 19, `127.0.0.1:5433/personal_ai_brain_test` and `personal_ai_app`. The independent read-only preflight passed exact `0003_generation_queue`, zero conversations/messages and zero competing sessions. Credentials and raw connection errors are omitted.
- Temporary runtime and browser tooling stayed outside the source tree. SHA-256 for the passing `s6-guarded-runtime.py` was `38E376272CB35D9D1215D13EC23BC971804A7DCFCC1DC9281AE9AE3FF83305E4`; `s6-guarded-browser.mjs` was `F6169454ED4995CB3CAF5666C305DA97AA9633D2852C41E33A34CA37BA305039`.

## Fresh persistent browser evidence

ID suffixes below are masked. The harness compared exact IDs and reply associations.

| Case | HTTP evidence and observations | Result |
|---|---|---|
| Two independent tabs, one conversation | 202 and 202. In conversation `…90d84690`, user `…0d5a9310` stayed processing while `…4c236347` was pending. The fake had no second invocation until the first gate was released. It ran each message once in order. Both tabs converged on the same original user IDs and one linked reply each, `…1ca8fa3a` and `…41dd0481`. | Pass |
| Switch while processing | 202 for user `…39ea3010` in `…a116dea0`. Switched to `…bb2ab212` while the provider was held, entered a separate draft and released the provider. The other conversation remained empty. Both drafts were restored on switching, and the original conversation showed its stored linked reply `…50e281be` on reopen. | Pass |
| Stale processing threshold and fencing | Two sends returned 202. The original `…d252a695` first showed Running without Retry. The owned fixture updated only that row's timestamp to the database clock minus 150 seconds. It then showed Recovery required, while `…5d10b4f5` stayed queued and its provider did not run. One explicit bodyless JSON Retry returned 202 with Recovery queued for the original ID. Attempt 2 produced the authoritative reply `…5d9c2329`, then waiting work produced `…b3c54c86`. Releasing the held attempt 1 and rechecking history left both reply IDs unchanged and produced no obsolete reply. The accepted worker tests supply the complementary fencing evidence at the transaction boundary. | Pass |
| Backend restart and outage | Three sends returned 202, including one for target user `…28526e3e` in `…7056c717`. Two fake-provider gates occupied the workers during admission. Before and after graceful process shutdown, the target was PENDING with null attempt ID and processing timestamp. Browser recheck during outage observed `net::ERR_CONNECTION_CLOSED` and safe local-API feedback. A new FastAPI process against the same database claimed the pending user without a new Send. Reopening after page reload recovered reply `…a8ae405e`, with one provider invocation and one linked pair. | Pass |

Passing runner exit `0`. Browser total was **8 Send POSTs, all 202, and 1 explicit Retry POST, 202**. Early harness runs exposed two verification-only setup defects: a connection guard rejected the real manager's pinned five-second timeout, and the fake omitted the required model field, leading to persisted synthetic `PROVIDER_ERROR` on the two ordered messages. Both early runs finished with verified empty postflight. The harness was corrected outside the source tree before the passing run.

## Reused evidence and AC status

| Criterion | Evidence status |
|---|---|
| AC1, safe additive schema | Reused fresh migration chain, legacy preservation and pre-DDL refusal. Fresh read-only exact-schema checks and owned-fixture cleanup passed. [AC1 disposable migration evidence](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/5bba02236721df49f8747328886e1948da018f23/04_TESTING/test_results/Chat8_Node1_TestResult_M4AC1DisposableMigrationEvidence.md) |
| AC2, idempotent submission | Reused PostgreSQL contention and replay coverage and the pinned S6 dropped-ack history reconciliation at the published source. Exact same-key explicit resend followed by one linked pair was checked in the accepted S5 controlled Chrome run against the in-memory synthetic API. This S6 run did not repeat same-key retransmission on PostgreSQL. [Accepted S5 key evidence](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/fdbe21a5fef2dd4349ea59253f81bf1dd9b636e0/04_TESTING/test_results/Chat8_Node1_TestResult_M4S5AutomatedBrowserVerification.md) |
| AC3, durable ordering | Reused backend contention and capacity coverage. Fresh two-tab ordering, blocked queue, automatic start and exact linked pairs passed. |
| AC4, recovery and fencing | Reused worker-level rollback and fencing tests and prior guarded failed Retry. Fresh 150-second stale recovery, obsolete attempt release, automatic progress and PENDING restart passed. |
| AC5, contracts and error privacy | Reused the pinned published-source backend result of **318 checks passed with one Starlette warning**. Fresh 202/Retry and safe outage behavior observed. [Pinned S6 baseline](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/9a3a96ad10c3d74b26880ed981ee1981763e428e/03_IMPLEMENTATION/prompts/Chat9_Node1_Instruction_M4S6_CodexBrowserVerification.md#baseline-and-evidence) |
| AC6, frontend lifecycle | Reused **29 frontend tests**, production build, typecheck, synthetic browser keyboard/mobile/draft checks and earlier guarded create/send/reopen. Fresh switch and drafts, stale Retry, outage recovery and reload persistence passed. Native IME remains covered by a component test. |
| AC7, local safety and manual verification | Reused F9 Host/Origin evidence. Guarded loopback and synthetic-provider preflight/postflight passed. Ayush's current guarded manual spot check remains pending. |

## Manual spot check and postflight

Ayush's observations for this S6 session are pending. When available, run a separate bounded guarded session on the same isolated target. Ask Ayush to create a conversation, send `S6 manual spot check`, confirm the fake reply, reload and reopen. On a narrow viewport, confirm navigation closes on selection, the composer remains reachable, keyboard focus is visible and feedback is readable. This report will record the observed result after that session.

Automated cleanup shut down the owned frontend, browser and FastAPI worker cohort, removed **7 owned conversations** and their messages, and passed the independent exact `0003_generation_queue` guard with **0 conversations, 0 messages and 0 competing sessions**. Source SHA, index and tracked tree were unchanged, and `git diff --check` exited `0`.
