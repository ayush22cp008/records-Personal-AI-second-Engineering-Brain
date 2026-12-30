# Independent peer review — M4 Frontend Chat Experience plan & architecture

**Reviewer:** Grok (independent sequential peer, acting under Chat 5 / Node 1 / Day 5 request framed for Claude)
**Date:** 30 December 2026 IST
**Scope:** Pre-S1 design review only. No source edits, no migrations, no live tests, no provider calls, no DB connections.
**Authority:** Ayush remains final. This review identifies corrections, risks, unnecessary complexity, missing requirements and improvements. Adoption is Ayush’s decision.

---

## 1. Reviewed commits & evidence

| Artifact | Commit / ref | Status |
|---|---|---|
| Review request | `72565d09c421db2d6cc6bff199bcecf8e2e3b751` | VERIFIED (raw) |
| M4 Implementation Plan (primary) | `36a62d097eff569f462307d0a4cbdadf90f2320c` | VERIFIED (full text) |
| Codex M4-S0 investigation | `29eb7028b30158db02ea7ea03858a4beb2507c32` | VERIFIED (full text) |
| Accepted source baseline | `d8901497ef5e81d40d0797dfe576e7af99d5ecc3` | VERIFIED (selected files + structure) |
| DECISIONS / CURRENT_STATUS / MASTER_ARCHITECTURE | records main at request time | VERIFIED (partial) |
| General Project Setup skill | local | VERIFIED |

**Source files inspected with line evidence:**
- `backend/app/services/chat.py` (send / retry / _generate / _finish; synchronous claim → model → fenced finish)
- `backend/app/repositories/chat.py` (add_pending, claim_pending, claim_retry with 30 s / 150 s leases, finish_attempt)
- `backend/app/db/models.py` (Message status enum, generation_attempt_id, processing_started_at, partial unique on assistant reply, no per-conversation active index yet)
- `backend/app/api/chat_routes.py` (POST /chat 200 pair, POST /messages/{id}/retry; no 202, no idempotency_key)
- Frontend is still M1 landing page (no chat UI)

**Unavailable / not freshly re-verified:** live PostgreSQL 19 identity & empty test DB state, exact installed constraint names on 0001, current lockfile advisory state (F10), full test suite re-run. Historical “138 passed / 0 skipped / 1 warning” treated as evidence of prior acceptance only.

**Claim discipline:** statements below are tagged VERIFIED / INFERRED / UNKNOWN with source.

---

## 2. Summary verdict

**PASS WITH RECOMMENDED CHANGES** for proceeding to a scoped M4-S1 *design-only* instruction.

The plan correctly records Ayush’s ten approved decisions, correctly supersedes S0’s request-bound + manual-continuation proposal with durable PostgreSQL-backed background workers, preserves M3 fencing / atomic terminal writes / current-message-only provider input / security boundaries, and correctly leaves detailed worker/schema/transaction design open for S1. Stage gates, F4 / F9 / F10 / migration authorization, and AC1–AC7 are coherent for a local single-user Step 1.

No material blocker that would require reopening an approved decision or M3 was found. Several design details, test strategies and one sequencing risk must be tightened in the S1 design before any schema or source change is authorized.

---

## 3. Prioritized findings

### P0 — Must resolve in S1 design (blocking for later stages, not for starting S1)

**F1. Atomic stale-PROCESSING recovery semantics are still underspecified**  
**Severity:** High — incorrect implementation can either auto-retry claimed work, allow later messages to overtake, or deadlock the conversation queue.  
**Evidence:** Decision 4 + S1 design gate (plan); current `claim_retry` allows PROCESSING after 150 s (repositories/chat.py); plan requires “explicit user Retry … recover that same current message before later queued messages” and “atomically re-admit stale work … without allowing later messages to overtake”.  
**Why it matters:** Logical ownership is not physical cancellation. A worker that crashes after claim leaves a PROCESSING row; a naive “resume PENDING only” policy starves the conversation; a naive “auto-claim expired PROCESSING” turns recovery into automatic retry, contradicting Decision 3/4.  
**Proposed correction (S1):** Specify exact SQL / transaction order that (a) fences the old attempt_id, (b) re-admits the *same* message_id as the new head only on explicit Retry, (c) prevents any later PENDING from being claimed while an eligible stale PROCESSING exists, and (d) never starts generation on a pure restart for an expired PROCESSING row. Include measurable tests with real multi-PID contention.  
**Blocking status:** Blocks S3 acceptance; does not block writing the S1 design.

**F2. One-authoritative-owner invariant needs an explicit per-conversation constraint**  
**Severity:** High — without it, multi-worker races can produce two PROCESSING rows in the same conversation.  
**Evidence:** Decision 2 + 7; current schema has only partial unique on assistant `in_reply_to_message_id` (models.py); S0 recommended partial unique active index.  
**Proposed correction:** In S1 choose and document either (a) a partial unique index on `(conversation_id) WHERE status = 'PROCESSING' AND role = 'user'`, or (b) a conversation-level ownership token / version column claimed under the same transaction that sets PROCESSING. Prefer the index if it keeps the design on the existing message table.  
**Blocking status:** Blocks S3; design decision required in S1.

**F3. S2 → S3 async contract transition risk (“accepted-but-unserved”)**  
**Severity:** Medium-High.  
**Evidence:** Plan stage table explicitly flags “do not expose accepted-but-unserved asynchronous sends”; Decision 5 requires 202 + polling.  
**Proposed correction:** Prefer a single coherent S2/S3 instruction (or an explicit “idempotency primitives only, routes still synchronous until worker lands”) so that a client never receives 202 for a key that no worker will ever claim. Document the cut-over in the S1 design.  
**Blocking status:** Blocks exposing the new send route; design note required in S1.

