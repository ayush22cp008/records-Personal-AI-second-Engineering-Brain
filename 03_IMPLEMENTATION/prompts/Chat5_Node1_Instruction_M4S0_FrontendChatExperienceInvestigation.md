# M4-S0 — Frontend Chat Experience investigation instruction (Codex)

**Chat 5 / Node 1 / Day 5 / 30 December 2026 IST**  
**Status: APPROVED — investigation only.** Ayush approved starting M4 and creating this scoped instruction. M1–M3 remain accepted and closed. No M4 implementation or final design decision is approved by this instruction.

## 1. Preflight

Read [General Project Setup](../../00_PROJECT_CONTROL/General%20Project%20Setup.txt), [project state](../../00_PROJECT_CONTROL/PROJECT_STATE.md), [current status](../../00_PROJECT_CONTROL/CURRENT_STATUS.md), [decisions (especially STEP1-027 and STEP1-028)](../../00_PROJECT_CONTROL/DECISIONS.md), [architecture](../../00_PROJECT_CONTROL/MASTER_ARCHITECTURE.md), [roadmap](../../00_PROJECT_CONTROL/ROADMAP.md), [ChatGPT handoff](../../01_BRAIN_HANDOFFS/ChatGPT/Chat4_Node1_Day5_End_Handoff.md), and [Codex execution handoff](../../01_BRAIN_HANDOFFS/Antigravity/Codex_Chat1_Node1_Day5_End_Handoff.md). Follow latest approvals where historical sketches differ. Ayush is final authority; ChatGPT leads planning, Codex investigates, Antigravity is backup.

Verify repo root, origin, branch, HEAD, tracked/staged/untracked status, local origin/main and live GitHub main against accepted source checkpoint `d8901497ef5e81d40d0797dfe576e7af99d5ecc3`. ChatGPT verified remote main identical when issuing this instruction; Codex must verify its own workspace. Stop on material drift; preserve all work. Prior accepted 138 passing / 0 skipped / 1 warning is historical evidence, not a fresh run.

## 2. Investigate the two backend prerequisites before send UI

Inspect actual chat routes/schemas, services, repositories, models, Alembic revision, existing tests, transaction boundaries and recovery/fencing. Identify relevant paths, symbols/lines and current behavior; distinguish existing M3 protections from genuinely missing M4 behavior. Do not reimplement M3.

**STEP1-027 — submission idempotency.** A new intentional send gets one client-generated UUID, retained across network retransmissions. Backend associates it durably with the conversation and message, rejects changed conversation/payload under the same key, and returns or resumes the existing outcome. Investigate:
- A separate persisted submission key versus using a client-generated message UUID as the submission identity. Compare compatibility with server-generated message IDs, API/schema changes, constraints, uniqueness scope, retention and complexity; flag any departure from the approved key contract for Ayush.
- Identical content intentionally submitted under different keys; simultaneous duplicate requests; lost response before/after persistence or completion; payload normalization/conflicts; replay of pending, processing, completed and failed states; restart recovery. Specify recommended API/error/reconciliation semantics and relationship to explicit message retry. Preserve at-most-one stored assistant per user message; do not promise exactly-once external model execution.

**STEP1-028 — per-conversation sequencing.** The approved requirement is that a subsequent generation waits for the earlier generation's terminal outcome; different conversations may progress independently. Investigate durable database-backed coordination across workers and restart, covering both send and retry. Compare coordination options, including lock/lease/queue trade-offs; recommend the smallest correct design. Explain ordering, bounded waiting, admission and cancellation behavior, stale recovery, failed predecessors, transaction/lock lifetime, provider calls outside held DB sessions, old attempts after takeover, and duplicate-submission interaction. If proposing busy/rejection instead of waiting or another changed semantic, explicitly flag it as a decision change requiring Ayush's approval; do not silently substitute it. In-process locking alone or disabling the frontend Send button is insufficient.

Preserve M3's atomic claim, attempt fencing, explicit retries, current-message-only provider input and error/privacy rules. Identify required additive schema migration and prerequisite F4 constraint-name alignment as separate approval gates; never rewrite applied revision 0001.

## 3. Investigate frontend integration and readiness

Inspect the actual Next.js frontend structure, package/configuration, environment example, styles, and backend REST/OpenAPI contracts. Propose a minimal accessible, responsive chat experience: create/list/open conversations, ordered message history, send, loading/recovery/error and explicit retry. Identify components, state boundaries, typed centralized Fetch client, routing, pagination behavior for existing metadata listing, optimistic vs confirmed persistence, preserving submission identity across network retries/reloads, conversation switching and stale responses, keyboard/accessibility and test strategy.

Evaluate local frontend/backend connectivity (configured origins/CORS versus same-origin proxy, Host/access protection, safe errors, loopback-only development), needed dependencies/test tooling and database readiness. Main `personal_ai_brain` is recorded unmigrated; plan the separate guarded migration/verification gate before real persistent UI use. PostgreSQL 16 outside scope; no secret values. Flag F9 Host/access and F10 dependency advisory gates separately. Keep no deletion, streaming, RAG, long-term memory, agents, tools, new provider or multi-model feature. Do not silently add rename, workflow starters or other optional features.

## 4. Deliverable and stop gate

Produce one concise evidence-based investigation report at:
`03_IMPLEMENTATION/implementation_reports/Chat5_Node1_M4S0_FrontendChatExperienceInvestigation_Report.md`

Include:
1. Preflight and exact source baseline, actual frontend/backend findings (VERIFIED / INFERRED / UNKNOWN), any gaps/blockers and source references.
2. Alternatives, trade-offs and recommended designs for STEP1-027/028, including API/state/DB implications and explicit open policy decisions for Ayush. Separate persisted uniqueness from provider execution guarantees.
3. Proposed ordered M4 stages, dependencies, estimated effort and measurable acceptance criteria. Backend prerequisites must be verified before send UI integration. Include proposed automated cases for contention using independent PostgreSQL sessions, stale/restart/replay/rollback, distinct-conversation independence, existing M3 regression and frontend reconciliation/error/accessibility; include intended Ayush manual browser cases. State what was actually inspected versus proposed.
4. Postflight Git status, commands/evidence summary and limitations. Report new unrelated issues separately.

Read-only source/config/test inspection and Git verification only; no source edits, test execution that can write or contact services, dependency install/update, database connection or migration, live model calls, deployment, source commits/push/PR, or browser/manual UI testing. No credentials or private prompt bodies in output. Publishing and verifying the scoped report in the records repository is authorized by this investigation task; no other records need modification. Stop after that report for ChatGPT's review and Ayush's approval of a separate implementation plan/instruction. No implementation by implication.
