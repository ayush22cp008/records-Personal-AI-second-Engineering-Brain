# Personal AI Engineering Brain — Project Decision Record

**Record updated:** 28 December 2026  
**Status:** Step 1 — M1 and M2 accepted; overall Personal Coding Partner step remains in progress pending daily-use and public-artifact gates.  
**Current build step:** Step 1 — Personal Coding Partner.

## 1. Purpose and relationship to the project's source documents

This record captures agreed decisions, implementation constraints, current status, and the next authorized action. It must remain aligned with these project documents:

1. **Master Vision & Build Strategy** — primary long-term vision and original six development phases.
2. **Capability Roadmap & Future Direction** — capability scope, purpose, and distinction between capabilities to build now, start simply, and reserve for the future.
3. **Build Order Plan** — authoritative implementation sequence, step completion gates, daily-use requirement, and public-artifact requirement.

These documents have distinct roles and must not silently replace or contradict one another:

- The Master Vision defines the destination.
- The Capability Roadmap defines the capability landscape.
- The Build Order Plan determines the order in which capabilities are implemented and when a step is considered complete.
- This Decision Record records the decisions and tracks the current state.

**Conflict-resolution rule:** Follow the Master Vision for the overall purpose, the Capability Roadmap for intended capabilities and future direction, and the Build Order Plan for implementation order and step exit criteria. A capability marked "Build now" in the Roadmap is in the intended near-term scope; it does not authorize skipping earlier steps in the Build Order Plan. If a real conflict is discovered, document it and ask the user before changing a settled requirement.

## 2. Project identity and governing constraints

**Project:** Personal AI Engineering Brain.

**Positioning:** An AI engineering brain for the user's web-development work, not a general-purpose AI platform.

**Core goal:** Build a persistent personal AI engineering collaborator that understands the user's projects, decisions, knowledge, goals, tools, and history; helps plan, code, test, review, and learn from evidence; and operates under controlled human supervision.

Governing constraints from the Build Order Plan and Capability Roadmap:

1. Build one step at a time. Do not begin the next build step until the current step's "Done when" condition is met.
2. Use each delivered capability on real web-development work before moving forward.
3. Measure before claiming improvement. Working behavior requires evidence such as logs, tests, or before/after results.
4. End every build step with a public artifact, such as a README, short demo, or write-up on GitHub.
5. Keep models and tools replaceable; do not hard-depend on one provider.
6. Follow **free-first, paid-when-justified**. A paid service must solve a demonstrated limitation.
7. Security checks and permissions must be enforced by deterministic application code, not entrusted to LLM judgment.
8. Keep the user as final decision-maker for high-impact changes, including production deployment and architectural changes.
9. Build the foundation before advanced autonomy. Do not add technology merely because it is fashionable.
10. Preserve working functionality while evolving the architecture.

## 3. Current V1 model decision

**Selected initial model for Step 1: GPT-OSS 120B (`openai/gpt-oss-120b`) through Groq.**

The user has selected GPT-OSS 120B as the initial model candidate after reviewing the existing benchmark evidence and checking Groq account/project configuration. This is the Step 1 model choice, not a permanent commitment to Groq or a claim that the application integration is already tested. The provider-independent `ModelClient` boundary remains required.

| Candidate | Status | Decision |
|---|---|---|
| GPT-OSS 120B (`openai/gpt-oss-120b`) — Groq | Selected initial Step 1 model | Operational configuration checked; proceed to privacy check and minimal integration. |
| Qwen 3.8 27B — Groq | Secondary / revisit later | Preserve benchmark history; reconsider if checks or new evidence justify it. |
| Gemma 4 31B — Google AI Studio | Deferred; evaluation incomplete | Not a completed benchmark and not formally rejected. |

### Benchmark handling

- Preserve original benchmark JSON/CSV files and manual review notes as historical evidence.
- Do not overwrite benchmark runs or retroactively change their scores.
- Treat scores and latency observations as evidence from the tested conditions, not a guarantee of production behavior.
- Do not restart or expand the benchmark without a specific evidence-based reason.
- Preserve the existing benchmark results; do not restart the benchmark without new evidence.
- Groq operational configuration has been checked as recorded in Section 10. Groq Data Controls / Zero Data Retention was subsequently verified on 2026-12-26, and the M2 application-level integration was implemented, tested, accepted, and merged on 2026-12-27. See Sections 15–16 and the M2 implementation report.

## 4. Selected technology direction

These are selected technology directions for the project, subject to the staged implementation sequence below.

