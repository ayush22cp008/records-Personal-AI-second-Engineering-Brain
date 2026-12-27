# ROADMAP

Planned execution tracker for **Personal AI Engineering Brain**.

## How to use this roadmap

- This file tracks practical milestones, estimated effort, dependencies, and progress.
- The approved seven-step sequence remains governed by `Personal_AI_Brain_Build_Order_Plan.md`. This roadmap does not change that sequence or the approved architecture.
- Plan in **focused working days / flexible work windows**, not fixed daily deadlines. Ayush's normal availability is approximately **5–6 hours when available**, but actual time may be lower or higher depending on the day.
- Estimates are planning ranges, not promises. Re-estimate when evidence, blockers, or implementation discoveries justify it.
- Update task status, actual effort, blockers, commits, and test evidence as work progresses.
- A milestone is complete only after its acceptance criteria are demonstrated and Ayush explicitly accepts it.
- Do not begin a proposed milestone until its detailed scope, implementation task, and acceptance criteria are approved.

## Current execution overview

| Step | Capability | Status | Planning approach |
|---|---|---|---|
| 1 | Personal Coding Partner | In progress | Detailed milestones tracked below |
| 2 | Memory + RAG | Not started | Plan when Step 1 is accepted |
| 3 | Evaluation (small) | Not started | Plan when Step 2 is accepted |
| 4 | Coding Agent + Review Agent | Not started | Plan when Step 3 is accepted |
| 5 | Tool Control Plane + Security | Not started | Plan when Step 4 is accepted |
| 6 | Manager + Multi-Agent + Runtime | Not started | Plan when Step 5 is accepted |
| 7 | Advanced / Future capabilities | Not started | Scope one capability at a time, in the approved order |

The seven-step order and each step's overall completion gate remain defined in `Personal_AI_Brain_Build_Order_Plan.md`.

## Step 1 — Personal Coding Partner

**Overall status:** In progress

**Overall completion gate:** Use the Personal Coding Partner daily for real web-development work for at least 1–2 weeks, then publish a README and short demo. This real-use validation is a flexible calendar window, not a fixed daily work schedule.

### Milestone tracker

| Milestone | Deliverable / scope | Estimated focused effort | Status |
|---|---|---:|---|
| M1 — Foundation and Configuration | Minimal Next.js + TypeScript frontend, Python + FastAPI backend, environment/configuration baseline, health endpoint, local run instructions, and initial manual verification. | Completed | Accepted — 2026-12-27 |
| M2 — ModelClient and Groq Chat API | Implement the provider-independent `ModelClient` contract, the approved Groq adapter for `openai/gpt-oss-120b`, and the initial basic chat API path. Keep provider-specific details inside the adapter; apply the already approved timeout, bounded retry, and error/output handling policies. | 2–4 focused working days | Proposed — not started |
| M3 — PostgreSQL and Persistent Conversations | Add local PostgreSQL, SQLAlchemy 2.0 / Psycopg 3, Alembic migrations, and durable conversation/message history. Define and review the detailed schema, transaction boundaries, idempotency, and generation lifecycle before implementation. This is chat-history persistence, not cross-chat memory or RAG. | 4–7 focused working days | Proposed — not started |
| M4 — Frontend Chat Experience | Build the chat interface and connect it to the backend APIs: create/list/open conversations, send messages, loading/error states, and retry behaviour within the approved Step 1 scope. | 3–5 focused working days | Proposed — not started |
| M5 — Integration, Verification, and Public Artifact | Verify end-to-end frontend/backend/database/model workflows, fix demonstrated issues, record automated and manual test evidence, prepare README and a short demo, and begin real-work validation. | 3–5 focused working days, plus the 1–2-week real-use validation window | Proposed — not started |

**Estimated remaining build effort:** 12–21 focused working days for M2–M5, excluding the separate 1–2-week real-use validation window. This is a rough planning range and may change after detailed design or implementation evidence.

### Milestone execution record

For each milestone, track:

- Planned start / target window (flexible; no fixed daily schedule required).
- Actual start and completion dates.
- Estimated versus actual focused effort.
- Individual tasks and status: Not Started / In Progress / Blocked / Done.
- Owner: Ayush / ChatGPT (planning and review) / Antigravity (approved implementation execution).
- Dependencies and blockers.
- Relevant source-repository commits and test/manual-verification evidence.
- Acceptance decision by Ayush.

### Current Step 1 position and next action

- M1 — Foundation and Configuration: **accepted and closed** on 2026-12-27. Its approval is recorded in `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone1_FoundationAndConfiguration.md`.
- M2–M5: planning estimates and milestone outlines are **accepted for roadmap planning**, but each remains proposed and not authorized for implementation.
- Step 1 overall remains in progress.
- **Next action:** prepare the detailed M2 scope, task breakdown, and acceptance criteria for Ayush's review and explicit approval before implementation.

## Planning and change-control notes

- The estimates above reflect Ayush's stated typical availability of 5–6 hours when available, while allowing for shorter or longer sessions. They are not a commitment to work every day.
- Do not assign artificial calendar due dates to future Steps 2–7. Refine their milestones and estimates as each step approaches and its requirements are understood.
- If a milestone estimate changes materially, record the reason and revised range here.
- Keep implementation evidence and formal approvals in their appropriate existing records; this roadmap is the execution overview, not a replacement for those records.
