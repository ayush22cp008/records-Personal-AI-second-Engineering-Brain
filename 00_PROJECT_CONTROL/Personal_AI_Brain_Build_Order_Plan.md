# Personal AI Engineering Brain — Build Order Plan

## How to use this file

Upload this file together with `Personal_AI_Engineering_Brain_Capability_Roadmap.md` at the start of a new chat.

- The **Roadmap** says *what* capabilities exist and why.
- This **Plan** says *in what order* to build them and *when a step counts as done*.

Opening prompt for a new chat:

> Read both files. My current step is in the Progress Tracker. Help me with that step only. Be direct and honest, challenge my decisions, and reply in Hinglish.

---

## Core rules

1. **One step at a time.** Do not start the next step until the current step's "Done when" is true.
2. **Use it daily.** Every step must be something I actually use on my own web-dev work before moving on.
3. **Measure before claiming improvement.** No capability counts as working without evidence (a log, a test, a before/after).
4. **End every step with a public artifact.** A short demo, README or write-up on GitHub, so there is always something to show.
5. **Models and tools stay replaceable.** No step may hard-depend on one provider.
6. **Free-first, paid-when-justified** (from the Roadmap cost strategy).
7. **Security checks are deterministic code**, not LLM judgment. An LLM can be prompt-injected; a permission check in code cannot.
8. **Positioning:** this is an AI engineering brain *for web development*, not a general AI platform.

---

## Known industry problems and where this plan answers them

| Problem | Where it is addressed |
|---|---|
| Hallucination | Step 3 (Evaluation), Step 4 (independent Review Agent), RAG provenance in Step 2 |
| No real long-term memory | Step 2 (Memory + RAG) — main differentiator |
| Errors compounding in long tasks | Step 6 (Runtime: retries, limits, recovery) with Step 3 evaluation |
| Sycophancy / agreeing with me | Step 4 (Review Agent independent of my history, must argue the opposite side) |
| Weak reasoning on new problems | Cannot be solved by this project; depends on the underlying model |
| Prompt injection | Step 5 (Tool Control Plane + Security, deterministic permissions) |

Known gap to keep in mind: a brain that learns from my history can also copy my mistakes. The independent Review Agent exists to counter that.

---

## Build order

### Step 1 — Personal Coding Partner
- One model + my preferences and coding standards + basic chat.
- **Done when:** I use it daily for real web-dev work for at least 1–2 weeks.
- **Artifact:** README + short demo.

### Step 2 — Memory + RAG
- Store projects, architecture decisions, bugs, failed approaches, successful fixes, lessons.
- Each memory has: importance, relevance, confidence, provenance. Selective, not store-everything.
- Basic consolidation and contradiction detection.
- **Done when:** it correctly recalls an old decision or bug from a past project, and shows where that memory came from.
- **Artifact:** demo of recall across two different projects.

### Step 3 — Evaluation (small version)
- Log every task: completed or not, correct or not, did I correct it, cost, latency.
- **Done when:** I can look at the logs and say whether Steps 1–2 improved things.
- **Artifact:** simple evaluation report.

### Step 4 — Coding Agent + Review Agent
- Coder Agent writes code; Review Agent challenges it.
- Review Agent must be independent of my history and give the strongest argument against my decision.
- **Done when:** the Review Agent catches real problems and disagrees with me at least sometimes, with good reasons.
- **Artifact:** example where it pushed back and was right.

### Step 5 — Tool Control Plane + Security
- Central registry of tools with permissions and risk levels.
- Permission and risk checks implemented in plain code.
- Prompt-injection and dangerous-operation guards before agents get GitHub, terminal, database or browser access.
- **Done when:** an agent cannot use a tool outside its permissions, proven by tests.
- **Artifact:** security test results.

### Step 6 — Manager + Multi-Agent, Observability, Runtime
- AI Manager selects agents, models and tools per task (not every agent for every task).
- Agent Control Plane, Agent Runtime/Harness (state, retries, limits, sandbox, audit), Observability.
- **Done when:** one request is routed through multiple agents and I can trace every step.
- **Artifact:** architecture diagram + traced run.

### Step 7 — Advanced and future capabilities (one at a time, in this order)
1. Experiment Engine
2. Architecture Health Monitor and Architecture Proposals
3. Continuous Project Awareness
4. Unified Knowledge Graph
5. Multi-Agent Negotiation
6. Causal Memory
7. Long-Horizon Reasoning
8. Engineering Judgment Model
9. Architecture Simulator / Digital Twin
10. Personal Cognitive Model (least proven; research shows personal "twins" often predict people no better than a generic profile)
11. Personal AI OS

Each item here gets its own "Done when" and artifact, written before starting it.

---

## Progress tracker (update this at the end of every session)

| Step | Status | Notes |
|---|---|---|
| 1. Personal Coding Partner | In progress | Milestone 1 foundation accepted on 2026-12-27; overall Step 1 completion gate (daily use for real web-dev work for 1–2 weeks + README/demo artifact) remains open. |
| 2. Memory + RAG | Not started | |
| 3. Evaluation (small) | Not started | |
| 4. Coding + Review Agent | Not started | |
| 5. Tool Control Plane + Security | Not started | |
| 6. Manager + Multi-Agent + Runtime | Not started | |
| 7. Advanced / Future | Not started | |

**Current step:** Step 1 — Personal Coding Partner.

**Last session summary:** Milestone 1 (Foundation and Configuration) was implemented, reviewed, tested, and explicitly accepted by Ayush on 2026-12-27. The approval is recorded in `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone1_FoundationAndConfiguration.md`. Step 1 remains in progress overall.

**Next action:** Define and present the next scoped milestone within Step 1 for Ayush's approval. Do not start implementation until the scope and acceptance criteria are approved.