| Area | Selected direction |
|---|---|
| Frontend | Next.js + TypeScript |
| Backend | Python + FastAPI |
| Agent orchestration | LangGraph |
| Database | PostgreSQL + pgvector |
| Orchestration style | Hybrid: LLM-assisted planning/coordination with deterministic application controls |
| Model integration | Provider-independent `ModelClient` abstraction |
| Initial model usage | One shared LLM |
| Model routing | No per-agent or dynamic model routing in V1 |
| Initial model access | Hosted model API for the initial implementation |
| Cost strategy | Free-first; zero recurring inference-spend target where practical |

The technology choices define the intended stack; they do not mean all components must be introduced in Build Step 1. Introduce infrastructure only when the current build step needs it.

## 5. Architecture decisions and boundaries

These are agreed architectural principles. They must not be described as implemented or tested until supported by code and evidence.

### 5.1 Provider-independent ModelClient

Agents and application services should use a project-level `ModelClient` interface rather than depending directly on Groq-specific request code. Start with one configured model and keep the provider boundary replaceable.

The minimal contract should be defined when required for Step 1 integration. Do not over-engineer multi-provider abstractions before there is a working use case.

### 5.2 One shared model in V1

Use one configured LLM for the initial system and all agents introduced in V1. Do not add model routing, per-agent model selection, or multi-model orchestration in V1.

### 5.3 Hybrid orchestration

LLM reasoning may help interpret goals, propose plans, and coordinate work as the relevant build steps are reached. Deterministic application logic must own validation, permissions, risk checks, execution limits, and security-sensitive decisions.

### 5.4 Controlled Tool Gateway

Agents must not gain unrestricted direct access to tools. Tool access is to be mediated by a controlled gateway that validates tool identity, arguments, permissions, and execution policy. The gateway is introduced in Build Step 5, not pulled forward into Step 1 unless a narrowly scoped requirement is demonstrated.

### 5.5 Application Memory versus LangGraph checkpoints

- **Application Memory** stores durable application-level knowledge, user/project context, decisions, lessons, and history.
- **LangGraph checkpoints** persist graph execution state for workflow continuity and resumption.

They are separate responsibilities. Durable Memory + RAG are built in Step 2; graph checkpointing/runtime concerns are introduced when the relevant orchestration/runtime step requires them.

### 5.6 Agent Registry and Agent Control Plane

Agent definitions and capabilities should ultimately be managed through a controlled registry/control plane rather than scattered hard-coded calls. Build this when the multi-agent stage requires it; do not build a premature control plane for the initial single-model coding partner.

### 5.7 Human approval

Production deployment requires explicit human approval. The system may prepare or recommend deployment, but cannot independently authorize production release. High-impact architecture or self-modification proposals also remain subject to user decision.

### 5.8 Independent Review

The Review Agent introduced in Step 4 must be independent of the user's stored history for its review role and must present the strongest evidence-based counterargument to the proposed change. It should not simply agree with the user or the Coder Agent.

## 6. Authoritative implementation order and progress

The **Build Order Plan is the source of truth for implementation order**. The Capability Roadmap describes the capabilities the project is intended to grow into; its "Build now" labels do not override these gates.

| Build step | Scope | Status |
|---|---|---|
| 1 | Personal Coding Partner | **Current — In progress; M1 and M2 accepted; broader Step 1 completion gate pending** |
| 2 | Memory + RAG | Not started |
| 3 | Evaluation (small version) | Not started |
| 4 | Coding Agent + independent Review Agent | Not started |
| 5 | Tool Control Plane + Security | Not started |
| 6 | Manager + Multi-Agent, Observability, Runtime | Not started |
| 7 | Advanced/future capabilities, one at a time | Not started |

### Step 1 — Personal Coding Partner (CURRENT)

**Scope**
- One model.
- Basic chat for real web-development work.
- Apply the user's preferences and coding standards.
- Use the provider-independent model boundary.
- Keep the implementation small and useful; do not prematurely introduce multi-agent orchestration, a full memory system, advanced evaluation, or unrestricted tools.

**Done when**
- The user has used it daily for real web-development work for at least 1–2 weeks.

**Required public artifact**
- README and short demo.

**Current state (26 December 2026)**
- Step 1 application implementation has not started; the work so far is model selection and provider/account verification.
- GPT-OSS 120B (`openai/gpt-oss-120b`) through Groq is selected as the initial Step 1 model.
- Groq organization base limits and Default Project model/limit configuration have been checked; see Section 10.
- The account dashboard shows successful requests and some HTTP 429 responses during a short burst, plus $0.02 recorded on-demand usage. The specific 429 cause is not yet established.
- Groq Data Controls / Zero Data Retention configuration has not yet been checked.
- Next: verify Data Controls, then define only the minimal Step 1 `ModelClient` contract and begin the basic Personal Coding Partner implementation.