### P1 — Recommended enhancements (should be in S1 design)

**F4. Prefer simplest durable queue: extend messages table**  
**Evidence:** S1 design gate asks for comparison of message-table vs separate work table.  
**Recommendation:** Default to message-table (status + created_at / id ordering + generation_attempt_id + processing_started_at + new idempotency_key). A separate work table adds state duplication and lifecycle surface area that is unnecessary for local single-user Step 1 with 2 workers. Only introduce a work table if S1 can show a concrete invariant that the message table cannot enforce without unacceptable complexity. Document the chosen lock order (conversation row before message claim) and that no DB session is held during model inference.

**F5. Capacity & fair dispatch need concrete numbers and policy**  
**Evidence:** Decision 7 (1 active / 5 waiting / 2 workers).  
**Recommendation:** Define “waiting” precisely (PENDING rows that are not yet the head), the exact 429 shape for genuine new keys when full, and a fair cross-conversation selection algorithm (e.g. oldest PENDING across conversations that have no PROCESSING, limited to 2 concurrent claims). Replays of known keys must bypass the 5-waiting limit. Document backoff / wake-up (LISTEN/NOTIFY is optional; polling with short sleep is acceptable for local).

**F6. Failure metadata & legacy nulls**  
**Evidence:** Decision 6.  
**Recommendation:** Add nullable columns `failure_code` (safe enum) and `failure_retryable` (bool) written only by the owning attempt on FAILED. Define migration preflight for existing rows (nulls) and that a new claim clears prior failure metadata. Expose only the safe fields on history / replay.

**F7. Polling & history contract**  
**Evidence:** Decision 5, AC5, AC6.  
**Recommendation:** Specify exact endpoints or extensions (e.g. GET message by id or by idempotency_key, or conversation history already returning status) that the frontend will poll. Keep payloads small; never return raw provider text on FAILED.

### P2 — Optional / deferred / clarifications

- **Frontend outbox (Decision 8):** sessionStorage per-tab is correctly scoped. S1/S4 should note that storage-unavailable is a visible soft failure, not a silent key regeneration.  
- **CORS / Host (Decision 9, AC7):** correctly stated as connectivity, not authentication. F9 remains a separate gate.  
- **No Stop Generation (Decision 10):** correctly preserves M3 best-effort semantics; document that a superseded provider call may still complete externally and must be fenced.  
- Timeline: original 6–9 focused days assumed request-bound design. Re-estimate after S1 is realistic; no fixed deadline required.

---

## 4. Coverage of AC1–AC7

| AC | Assessment |
|---|---|
| AC1 safe additive schema | Adequate; F4 alignment + isolated upgrade path correctly gated. |
| AC2 idempotent submission | Strong; global key uniqueness + payload/conversation conflict + replay of all four states correctly required. |
| AC3 durable automatic ordering | Strong once F1/F2/F5 are closed in design. |
| AC4 recovery and fencing | Strong intent; concrete atomic re-admission (F1) still open. |
| AC5 contracts & error privacy | Good; 202/200/409/429 shapes and safe failure fields need exact schemas in S1. |
| AC6 frontend lifecycle | Appropriately deferred until backend prerequisites; sessionStorage + polling + explicit retry correctly scoped. |
| AC7 local safety & manual verification | Correctly keeps main DB and live provider behind separate gates; Ayush manual matrix is appropriate. |

No AC is contradicted by the approved decisions.

---

## 5. Explicit decisions still needed from Ayush (via S1)

1. Confirm message-table (recommended) vs separate work-table.  
2. Exact stale-PROCESSING recovery transaction and whether any automatic “resume” of expired PROCESSING is ever allowed (plan says no).  
3. Whether S2 and S3 may be consolidated into one coherent instruction to avoid the accepted-but-unserved window.  
4. Final 429 / conflict / replay response shapes and polling surface.  
5. Any change to the 5-waiting / 2-worker numbers (currently approved).

None of these reopen a prior closed decision; they refine open design points the plan itself flags.

---

## 6. What is already reasonable

- Ten decisions are clear, minimal for local single-user, and compatible with M3.
- Stage plan correctly puts design before any schema/source change and keeps F4/F9/F10/migration as separate authorizations.
- Explicit rejection of external queues, WebSockets, streaming, server-side cancellation, RAG, agents, multi-provider, public deployment.
- Preservation of current-message-only provider input, atomic terminal writes, attempt fencing, and safe error surfaces.
- Frontend remains a pure REST client; no direct model or DB access.

---

## 7. Recommended next scoped action

1. Ayush reviews this report.  
2. If accepted (with or without modifications), issue a single **M4-S1 design-only** instruction that requires Codex to return:
   - chosen queue representation + exact schema/index/constraint deltas,
   - full transaction / lock / claim / fence / re-admit sequences for all states,
   - worker process lifecycle, dispatch, capacity, and no-session-during-inference rules,
   - API schemas (202, polling, conflict, queue-full, failure metadata),
   - deterministic multi-PID test strategy,
   - migration preflight for legacy rows and F4 alignment plan.
3. Independent review of that design (this peer or another) before any Alembic revision or source edit is authorized.

No M4 implementation, migration, or frontend send path is authorized by this review.

---

**End of independent review.**  
Ayush decides adoption. ChatGPT reconciles and issues the next scoped instruction.