### Step 2 — Memory + RAG

**Scope**
- Store useful project history: projects, architecture decisions, bugs, failed approaches, successful fixes, and lessons.
- Memories should include importance, relevance, confidence, and provenance.
- Selective storage, basic consolidation, and contradiction detection.
- Retrieve relevant knowledge with source/provenance rather than injecting the entire knowledge base into every prompt.

**Done when**
- The system correctly recalls an old decision or bug from a past project and shows where the memory came from.

**Required public artifact**
- Demo of recall across two different projects.

### Step 3 — Evaluation (small version)

**Scope**
- Log each task's completion/correctness, user corrections, cost, and latency.
- Use evidence to assess whether Steps 1–2 improve the workflow.

**Done when**
- The user can inspect the logs and judge whether Steps 1–2 improved things.

**Required public artifact**
- Simple evaluation report.

### Step 4 — Coding Agent + Review Agent

**Scope**
- Coder Agent writes code.
- Independent Review Agent challenges the implementation and gives the strongest argument against the proposed decision, with reasons.
- Review must not be biased toward agreeing with the user's stored history.

**Done when**
- The Review Agent catches real problems and sometimes disagrees with the user for good reasons.

**Required public artifact**
- Example where the Review Agent pushed back and was right.

### Step 5 — Tool Control Plane + Security

**Scope**
- Central tool registry with permissions and risk levels.
- Permission/risk checks implemented in ordinary deterministic code.
- Prompt-injection and dangerous-operation guards before GitHub, terminal, database, browser, or other tools are made available to agents.
- Controlled Tool Gateway.

**Done when**
- An agent cannot use a tool outside its permissions, proven by tests.

**Required public artifact**
- Security test results.

### Step 6 — Manager + Multi-Agent, Observability, Runtime

**Scope**
- AI Manager selects only the agents, workflows, and tools needed for a task; it must not run every agent for every request.
- Agent Control Plane/registry.
- Agent Runtime/Harness: execution state, retries, limits, sandboxing, recovery, and audit.
- Observability for agent execution, tool calls, inputs/outputs, failures, retries, latency, token usage, cost, outcomes, and approvals.
- LangGraph orchestration and checkpointing as required by the workflows.

**Done when**
- One request is routed through multiple agents and every step can be traced.

**Required public artifact**
- Architecture diagram and traced run.

### Step 7 — Advanced and future capabilities

Implement one capability at a time, in this order from the Build Order Plan:

1. Experiment Engine.
2. Architecture Health Monitor and Architecture Proposals.
3. Continuous Project Awareness.
4. Unified Knowledge Graph.
5. Multi-Agent Negotiation.
6. Causal Memory.
7. Long-Horizon Reasoning.
8. Engineering Judgment Model.
9. Architecture Simulator / Digital Twin.
10. Personal Cognitive Model.
11. Personal AI OS.

Each item must receive its own scope, "Done when" condition, and public artifact before implementation begins. The Personal Cognitive Model is least proven and must not be treated as a near-term commitment.

## 7. Capability Roadmap alignment

The following mapping connects the Roadmap to the ordered Build Plan. It is a sequencing guide, not permission to skip steps.

| Roadmap capability | Build-plan placement / treatment |
|---|---|
| AI Manager | Step 6; do not build the full manager in Step 1 |
| Memory | Step 2 |
| RAG | Step 2 |
| Multi-Agent System | Step 6, after the single-agent/coding foundations |
| Security Agent | Security capability in Step 5 and later multi-agent integration; deterministic security controls are mandatory |
| Agent Control Plane | Step 6 |
| Tool Control Plane | Step 5 |
| Agent Runtime / Harness | Step 6 |
| Evaluation | Step 3 initially; expand as later capabilities are added |
| Observability | Step 6; collect only the minimal logs needed for earlier steps and Step 3 evaluation |
| Experiment Engine | Step 7.1 |
| Architecture Proposals | Basic proposal capability in Step 7.2; advanced evolution later |
| Architecture Health Monitor | Basic monitor in Step 7.2; advanced evolution later |
| Continuous Project Awareness | Step 7.3 |
| Multi-Agent Negotiation | Step 7.5 |
| Unified World / Personal / Project Knowledge Graph | Foundation when justified by Step 2 memory/RAG; expanded capability in Step 7.4 |
| Personal Cognitive Model | Step 7.10, future and least proven |
| Causal Memory | Step 7.6 |
| Architecture Simulator / Digital Twin | Step 7.9 |
| Long-Horizon Reasoning | Step 7.7 |
| Engineering Judgment Model | Step 7.8 |
| Personal AI OS | Step 7.11, ultimate direction |

### Important sequencing interpretation

The Roadmap's "Build now" means the capability belongs in the planned system, not that every capability must be implemented immediately. The Build Order Plan deliberately stages foundational value and validation first. For example, the Roadmap includes AI Manager and multi-agent capabilities, but the Build Plan first requires a daily-use Personal Coding Partner, then Memory + RAG, then Evaluation, then Coding/Review, then deterministic Tool Security, and only then the full Manager/Multi-Agent/Runtime stage.

Do not expand Step 1 into the full target architecture.

## 8. Industry problems the build sequence is intended to address

Retain the Build Order Plan's problem-to-step mapping:

| Problem | Planned response |
|---|---|
| Hallucination | Step 3 Evaluation, Step 4 independent Review Agent, and Step 2 RAG provenance |
| No real long-term memory | Step 2 Memory + RAG |
| Errors compounding in long tasks | Step 6 Runtime retries, limits, and recovery, supported by Step 3 evaluation |
| Sycophancy / simply agreeing with the user | Step 4 independent Review Agent that argues the opposite side |
| Weak reasoning on new problems | Not solved by this project alone; depends on the underlying model |
| Prompt injection | Step 5 Tool Control Plane and deterministic security permissions |

Known limitation: a system that learns from the user's history could also repeat the user's mistakes. The independent Review Agent is intended to counter this.

## 9. Cost strategy

Follow **FREE-FIRST, PAID-WHEN-JUSTIFIED**.

Prefer free/open-source/local components where practical, including PostgreSQL/pgvector, open-source agent tooling, MCP, Docker, OpenTelemetry, Git, GitHub Free where sufficient, and self-built evaluation/memory/security policies where appropriate.

Free tiers and quotas (including Groq and hosting/database providers) must be verified rather than assumed. A paid provider is acceptable only when it solves a demonstrated limitation. Keep providers and tools replaceable.

## 10. Current pending decisions and verification

### Step 1 — model/provider verification status
**Verified from the user's Groq dashboard transcription:**
- The Default Project allows `openai/gpt-oss-120b` and no other model is currently allowed.
- The Default Project has no custom rate-limit overrides and inherits the organization base limits.
- GPT-OSS 120B organization limits: 10 requests/minute, 100 requests/day, 8,000 tokens/minute, and 200,000 tokens/day.
- The dashboard recorded successful HTTP 200 responses and HTTP 429 responses during a short burst of activity.
- The usage/cost dashboard recorded $0.02 for `openai/gpt-oss-120b - on_demand` on 24 December 2026 UTC. This is recorded usage cost; it does not by itself establish whether a payment has been collected.
- The dashboard's aggregate chart thresholds (approximately 300 requests and 240K tokens, as transcribed by the user) must not be mistaken for the actual model limits shown on Organization Limits.
- The precise cause of the 429 responses is unknown. Potential causes include a per-minute request/token limit or another applicable provider constraint; do not claim a specific cause without the response details.
- The Project Limits page confirms that only GPT-OSS 120B is allowed and that there are no project-specific rate-limit overrides.

**Still pending:**
- Groq Data Controls / Zero Data Retention was verified on 2026-12-26; see the project status record.
- M2 implemented the provider-independent `ModelClient`, Groq adapter, configuration, bounded timeout/retry behavior, and development-only integration route. Ayush reported 48 passing tests (one non-blocking warning) and a successful real Groq HTTP 200 request; M2 was accepted and merged on 2026-12-27.
- Step 1's remaining completion gate is real daily use for 1–2 weeks on web-development work plus the required public README/demo artifact.

**Decision:** Keep GPT-OSS 120B as the initial Step 1 model. The observed 429 responses are a client-side resilience/rate-pacing concern, not sufficient evidence to reject the model. Do not switch to Qwen or restart benchmarking without new evidence.

### To define only when the relevant build step approaches
- Minimal `ModelClient` request/response contract, errors, timeout/retry policy, and configuration for Step 1.
- Memory schema, write/retrieval policy, retention, provenance, consolidation, and contradiction handling for Step 2.
- Evaluation event schema and report for Step 3.
- Coder/Review agent contracts for Step 4.
- Tool Gateway API, permission model, argument validation, audit logging, and approval flow for Step 5.
- Agent registry/control-plane contracts, manager routing, runtime, checkpoint lifecycle, and observability design for Step 6.
- Individual scope, acceptance criteria, and artifact for each Step 7 capability.

Do not prematurely finalize all later-step implementation details. Define them when evidence and the active step require them.

## 11. Explicit non-goals for the current step

Until Step 1 is complete, do not:
- build the full AI Manager;
- build the multi-agent system or agent registry/control plane;
- implement the complete Tool Control Plane or broad tool access;
- build the durable Memory + RAG subsystem;
- build advanced evaluation or observability platforms;
- implement autonomous self-improvement, architecture simulation, or Personal AI OS capabilities;
- introduce model routing or multiple model choices per agent;
- add infrastructure without a current-step need.

A narrow technical prerequisite is allowed only when it is necessary to complete Step 1 and does not silently expand its scope.

## 12. Current progress tracker

| Step | Status | Notes |
|---|---|---|
| 1. Personal Coding Partner | **In progress — current step** | M1 and M2 accepted; M2 merged into `main`. Remaining: 1–2 weeks of daily real web-development use and public README/demo artifact. |
| 2. Memory + RAG | Not started | Wait for Step 1 completion. |
| 3. Evaluation (small) | Not started | Wait for Step 2 completion. |
| 4. Coding + Review Agent | Not started | Wait for Step 3 completion. |
| 5. Tool Control Plane + Security | Not started | Wait for Step 4 completion. |
| 6. Manager + Multi-Agent + Runtime | Not started | Wait for Step 5 completion. |
| 7. Advanced / Future | Not started | One capability at a time after Step 6. |

**Current step:** Step 1 — Personal Coding Partner.  
**Last session summary (26 December 2026):** Aligned this record with the Capability Roadmap and Build Order Plan. Selected GPT-OSS 120B (`openai/gpt-oss-120b`) on Groq for initial Step 1 use. Confirmed organization limits (10 RPM, 100 RPD, 8K TPM, 200K TPD), Default Project's allowed-model list (GPT-OSS 120B only), and inheritance of organization limits with no project overrides. Dashboard transcription shows HTTP 200 and 429 responses during a short burst and $0.02 recorded on-demand usage on 24 December UTC. The cause of 429 remains unknown. Data Controls/ZDR and application integration remain unverified.  
**Next action:** Check Groq Data Controls/ZDR. Then define the minimal Step 1 `ModelClient` contract and start implementation. Do not start Step 2 or introduce later-step infrastructure.

## 13. Decision/change history

- **24 Dec 2026:** Initial architecture and model-evaluation baseline established; Qwen 3.8 27B was a provisional front-runner while evaluation continued.
- **25 Dec 2026:** GPT-OSS 120B on Groq became the current V1 model candidate; Qwen 3.8 27B retained as secondary; Gemma 4 31B deferred due to incomplete evaluation. Existing architecture direction was preserved.
- **26 Dec 2026:** Consolidated architecture decisions, provisional model status, pending checks, and implementation status.
- **26 Dec 2026:** Aligned this record with the Capability Roadmap and Build Order Plan. Clarified that the Build Order Plan governs implementation sequence; mapped roadmap capabilities to build steps and documented explicit Step 1 non-goals.
- **26 Dec 2026:** Selected GPT-OSS 120B on Groq as the initial Step 1 model after reviewing account evidence. Recorded organization limits (10 RPM, 100 RPD, 8K TPM, 200K TPD), Default Project's GPT-OSS-only model allowlist, and inherited limits with no project overrides. Added dashboard observations: HTTP 200 and 429 activity and $0.02 on-demand usage on 24 Dec UTC. Kept the 429 cause unresolved and recorded Groq Data Controls/ZDR as pending. Step 1 verification/planning is in progress; application implementation has not started.

## 14. Final operating rule

**Build the right system in the right order.** The vision defines what the Brain may eventually become; the roadmap defines the capabilities; the build plan controls the sequence; and this record prevents decisions, scope, and progress from drifting. No step is complete without its stated evidence and public artifact. The user remains the final decision-maker.


## 15. M2 completion and acceptance — 27 December 2026

**Milestone 2 — ModelClient and Groq Integration: ACCEPTED / CLOSED.**

Ayush explicitly accepted M2 in Chat 2 on 2026-12-27 after the real local Groq integration request succeeded. He confirmed satisfaction with the result and accepted the remaining criteria based on the recorded evidence.

- All acceptance criteria M2-AC1 through M2-AC11 are accepted.
- Automated backend suite: Ayush-reported **48 passed, 1 non-blocking warning**.
- Real local Groq request: Ayush-reported Swagger request to `POST /api/v1/dev/model-check` returned **HTTP 200 OK**, using `openai/gpt-oss-120b`, with `finish_reason: "stop"` and normalized answer/usage metadata.
- Direct source review covered ModelClient/provider separation, Groq adapter isolation, settings, retry/error/output behavior, development-only route guard, and approved scope.
- Detailed criterion-by-criterion evidence and attribution: `03_IMPLEMENTATION/implementation_reports/Chat2_Node1_ImplementationReport_Milestone2_ModelClientAndGroqIntegration.md`.
- Formal acceptance: `06_APPROVALS/approved/Chat2_Node1_Acceptance_Step1_Milestone2_ModelClientAndGroqIntegration.md`.

**Scope boundary:** M2 acceptance closes only M2. Overall Step 1 remains in progress until its daily-use requirement (1–2 weeks of real web-development work) and public artifact are satisfied. No merge, deployment, or M3 implementation is authorized by this acceptance; M3 requires separate explicit approval.

**Next authorized action:** Review the next build-order milestone and prepare its scope/approval. Do not begin M3 implementation until Ayush explicitly approves it.


## 16. M2 merge verification — 27 December 2026

Ayush merged the already accepted M2 feature branch into the source repository's `main` branch through GitHub PR #1:

- **PR:** https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/pull/1
- **Title:** M2: ModelClient and Groq Integration
- **State:** closed and merged.
- **Base branch:** `main` (pre-merge SHA `33e169a948d0f9795b349e95b4824f20562c3bfb`).
- **Head branch:** `feat/m2-modelclient-groq` (head SHA `64e200f0abeb9368ec6157de39e75a1477b151a0`).
- **Merge commit:** `16d537d48ff1f7b8b7c4e62734b120914874b994`.
- **Scope:** 7 commits, 18 changed files, 1,326 additions, 10 deletions.

Post-merge comparison showed `main` ahead of the feature branch by one commit and not behind it. Direct GitHub fetch from `main` confirmed the M2 Groq adapter and development-only model-check route are present. No GitHub Actions workflow runs were returned for the merge commit; therefore, no post-merge CI success is claimed. The local 48-test result and real Groq HTTP 200 remain Ayush-reported evidence from before merge.

**Current state:** M1 accepted/closed; M2 accepted/closed/merged; overall Step 1 still in progress. The remaining Step 1 gates are 1–2 weeks of daily use on real web-development work and the public README/demo artifact.

**Authorization boundary:** The M2 merge does not authorize deployment or M3 implementation. Before M3, prepare and review its scope/plan and obtain Ayush's explicit approval. Do not begin M3 implementation before that approval.


## 17. M3 acceptance criteria finalized — 27 December 2026

Ayush finalized the M3 scope decisions in Chat 2:
- Conversation deletion: excluded (neither soft delete nor permanent delete).
- Conversation listing: metadata only; no message preview/content.
- LLM context: current user message only; prior conversation messages are not sent to Groq in M3.
- Additional requirements: none.

The resulting 12-criterion acceptance contract is recorded in `03_IMPLEMENTATION/plans/Chat2_Node1_M3_AcceptanceCriteria_PostgreSQLPersistentChat.md`. It covers PostgreSQL configuration, SQLAlchemy separation, Alembic migrations, conversation/message persistence, API contract, persistence-first lifecycle, retry, concurrency/duplicate protection, safe errors/privacy, testing, and scope discipline.

**Clarification:** M3 is a milestone within Step 1 — Personal Coding Partner. It does not waive Step 1's separate daily-use and public-artifact completion gates. M3 acceptance criteria are finalized, but the detailed implementation plan and Ayush's explicit implementation approval are still required. No M3 implementation, merge, or deployment is authorized by this criteria decision.


## 18. M3 implementation plan prepared — 27 December 2026

A detailed draft implementation plan was prepared and saved at `03_IMPLEMENTATION/plans/Chat2_Node1_M3_ImplementationPlan_PostgreSQLPersistentChat.md` (records commit `85e817977cf8ff8c5499d52debde1e1ab29a3b86`). It is based on direct inspection of the source repository's merged M2 `main` baseline and maps M3-AC1 through M3-AC12.

The plan specifies synchronous SQLAlchemy (matching the existing synchronous ModelClient), Alembic/PostgreSQL/Psycopg, Conversation and Message schema, metadata-only list and history retrieval APIs, persistence-first `POST /api/v1/chat`, retry of existing failed user messages, short transactions outside provider calls, atomic claims, generation attempt fencing, a unique assistant-response constraint, staged implementation gates, PostgreSQL-specific integration/concurrency tests, and manual verification.

Open design review points are explicitly listed: local PostgreSQL version/setup, dependency compatibility, final response/error mapping, processing lease duration, exact PostgreSQL constraints, and pagination/message_count. The settled user decisions remain unchanged: no deletion, metadata-only listing, and current-message-only LLM context.

**Authorization:** This is a draft for Ayush's review only. M3 implementation is NOT AUTHORIZED / NOT STARTED. No source-code changes, dependency installation, local DB setup, source commits/pushes, merge, or deployment were performed or authorized by this plan.


## 19. M3 Claude review corrections and approved recovery scope — 27 December 2026

Ayush reviewed Claude's static review and explicitly approved the one proposed scope expansion: M3 recovery may reclaim a user message that remains PENDING for at least 30 seconds after its persistence commit. This addresses the crash/database-failure window between committing PENDING and claiming PROCESSING. Recovery is user-triggered through the existing retry endpoint; it does not introduce a background worker or automatic retry loop.

The M3 acceptance criteria and implementation plan were revised to incorporate this approval and all four Claude findings:

1. **Stale PENDING recovery:** AC8 now permits atomically claiming a PENDING message at least 30 seconds old, without inserting another user row. FAILED retry remains immediately eligible; stale PROCESSING recovery remains governed by the 150-second lease.
2. **Race-safe completion fencing:** the worker must first conditionally update the user row to COMPLETED only when status is PROCESSING and generation_attempt_id matches. Only a returned row authorizes insertion of the assistant response in the same transaction.
3. **Finalized API contract:** request/response/error schemas, 4,000-character trimmed message validation, 422 validation, and normalized provider/database/not-found/conflict HTTP mapping are specified in the plan.
4. **Database failure and privacy policy:** DATABASE_URL is optional at startup, DB connections are lazy, database-backed routes return safe 503 when unavailable, SQLAlchemy hide_parameters=True is required, and central DB error handling logs only exception class/SQLSTATE without exception strings or tracebacks.

Settled user decisions remain unchanged: no conversation deletion, metadata-only conversation listing, and current-message-only LLM context. Synchronous SQLAlchemy/routes and the existing M2 ModelClient/Groq boundary remain selected. Provider calls remain outside DB transactions; no exactly-once provider-execution claim is made.

The revised plan resolves the design-level review points for API mapping, lease duration, constraint invariants, and pagination/message_count. Local PostgreSQL availability/version and dependency compatibility against the actual local Python runtime remain M3-S0 environment checks.

**Current authorization:** Revised plan is ready for review. M3 implementation remains NOT AUTHORIZED / NOT STARTED until Ayush explicitly approves the revised plan. No source code, dependency installation, database setup, source commit/push, merge, or deployment is authorized by this review approval.


## 20. M3 implementation approval — 27 December 2026

Ayush explicitly approved the revised M3 implementation plan in Chat 2 on 2026-12-27. The formal approval record is `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone3_PostgreSQLPersistentChat.md` (records commit `d98d6db2e8190750fb41cf14a7279bc06fb2ca6a`).

**Authorization state:** M3 implementation is APPROVED TO BEGIN. The first authorized stage is M3-S0: inspect the local source repository and actual Python runtime, verify PostgreSQL installation/version and local setup path, and select dependency versions compatible with the environment. Do not assume PostgreSQL or Docker is installed.

The approved plan and 12 acceptance criteria remain authoritative. Preserve no conversation deletion, metadata-only conversation listing, current-message-only LLM context, stale-PENDING recovery after 30 seconds, stale-PROCESSING recovery after the 150-second lease, attempt-token completion fencing, normalized API errors, and safe database logging.

**Separate authorization boundaries:** This approval does not authorize deployment, merge, or source-code commits/pushes; each requires separate explicit approval. It does authorize beginning implementation work within the approved plan. No implementation, tests, dependency installation, database setup, or source changes are claimed as completed by this approval record.

## 21. M3-S1 local environment setup and SQLAlchemy connection verification — 28 December 2026

**Status:** Local PostgreSQL/dependency environment and SQLAlchemy connection through `backend/.env` are VERIFIED. The database foundation implementation remains in progress; no M3 migrations or tables have been created.

Ayush manually selected PostgreSQL 19.0 on `localhost:5433` as the M3 development database, preserving the separate PostgreSQL 16 installation. The application database is `personal_ai_brain`, owned/used by role `personal_ai_app`. The user successfully authenticated with `psql` and confirmed `current_user = personal_ai_app`, `current_database = personal_ai_brain`, and port `5433`.

Approved dependencies were manually added to `backend/requirements.txt` and installed in `backend/.venv`: SQLAlchemy 2.0.59, Alembic 1.20.1, and Psycopg 3.3.11 (`psycopg[binary]`). Ayush verified the versions and `pip check` returned `No broken requirements found.`

The SQLAlchemy connection failure was diagnosed rather than addressed by resetting the PostgreSQL password. First, a bare `python` command selected the global Python installation and failed with `ModuleNotFoundError: No module named 'psycopg'`; subsequent commands explicitly used `..venvScriptspython.exe`. `psql` authentication succeeded, and dotenv loading confirmed `DATABASE_URL` was present. SQLAlchemy with the `.env` URL then reached PostgreSQL but failed password authentication.

A hidden-password `getpass` test using SQLAlchemy `URL.create()` succeeded against the same database, proving the driver, SQLAlchemy, and PostgreSQL credentials were valid. A `make_url()` comparison showed that username, host, port, and database were correct but the password parsed from `DATABASE_URL` did not match the known-good password. One piped PowerShell here-string diagnostic also exposed a `python-dotenv` automatic path-discovery `AssertionError`; explicitly specifying `load_dotenv('.env')` corrected that diagnostic.

Ayush then manually ran a local correction script that securely prompted for the known-good password, encoded it with `urllib.parse.quote(password, safe='')`, and replaced exactly one `DATABASE_URL` line in `.env`. The final test using the project virtual environment and `load_dotenv('.env', override=True)` returned `SQLAlchemy connection: SUCCESS`, database `personal_ai_brain`, user `personal_ai_app`, and port `5433`.

Detailed chronology, commands, observed failures, root cause, attribution, and remaining work are recorded in `03_IMPLEMENTATION/implementation_reports/Chat2_Node1_M3S1_EnvironmentSetupAndConnectionVerification.md`.

**Root cause:** the password encoded in `DATABASE_URL` did not decode to the password that authenticated through `psql` and direct `URL.create()`; special URL characters must be percent-encoded. The global-Python mismatch and here-string dotenv assertion were separate diagnostic issues.

**Attribution:** Ayush ran all local commands, installed dependencies, configured the database/role and `.env`, and supplied the output. ChatGPT provided diagnostic reasoning and commands. No secrets or full connection URL are stored in the records.

**Next authorized action:** implement the database foundation within M3-S1: optional `DATABASE_URL` application configuration, lazy SQLAlchemy engine/session lifecycle, ORM base and models, Alembic configuration, and initial migration. Then verify the fresh PostgreSQL schema and integration-test setup. No source commit/push, merge, or deployment is authorized by this status update.

## 22. M3-S1 acceptance and Chat 2 closure — 28 December 2026

Ayush explicitly accepted **M3-S1 — Database Foundation and Initial Migration** on 2026-12-28 after reviewing the implementation and verification evidence. The formal acceptance record is `06_APPROVALS/approved/Chat2_Node1_Acceptance_Step1_Milestone3S1_DatabaseFoundationAndInitialMigration.md`.

### Acceptance evidence (user-executed local checks)

- Full backend test suite: **54 passed, 1 warning**.
- Dedicated `tests/test_db_foundation.py`: **6 passed, 1 warning**.
- `git diff --check`: clean.
- Alembic `upgrade head` executed successfully against the isolated PostgreSQL 19 test database `personal_ai_brain_test` at `localhost:5433`; Alembic version verified as `0001_initial`.
- Manual PostgreSQL inspection verified `conversations`, `messages`, their expected columns/nullability, primary/foreign/check constraints, and six indexes, including the partial unique assistant-reply index.
- Health endpoint verified with `DATABASE_URL` removed from the temporary process environment: HTTP 200, `{"status":"ok"}`.
- Final Git review showed expected modified/untracked S1 files, ignored Python cache directories, and no whitespace errors.

### Database separation — do not conflate test and development databases

- PostgreSQL 19.0 remains selected on `localhost:5433`; PostgreSQL 16 remains untouched.
- `personal_ai_brain_test`, owned by `personal_ai_app`, was created specifically for isolated testing and now contains the S1 migration/schema.
- Main development database `personal_ai_brain` was **not migrated** and remains without the M3-S1 application tables. Its migration is a later controlled action; never assume the test migration populated the main database.
- No test data is to be copied into the main database.

### Chat and calendar-day tracking

- Chat 2 was closed by Ayush on 2026-12-28. No further M3-S2 work is to be performed until the next session.
- Node 1 continues; chat closure does not reset the node.
- Project days are counted by calendar date: 2026-12-26 = Day 1; 2026-12-27 = Day 2; 2026-12-28 = Day 3; 2026-12-29 = Day 4. Sessions/chats do not independently increment or reset the day count.
- Next session: Chat 3 / Node 1 / Day 4, resume at M3-S2.

### Current stage state and authorization boundaries

- M1: accepted and closed.
- M2: accepted, closed, and merged.
- M3-S1: accepted and closed.
- M3-S2: next stage; not started/completed. Resume with planning and implementation preparation under the already-approved M3 plan. This note does not represent M3-S2 acceptance or a new scope expansion.
- M3 overall and Step 1 overall remain in progress. Deployment and source-code commit/push/merge remain separately gated by explicit approval.
- All local commands and manual database inspections above were executed by Ayush; ChatGPT provided review and command guidance. No secrets or connection strings are recorded.
