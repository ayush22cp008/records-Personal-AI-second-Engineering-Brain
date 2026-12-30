# DECISIONS

Important project-level decisions for **Personal AI Engineering Brain**.

_Note: This file is the primary project-level decision log. Do not create a separate `PROJECT_DECISION_RECORD.md`._

## M3-S5 consolidated correction approval — 30 December 2026 IST (Chat 4 / Node 1 / Day 5)

- Ayush approved all scoped corrections in one local implementation and regression task, governed by [the approved instruction](../03_IMPLEMENTATION/prompts/Chat4_Node1_Instruction_M3S5_ConsolidatedCorrections.md) (commit `02550ab2b0d1cf3e7a95b558ecd202c64127095f`). This supersedes preliminary S5 review recommendations where they differ.
- Accept valid late provider responses only while the attempt retains ownership; timing limits govern best-effort scheduling and SDK timeout, not hard cancellation. Keep the backend model configurable, with the current approved model unchanged; no model routing or additional models in this task.
- Preserve retry eligibility: PENDING after 30 seconds, PROCESSING after 150 seconds, FAILED immediately, with explicit user-triggered recovery and fencing. Expiration is not an automatic retry, cancellation, or proof of a crash.
- Scope and deferrals are defined by the approved instruction. No source publication, live provider call, main database changes, M3 acceptance or M4 authorized.

## Recorded Decisions

### STEP1-001 — Step 1 product purpose and workflow scope

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The Personal Coding Partner should support Ayush throughout the complete web-development workflow, rather than being narrowly limited to code generation and debugging.
- **Expected workflows:**
  - Understand requirements, unfamiliar code, snippets, functions, components, and program logic.
  - Plan features and discuss implementation approaches before coding.
  - Generate code from specific requirements.
  - Investigate and debug errors using code, logs, and other evidence provided in the conversation.
  - Review code and identify potential issues or improvements.
  - Explain technical concepts while Ayush is working on real projects.
- **Product boundary:** This is a conversational coding partner, not an autonomous coding agent. Repository inspection/modification and terminal execution are not included in Step 1.
- **Existing Step 1 completion gate remains unchanged:** Ayush must use it daily for real web-development work for at least 1–2 weeks.
- **Required public artifact:** README and a short demo.
- **Guardrail:** This approval establishes the product purpose and workflow scope only. Detailed functional requirements, UX, API contracts, implementation milestones, and acceptance tests still need to be defined before Antigravity receives implementation work.

### STEP1-002 — Evidence-based collaborative behaviour

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The coding partner must behave as a collaborative engineering counterpart, not an agreeable answer generator.
- **Expected behaviour:**
  - Explain the decision-relevant rationale behind recommendations, code choices, and proposed approaches.
  - Respectfully identify incorrect assumptions, reasoning, or code from Ayush; explain the issue and support the correction with relevant technical reasoning or evidence.
  - Do not agree merely to please the user. Challenge an approach when technical evidence or sound engineering principles indicate a problem.
  - Accept corrections from Ayush when supported by evidence; acknowledge mistakes and revise the answer or recommendation.
  - Re-examine challenged answers instead of defending an earlier response automatically.
  - Distinguish verified facts, assumptions, uncertainty, and items requiring testing or further evidence.
  - When multiple approaches are valid, explain relevant trade-offs and recommend one based on the stated requirements.
- **Goal:** Converge on the most accurate and practical engineering solution through constructive disagreement and evidence, regardless of which party first proposed it.
- **Transparency boundary:** Provide concise, useful explanations and decision rationale; do not expose private hidden chain-of-thought.
- **Guardrail:** This defines conversational behaviour. It does not authorize autonomous repository access, code changes, or terminal execution in Step 1.

### STEP1-003 — Adaptive explanation depth

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The coding partner should adapt explanation depth to the user's task and learning need rather than using one fixed response style.
- **Expected behaviour:**
  - **Direct:** For simple questions or straightforward tasks, provide the answer with a short, useful explanation.
  - **Detailed:** For engineering decisions, explain the selected approach, why it works, relevant alternatives, and important trade-offs.
  - **Teaching:** When the user is learning a concept or needs deeper understanding, explain step by step with underlying concepts and examples where useful.
  - Select the appropriate depth from the task context, while allowing the user to explicitly request a shorter or deeper explanation.
- **Goal:** Keep routine interactions efficient while providing enough technical reasoning for sound engineering decisions and meaningful learning.
- **Guardrail:** Adaptive explanation depth must remain consistent with the evidence-based collaborative behaviour in STEP1-002. Explanations should provide useful decision rationale, not private hidden chain-of-thought.

### STEP1-004 — Conversation context and cross-conversation continuity sequencing

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; Step 2 — Memory + RAG
- **Decision:** The overall product should eventually support both (A) context within an active conversation and (B) relevant project context carried across separate conversations. These capabilities will be implemented in sequence, not all at once.
- **Step 1 scope:** Implement the basic active-conversation context needed for coherent follow-ups. The partner should use earlier messages in the current conversation, resolve references to previously discussed code/errors/approaches where possible, incorporate user corrections, and ask when essential context is missing rather than inventing it.
- **Deferred to Step 2:** Persistent cross-conversation project memory and retrieval of relevant context in a new conversation belong to the Memory + RAG step. They are not required for Step 1's initial implementation.
- **Sequencing rule:** First build and validate the Step 1 basics. Proceed to Step 2 only after Step 1 works correctly and meets its agreed validation/completion gate; do not expand into persistent memory prematurely.
- **Guardrail:** This decision approves the capability direction and sequencing. Detailed active-history limits, session lifecycle, storage, and context-management implementation remain to be specified.

### STEP1-005 — Local configuration for coding preferences

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Step 1 will load the user's general coding preferences and standards from a simple local configuration file.
- **Configuration intent:** The file will hold general preferences such as code style, naming conventions, preferred practices, and relevant technology preferences. Its exact schema and initial contents will be defined during detailed requirements and implementation planning.
- **Project-specific guidance:** Requirements or conventions that apply only to a particular project can be supplied in the active conversation in Step 1; they do not need to be added to the general preferences file.
- **Deferred capability:** Persistent, searchable preference and project-context memory across separate conversations remains part of Step 2 — Memory + RAG. Step 1's local configuration is a deliberately simple foundation, not a full memory system.
- **Guardrail:** Do not add a database, embeddings, RAG, or automatic cross-conversation retrieval to Step 1 merely to load this configuration.

### STEP1-006 — Simple chat interface with optional workflow starters

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The primary interface will be a normal conversational chat input where the user can ask any web-development question or request. The interface will also offer optional predefined workflow starters:
  - Understand Code
  - Plan Feature
  - Generate Code
  - Debug Error
  - Review Code
- **Interaction rule:** Workflow starters are optional prompts/guides, not separate restricted modes. The user can continue with natural conversation, change direction, or provide additional context at any time.
- **Goal:** Keep the interface flexible and familiar while making common coding workflows easy to start.
- **Guardrail:** The interface remains a conversational coding partner. These starters do not grant repository access, code-editing, or terminal-execution capabilities in Step 1.

### STEP1-007 — Clarification and assumption handling

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The coding partner should avoid both unnecessary clarification questions and unsupported assumptions.
- **Expected behaviour:**
  - If enough information is available, proceed without asking unnecessary questions.
  - If a minor detail is missing, make a reasonable assumption and state it clearly.
  - If an important detail is missing, ask a focused clarification question before proceeding.
  - Never invent unnecessary project structure, code, API behaviour, or test results.
  - During debugging, request relevant code, error logs, or reproduction steps when they are needed to investigate reliably.
- **Goal:** Keep interactions efficient while preventing fabricated project details and conclusions.
- **Guardrail:** Assumptions must be identified as assumptions; do not present them as verified facts. Ask for evidence when it materially affects correctness.

### STEP1-008 — Active conversation history and context budgeting

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Responses should use relevant earlier messages from the active conversation, while operating within a controlled model context/token budget.
- **Expected behaviour:**
  - Include relevant prior messages from the current conversation when preparing a response.
  - Preserve and prioritize important requirements, decisions, code snippets, and user corrections.
  - Manage the amount of conversation history sent to the model so requests remain within the model's context limits.
  - When the full history cannot fit, prioritize the context most relevant to the current request rather than silently implying that omitted history was considered.
  - If essential older context is unavailable or cannot be recovered reliably, ask the user for the missing information.
- **Deferred capability:** Persistent history and retrieval of context across separate conversations remain part of Step 2 — Memory + RAG.
- **Guardrail:** The initial context-budget strategy and selection/truncation rules still need technical specification and testing. Do not claim perfect recall of an arbitrarily long conversation.

### STEP1-009 — Persistent chat session history

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Step 1 will save chat conversations so the user can return to previous sessions.
- **Expected capabilities:**
  - Start a new conversation.
  - Save conversation history.
  - Reopen a previously saved conversation and continue it with its own context.
  - Keep separate conversations' messages and context isolated from one another.
- **Conceptual distinction:** Chat history is a record of conversations. It is not the same as Step 2 memory, which will extract, organize, and retrieve useful knowledge across conversations.
- **Implementation detail pending:** The storage mechanism (local persistence versus a lightweight database) and related lifecycle details will be selected during technical design. This approval does not mandate PostgreSQL or another specific database.
- **Guardrail:** Reopening a conversation should restore that session's own history; it must not silently mix messages from other sessions.

### STEP1-010 — Chat application layout

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Use a familiar ChatGPT-style chat layout.
- **Layout elements:**
  - **Left sidebar:** New Chat action and list of previous conversations.
  - **Main area:** Current conversation messages and assistant responses.
  - **Bottom composer:** Message input and send button.
  - **Top area:** Current conversation title and optional workflow starters.
- **Goal:** Provide a familiar, straightforward interface that supports both starting conversations and returning to saved sessions.
- **Guardrail:** This establishes the high-level layout. Responsive behaviour, detailed visual design, accessibility, loading states, and interaction details remain to be specified during UX design.

### STEP1-011 — Initial backend API direction

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Use a simple FastAPI backend API for chat and conversation management. The frontend communicates with FastAPI; the backend handles model requests and conversation persistence.
- **Initially proposed endpoints:**
  - `POST /chat` — Submit a message and receive the assistant response.
  - `GET /conversations` — List saved conversations.
  - `POST /conversations` — Create a conversation.
  - `GET /conversations/{id}` — Load a conversation and its messages.
  - `DELETE /conversations/{id}` — Delete a conversation.
- **Chat request responsibility:** The chat request should include the conversation ID and the user's new message. The backend retrieves the relevant conversation history; the frontend should not be responsible for supplying the entire history as authoritative context.
- **Rationale:** Centralizing history retrieval and model orchestration in the backend provides a single controlled source for conversation context and avoids trusting a client-supplied transcript as the complete conversation record.
- **Guardrail / pending specification:** These are the approved initial API direction and endpoint responsibilities, not yet a finalized OpenAPI contract. Exact request/response schemas, validation, error formats, status codes, concurrency behaviour, and endpoint naming/details must be specified and tested before implementation.

### STEP1-012 — Model request error handling and reliability

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The application should handle model-provider failures explicitly and provide understandable feedback without corrupting saved conversation history.
- **Expected behaviour:**
  - Show clear, understandable errors when a model API request fails.
  - Retry eligible temporary failures and rate limits within controlled limits.
  - Do not automatically retry invalid requests or authentication failures.
  - Handle request timeouts and empty or incomplete model responses explicitly.
  - Preserve the conversation's existing history when a model request fails; do not store a failed or unsuccessful assistant response as if it were a successful answer.
- **Guardrail / pending specification:** Retry eligibility, retry count, backoff, timeout values, normalized error categories, and exact persistence/rollback behaviour must be defined in the technical design and verified by tests. This decision does not authorize unlimited retries or imply that every provider failure is recoverable.

### STEP1-013 — Step 1 functional testing and validation scope

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Before treating Step 1 as ready for daily use, validate its core conversational workflows, context handling, persistence, configuration, and failure behaviour.
- **Approved test areas:**
  1. Normal coding questions and technical explanations.
  2. Understanding supplied code and maintaining context across multi-message discussions.
  3. Feature planning and code generation from stated requirements.
  4. Debugging using code, logs, and other evidence supplied by the user.
  5. Code review and constructive technical corrections.
  6. Conversation creation, saving, reopening, continuation, and isolation between conversations.
  7. Applying general preferences from local configuration and project-specific instructions supplied in the conversation.
  8. Handling API failures, rate limits, timeouts, and empty or incomplete model responses.
  9. Evidence-based collaboration: challenge incorrect assumptions when warranted rather than agreeing automatically, and incorporate supported user corrections.
- **Validation rule:** Passing these functional tests is necessary but does not by itself complete Step 1. The existing completion gate remains: Ayush uses the system daily for real web-development work for at least 1–2 weeks, followed by the required README and short demo.
- **Guardrail / pending specification:** Individual test cases, fixtures, expected outcomes, severity criteria, and any automated versus manual test split will be defined in the test plan. Do not claim a test passed without recorded execution evidence.

### STEP1-014 — Milestone-based implementation approach

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** Implement Step 1 through small, sequential, independently verifiable milestones rather than one large end-to-end Antigravity task.
- **Initial milestone sequence:**
  1. Project foundation and configuration.
  2. Backend model integration and error handling.
  3. Conversation storage and API.
  4. Frontend chat interface.
  5. Context handling and workflow starters.
  6. Integration testing and bug fixing.
  7. Daily-use validation and documentation.
- **Execution expectations:** Before each milestone is assigned, define its scope, expected deliverables/files, dependencies, and verification criteria. Review evidence from the completed milestone before authorizing the next one.
- **Guardrail:** This is an approved high-level sequence, not a finalized implementation task list or authorization to begin coding. Exact ordering and boundaries may be adjusted during technical design when dependencies or evidence justify it; any material change must be explained and approved.

### STEP1-015 — Initial Step 1 capability-scope review completed

- **Status:** Confirmed by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision / review outcome:** After reviewing the capabilities and requirements discussed for Step 1, Ayush confirmed that no additional capabilities are currently missing or need to be added to the agreed initial scope.
- **Planning implication:** Proceed to detailed technical design using the approved Step 1 decisions and constraints. Do not add speculative features or expand scope without a concrete requirement and user approval.
- **Guardrail:** This confirms that the current scope review found no further requested capabilities; it does not mean technical design, implementation specifications, or acceptance criteria are complete.


### STEP1-016 — Local-first development and hosted deployment direction

- **Status:** Approved by Ayush
- **Scope:** Personal AI Engineering Brain; initial application deployment strategy
- **Decision:** Develop and validate the application locally first, then deploy it online.
- **Architecture implications:**
  - The local and hosted environments should use the same application architecture, with environment-specific configuration.
  - The Next.js frontend should run locally during development and be deployable online.
  - The FastAPI backend should run locally and be deployable separately or alongside the frontend.
  - Groq credentials and other secrets must remain backend-side and be supplied through environment variables; secrets must never be committed to source control.
  - Persistence must support local development and the eventual hosted environment.
  - Development and production configuration must be kept separate.
- **Not selected:** This decision does not select Vercel, a backend hosting provider, or any specific hosting service.
- **Guardrail:** Hosting-provider selection and production deployment details remain open for later design.

### STEP1-017 — PostgreSQL as the initial database; pgvector reserved for future capabilities

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; future Memory + RAG capabilities
- **Decision:** Use PostgreSQL from the beginning as the application's database for persistent conversation and message storage.
- **Future capability direction:** Plan for the PostgreSQL pgvector extension to support vector embedding storage and similarity search in a future phase. This can form part of the foundation for semantic search, retrieval-augmented generation (RAG), and long-term memory.
- **Rationale:** A single PostgreSQL database can support the initial relational persistence needs and the planned future vector-retrieval capabilities, avoiding a database migration solely to introduce those capabilities.
- **Scope boundary:** Step 1 does not include implementing pgvector, embedding generation, semantic search, RAG, or long-term memory. Those capabilities remain deferred to their appropriate future phase.
- **Guardrail:** PostgreSQL is selected; the hosting provider, managed database provider, deployment topology, exact schema, indexes, and pgvector rollout/version remain to be specified during the relevant technical design. Do not install or introduce vector functionality into Step 1 without an approved implementation requirement.


### STEP1-018 — Docker Compose for local PostgreSQL

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; local development environment
- **Decision:** Run the local PostgreSQL database using Docker Compose.
- **Rationale:** This provides a reproducible local database environment and keeps database setup separate from the host operating system. The application can later connect to a hosted PostgreSQL service through environment-specific configuration without changing its overall database access architecture.
- **Scope boundary:** Docker Compose is selected for local PostgreSQL only. This does not select a production hosting provider or require the production database to run in Docker.
- **Guardrail:** The Compose configuration, PostgreSQL version, credentials handling, persistent volume, health check, and startup instructions must be specified during implementation planning. Secrets must not be committed to source control.


### STEP1-019 — SQLAlchemy 2.0, Alembic, and Psycopg 3 for PostgreSQL access

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; backend database access and schema management
- **Decision:** Use SQLAlchemy 2.0 for Python database interaction and ORM functionality, Alembic for database schema migrations, and Psycopg 3 as the PostgreSQL driver.
- **Responsibilities:**
  - SQLAlchemy provides the application's database access and mapping layer.
  - Alembic manages versioned, reviewable database schema migrations.
  - Psycopg 3 provides the PostgreSQL driver used by the Python backend.
- **Rationale:** This combination provides a conventional, maintainable PostgreSQL integration for FastAPI and supports controlled schema evolution as the application grows.
- **Guardrail:** Exact SQLAlchemy session/transaction lifecycle, sync versus async database access, model definitions, migration workflow, and dependency versions remain to be specified in the technical design. Do not assume these details are settled by this technology selection.


### STEP1-020 — Asynchronous SQLAlchemy database access

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; FastAPI database integration
- **Decision:** Use SQLAlchemy's asynchronous database API with `AsyncEngine` and `AsyncSession`, using Psycopg 3's asynchronous PostgreSQL support.
- **Rationale:** Database I/O can be awaited instead of blocking FastAPI's event loop while waiting for PostgreSQL operations. This is appropriate for an asynchronous API that also coordinates external model-provider requests.
- **Guardrails:**
  - Use async-compatible database operations consistently along the request path; do not call synchronous database operations from async request handlers.
  - Define session lifetime, transaction boundaries, connection pooling, and cleanup during implementation design.
  - Alembic remains the schema migration tool; its migration execution configuration will be specified separately and need not use the application's request-scoped async session.
  - This decision selects the asynchronous access pattern, not a concurrency guarantee or a performance claim. Verify behaviour with tests.


### STEP1-021 — Explicit, short-lived database transactions

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; backend persistence and transaction handling
- **Decision:** Use explicit transaction boundaries for database writes and keep database transactions short-lived.
- **Expected behaviour:**
  - Group related database writes that must succeed or fail together into one transaction.
  - Commit only after the complete database operation succeeds; roll back on failure.
  - Do not hold a database transaction or checked-out connection while waiting for the Groq model API response.
  - Keep transaction ownership and boundaries clear in the application/service layer.
  - Handle persistence failures explicitly; do not report an exchange as successfully saved if its database commit failed.
- **Rationale:** Short transactions reduce unnecessary connection and lock holding, while explicit commit/rollback behaviour protects database consistency.
- **Guardrail / pending specification:** The exact chat persistence sequence, treatment of a user message when model generation fails, recovery when model generation succeeds but persistence fails, idempotency/concurrency handling, and transaction boundaries for each endpoint must be designed and tested. This decision does not by itself settle those policies.


### STEP1-022 — SQLAlchemy connection pooling

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; PostgreSQL connection lifecycle
- **Decision:** Use SQLAlchemy's built-in connection pooling for database connections, with configurable pool settings.
- **Expected behaviour:**
  - Reuse connections through the SQLAlchemy engine pool rather than opening a new database connection for every request.
  - Configure pool size, overflow, timeout, and related settings through environment-specific application configuration where supported.
  - Ensure request-scoped sessions are closed and checked-out connections are returned to the pool after use.
  - Dispose of the engine cleanly during application shutdown.
  - Choose conservative defaults for local development and configure hosted settings according to the selected database provider's connection limits.
- **Rationale:** Built-in pooling provides a standard way to manage connection reuse and lifecycle while allowing configuration to reflect local and hosted database capacity.
- **Guardrail:** Exact pool values and any production-specific pooling strategy remain open until deployment topology and provider connection limits are known. Do not assume a particular pool size or claim performance improvements without measurement.


### STEP1-023 — Initial conversation/message schema and conversation titles

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; initial PostgreSQL schema
- **Decision:** Use UUID primary keys for conversations and messages, with a one-to-many relationship from conversations to messages.
- **Data integrity and retrieval rules:**
  - Each message references its parent conversation through a foreign key.
  - Deleting a conversation cascades to its associated messages.
  - Restrict message roles to `user` and `assistant` at the database/application validation boundary.
  - Add indexes needed for conversation lookup and chronological message retrieval.
  - Store timestamps consistently in UTC.
- **Conversation titles:** Initially derive a conversation title from the first user message, avoiding a separate model API call solely for title generation. Manual conversation renaming is an approved later capability, not a requirement to implement title editing in the initial schema unless the detailed Step 1 specification includes it.
- **Guardrail / pending specification:** Exact UUID generation strategy, column types and lengths, timestamp defaults, index definitions, title truncation/normalization rules, and the point at which the initial title is assigned must be specified in the schema/API design and tested. The role constraint must be enforced consistently; the final choice between a PostgreSQL enum, check constraint, or another suitable mechanism remains a technical detail.


### STEP1-024 — Versioned Alembic migrations and controlled application

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; database schema lifecycle
- **Decision:** Manage database schema changes through versioned Alembic migrations stored in Git.
- **Expected workflow:**
  - Create a migration for each intentional schema change.
  - Review migration contents before applying them.
  - Apply migrations explicitly during local development.
  - Apply pending migrations as a controlled deployment step before the hosted application serves traffic.
  - Do not automatically recreate, reset, or drop the database when the application starts.
  - Preserve migration history in source control so schema evolution is traceable and repeatable.
- **Rationale:** Versioned migrations make schema changes reviewable and help preserve existing application data as the database evolves.
- **Guardrails / pending specification:** Migration naming, upgrade/downgrade policy, production backup and rollback procedures, and deployment orchestration remain to be defined. A downgrade script must not be assumed to safely reverse a data-destructive migration; production recovery may require a forward fix or backup restore.


### STEP1-025 — Persist the user message before model generation

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; chat request persistence lifecycle
- **Decision:** Persist the user's message before calling the Groq model API. If model generation succeeds, persist the assistant response afterward. If model generation fails, retain the user's message so it is not lost and the user can retry.
- **Expected lifecycle:**
  1. Validate the request and confirm the target conversation.
  2. Persist the new user message in a short database transaction.
  3. Build model context from the saved conversation history, including the new user message.
  4. Call the model provider without holding a database transaction open.
  5. On a successful, valid model response, persist the assistant message in a separate short transaction.
  6. On model failure, retain the user message and return a clear failure response; do not create a successful assistant message for the failed attempt.
- **Rationale:** A provider timeout or temporary failure should not silently discard the user's submitted message.
- **Guardrails / pending specification:** Define message/request status representation if needed, retry semantics, idempotency keys or another duplicate-prevention mechanism, concurrent requests within one conversation, and recovery when the provider may have completed a request but the client timed out. Ensure retries do not accidentally duplicate user messages or assistant responses. The exact API contract and UI treatment of unanswered messages remain to be specified and tested.


### STEP1-026 — Bounded automatic retries and user-initiated retry

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; model-provider request reliability
- **Decision:** For eligible transient model-provider failures, perform at most two automatic retries after the initial request. Respect the provider's `Retry-After` guidance. If the required wait exceeds 30 seconds, stop automatic retrying and return a clear error rather than holding the request open for that wait.
- **Retry classification:**
  - Retry eligible temporary provider/server failures, timeouts, and rate limits within the configured limits.
  - Do not automatically retry authentication failures or invalid requests.
  - After an unsuccessful attempt, allow the user to initiate a manual retry.
  - Manual retries must reuse the original persisted user message or its stable request identity; they must not create duplicate user messages.
- **Rationale:** Bounded retries can recover from temporary provider issues while limiting excessive waits and repeated requests.
- **Guardrails / pending specification:** Define the exact retryable status/error classification, exponential or other backoff policy, jitter, timeout values, handling of provider-specific retry metadata, and how to distinguish a provider-completed request from a client-side timeout. Automatic retry limits do not guarantee exactly-once model execution; idempotency and duplicate-response safeguards must be designed separately. The 30-second threshold is the maximum acceptable provider-directed wait for an automatic retry, not a general request timeout.


### STEP1-027 — Idempotency keys for chat message submission

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; chat API retry and duplicate prevention
- **Decision:** Use a client-generated unique UUID idempotency key for each new message submission. The backend must persist and enforce the key so repeated delivery of the same submission does not create duplicate user messages.
- **Expected behaviour:**
  - Generate one key for a new message submission and retain it across network retries of that same submission.
  - Generate a new key for a genuinely new user message.
  - Associate the key with the relevant conversation and persisted user message.
  - When the same key is received again, return or resume the existing request/message outcome rather than inserting another user message.
  - Reject reuse of the same key with a materially different conversation or message payload using a clear conflict response.
- **Rationale:** Network retries and client timeouts can cause the same request to be delivered more than once. Idempotency prevents duplicate persistence for repeated submissions.
- **Guardrails / pending specification:** Define key retention, uniqueness scope, database constraints, payload comparison, in-progress request behaviour, response replay semantics, and recovery after a process restart. Idempotency protects persistence from duplicate submissions; it does not guarantee exactly-once execution by the external model provider.


### STEP1-028 — Sequential message processing within each conversation

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; concurrent chat requests
- **Decision:** Process message-generation requests sequentially within each conversation. At most one generation request may be active for a given conversation; a subsequent message submission must wait until the earlier request has reached a terminal outcome before its generation begins.
- **Concurrency boundary:** Requests for different conversations may be processed independently, subject to application and provider capacity.
- **Rationale:** Sequential processing preserves a predictable message order and ensures a later request does not build model context while an earlier exchange is still unresolved.
- **Guardrails / pending specification:** Define how waiting requests are represented, bounded, cancelled, and recovered after process restarts; how failed earlier requests affect later queued messages; and how ordering is enforced across multiple backend workers/instances. An in-process lock alone is insufficient for a multi-instance deployment; the production-safe coordination mechanism must be selected and tested before hosted deployment. Do not imply durable queueing has been implemented merely by approving sequential behaviour.


### STEP1-029 — REST API with JSON for frontend-backend communication

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; Next.js and FastAPI communication
- **Decision:** Use a REST-style HTTP API with JSON request and response bodies for communication between the Next.js frontend and FastAPI backend.
- **Expected behaviour:**
  - The frontend communicates with the backend API rather than accessing PostgreSQL or the Groq API directly.
  - Use HTTPS in hosted environments; local development may use the corresponding local HTTP configuration.
  - Define consistent request/response schemas, validation, status codes, and error response formats in the API contract.
  - Use the approved conversation and chat endpoint direction as the starting point for the detailed API specification.
- **Scope boundary:** Do not introduce WebSockets or streaming in the initial Step 1 implementation. Revisit them only if a concrete requirement justifies the added complexity.
- **Rationale:** A conventional request/response API is sufficient for the initial non-streaming chat workflow and is straightforward to test and operate.
- **Guardrail:** This selects the communication style, not the final endpoint contract, authentication strategy, CORS policy, or deployment network topology; those details remain to be designed.


### STEP1-030 — Standardized JSON error responses across API endpoints

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; FastAPI API contract
- **Decision:** Use a consistent JSON error-response structure across all backend API endpoints.
- **Expected structure:** Error responses contain a stable, machine-readable error code and a clear, user-understandable message. Validation failures may additionally include structured field-level details where appropriate.
- **HTTP semantics:** Use appropriate HTTP status codes consistently with the error category, including validation, not-found, conflict, authentication/authorization if applicable, rate limiting, and unexpected server failures.
- **Security:** Do not expose secrets, credentials, provider internals, stack traces, or sensitive implementation details in client-facing error responses. Keep diagnostic details in appropriately protected server-side logs.
- **Rationale:** A predictable error contract lets the frontend handle failures consistently and gives users actionable feedback.
- **Guardrail / pending specification:** Final error envelope, error-code catalogue, status-code mapping, validation detail schema, correlation/request identifiers, and logging policy must be specified in the API contract and tested. Do not treat the illustrative example as the finalized schema.


### STEP1-031 — FastAPI-generated OpenAPI documentation

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; backend API documentation
- **Decision:** Use FastAPI's built-in OpenAPI schema generation and interactive API documentation.
- **Expected documentation surfaces:**
  - Swagger UI at the FastAPI `/docs` route.
  - ReDoc at the FastAPI `/redoc` route.
  - Generated endpoint descriptions, request/response schemas, validation constraints, and documented response status codes based on the implemented API definitions.
- **Maintenance expectation:** Keep route descriptions, Pydantic request/response models, and documented error responses aligned with actual API behaviour. Treat generated documentation as part of API implementation and verification.
- **Guardrail:** This selects the documentation approach, not public exposure of interactive API documentation in production. Production access to documentation routes must be decided as part of deployment/security configuration.


### STEP1-032 — Version the initial backend API under /api/v1/

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; FastAPI HTTP API
- **Decision:** Prefix the initial backend API routes with `/api/v1/`.
- **Examples:**
  - `POST /api/v1/chat`
  - `GET /api/v1/conversations`
  - `POST /api/v1/conversations`
  - `GET /api/v1/conversations/{id}`
  - `DELETE /api/v1/conversations/{id}`
- **Rationale:** An explicit version prefix provides a controlled path for future API contract changes while keeping the initial API straightforward.
- **Guardrail:** This approves the initial version prefix and illustrative route names, not the complete API contract. Exact endpoint semantics, schemas, status codes, authentication, and compatibility policy remain to be specified and tested.


### STEP1-033 — React built-in state management for the initial frontend

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; Next.js frontend state management
- **Decision:** Use React's built-in state management primitives, including `useState`, `useReducer`, and Context where appropriate, for the initial chat application.
- **State areas:** Current conversation, conversation list, displayed messages, loading/submission state, retry state, and API error state.
- **Rationale:** The initial application does not yet justify adding a separate state-management dependency. Built-in primitives keep the initial frontend simpler and easier to maintain.
- **Guardrail:** Choose the appropriate primitive based on actual state ownership and update complexity. Avoid placing all application state in one global Context. Reconsider a dedicated library only if demonstrated complexity or requirements justify it; no Redux or Zustand dependency is approved for the initial implementation.


### STEP1-034 — Native Fetch API through a centralized frontend API client

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; Next.js to FastAPI HTTP communication
- **Decision:** Use the native Fetch API for frontend HTTP requests and route those requests through a centralized API client rather than scattering direct fetch calls throughout UI components.
- **Centralized client responsibilities:** Resolve the backend base URL from environment configuration, apply common headers, serialize JSON requests, parse responses, normalize API errors, and provide consistent request handling. Use request cancellation where appropriate through `AbortController`.
- **Rationale:** Native Fetch provides the required HTTP functionality without introducing an additional HTTP-client dependency. A centralized client keeps transport and error-handling behaviour consistent across the frontend.
- **Guardrails / pending specification:** Define typed request/response contracts, timeout and cancellation behaviour, base-URL configuration, and handling of network errors versus HTTP error responses during API design. Do not assume Fetch automatically rejects on non-2xx HTTP status codes; the client must check and handle response status explicitly.


### STEP1-035 — Tailwind CSS 4, shadcn/ui, and Lucide icons

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; Next.js frontend styling and component system
- **Decision:** Use Tailwind CSS 4 for styling and responsive layout, shadcn/ui for reusable interface components, and Lucide icons for interface iconography.
- **Rationale:** This combination provides a customizable, consistent component foundation for the chat interface while avoiding the need to build common controls from scratch.
- **Guardrails / pending specification:**
  - Use shadcn/ui components selectively and adapt them to the product's visual and accessibility requirements.
  - Keep application-specific components separate from reusable UI primitives.
  - Verify compatibility of selected shadcn/ui components with the chosen Next.js and Tailwind CSS 4 setup.
  - Define the final design tokens, theme behaviour, responsive breakpoints, and accessibility requirements in the UI specification.

### STEP1-036 — Initial chat interface behaviours

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; frontend chat experience
- **Decision:** The initial chat interface will support the following behaviours:
  1. **New Chat:** Create a new conversation.
  2. **Sidebar:** Display saved conversations, newest first.
  3. **Select conversation:** Load the selected conversation and its previous messages.
  4. **Send message:** Display the user's message immediately with a loading state while the backend processes it.
  5. **Retry:** Allow retrying an unsuccessful response without duplicating the persisted user message.
  6. **Delete:** Delete a conversation only after user confirmation.
  7. **Rename:** Allow the user to rename a conversation.
  8. **Responsive layout:** Collapse the sidebar into a mobile-friendly navigation drawer on smaller screens.
- **Persistence distinction:** Immediate/optimistic display in the frontend does not establish that a message was successfully persisted. The UI must reconcile its optimistic state with the backend's confirmed result and communicate failures accurately.
- **Rationale:** These behaviours cover the essential saved-chat workflow while keeping the initial interface familiar and usable across screen sizes.
- **Guardrails / pending specification:** Define loading, empty, error, retry, deletion, rename, and optimistic-update states in the UI/API specifications. Ensure retry reuses the original message identity/idempotency key. Define accessible keyboard and screen-reader behaviour during detailed UX design. This approval does not imply that the interface has been implemented or tested.

### STEP1-037 — Single-user application without login in Step 1

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; initial access and identity model
- **Decision:** Build the initial Step 1 application for one user (Ayush), without registration or login.
- **Architecture direction:** Keep user identity and data ownership concerns sufficiently separated from conversation and application logic so authentication and multi-user support can be introduced in a later phase without unnecessarily restructuring the core application.
- **Scope boundary:** Do not add registration, login, password management, multi-user administration, or a full authentication system to Step 1.
- **Rationale:** A single-user initial release avoids introducing authentication complexity before it is required, allowing Step 1 to focus on the core coding-partner workflows.
- **Guardrails / pending specification:** Define appropriate local/hosted access protections and deployment exposure before making the application publicly reachable. Single-user scope does not mean secrets or private conversation data may be exposed; hosted access must not be left unintentionally public. The later authentication and multi-user design remains open and must be reviewed when that phase is planned.

### STEP1-038 — Environment-based configuration and secrets management

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; local and hosted application configuration
- **Decision:** Use environment variables and separate environment-specific configuration for local development and hosted production.
- **Expected practices:**
  - Use a local `.env` file for development settings and secrets.
  - Provide a `.env.example` file containing required variable names and safe placeholder values, never real credentials.
  - Keep the Groq API key and other model-provider credentials exclusively on the FastAPI backend; do not expose them to the browser or frontend build.
  - Supply database credentials and other sensitive backend settings through environment configuration.
  - Exclude secret-bearing `.env` files from Git using the repository's ignore rules.
  - Validate required configuration at backend startup and report missing or invalid settings clearly without printing secret values.
  - Configure hosted production values through the selected hosting platform's environment-variable or secret-management facility when deployment is designed.
- **Rationale:** Environment-based configuration separates application code from environment-specific settings, supports the approved local-first deployment strategy, and reduces the risk of committing or exposing credentials.
- **Guardrails / pending specification:** Define the exact variable names, validation rules, allowed frontend-public variables, local setup instructions, secret rotation procedure, and production secret-management configuration during implementation/deployment planning. Never place secrets in `NEXT_PUBLIC_*` variables, client-side code, logs, or committed example files.

### STEP1-039 — Standard-library backend logging with security-conscious diagnostics

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; FastAPI backend diagnostics
- **Decision:** Use Python's standard `logging` module for initial backend application logging. Do not introduce a separate logging/observability platform in Step 1 without a concrete requirement.
- **Initial logging coverage:**
  - Application startup and shutdown.
  - API request failures and relevant request/correlation identifiers.
  - Model-provider errors and bounded retry attempts.
  - Database connection and persistence failures.
  - Unexpected backend exceptions.
- **Security and privacy requirements:**
  - Never log API keys, passwords, database credentials, or other secrets.
  - Avoid logging complete private conversation contents or unnecessary personal data.
  - Return safe, understandable error responses to the frontend while retaining appropriately protected diagnostic details in server logs.
  - Ensure logged request/correlation identifiers allow related events to be traced without exposing sensitive payloads.
- **Rationale:** Standard-library logging provides sufficient initial diagnostics without adding an observability dependency before the application demonstrates a need for one.
- **Guardrails / pending specification:** Define log format, levels, timestamp/time-zone handling, request-ID propagation, redaction rules, retention, and hosted log access during implementation and deployment planning. Verify that exception and provider logging paths cannot accidentally expose secrets or private message content.

### STEP1-040 — Initial automated testing technology stack

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; automated backend, frontend, and integration testing
- **Decision:** Use the following initial testing tools:
  - **Backend:** `pytest`, `pytest-asyncio` for asynchronous tests, and HTTPX for FastAPI endpoint tests.
  - **Frontend:** Vitest for unit/component tests and React Testing Library for UI behaviour tests.
  - **Integration:** Test the frontend/backend workflows and PostgreSQL persistence, including retry, duplicate-submission prevention, and conversation isolation.
- **Test isolation:** Database tests must use an isolated test database or equivalent controlled test setup, not real user data or the development/production database.
- **Validation approach:** Combine automated tests with Ayush's manual browser/UI verification. Automated tests do not replace manual validation of the actual user experience.
- **Rationale:** These tools cover the initial asynchronous FastAPI backend and React frontend without introducing an unnecessarily large testing platform.
- **Guardrails / pending specification:** Define test directory structure, fixtures, database lifecycle/reset strategy, mocking boundaries for Groq, coverage expectations, CI execution, and detailed acceptance cases in the test plan. Do not claim tests have passed until they have actually been executed and evidence recorded.

### STEP1-041 — Consolidated remaining Step 1 architecture direction

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner; consolidation of the remaining architecture proposal.
- **Decision:** Ayush approved the consolidated remaining Step 1 architecture proposal as the governing architecture direction for detailed architecture consolidation and subsequent implementation planning.
- **Approved architecture direction:**
  1. **Model integration:** Use a provider-independent `ModelClient` interface with a Groq adapter for the initial `openai/gpt-oss-120b` model. Use one shared model across the initial application; keep provider-specific configuration and behaviour inside the adapter. Configure model ID, reasoning effort, output limit, and timeout through controlled backend configuration. Keep SDK automatic retries disabled and apply the approved bounded retry policy in the adapter. Detect empty and truncated/incomplete responses.
  2. **Prompt construction:** Centralize prompt construction. Compose core system instructions, collaboration rules, local coding preferences, relevant active-conversation history, and the latest user message with clear role boundaries. Treat supplied code, documents, logs, and conversation content as untrusted input; do not grant them instruction authority over system/developer rules. No tools or autonomous actions in Step 1.
  3. **Context management:** Use a controlled context builder that preserves system instructions and preferences, prioritizes relevant recent messages and important earlier context, estimates token usage, respects the model context window, and reserves output capacity. Make budgets configurable. Do not add automatic summarization in the initial implementation; persistent memory, embeddings, and RAG remain deferred.
  4. **API contract direction:** Consolidate the REST/JSON API around `POST /api/v1/conversations`, `GET /api/v1/conversations`, `GET /api/v1/conversations/{id}`, `PATCH /api/v1/conversations/{id}` for rename, `DELETE /api/v1/conversations/{id}`, `POST /api/v1/chat` for a new message, `POST /api/v1/messages/{id}/retry` for retrying an existing message, and `GET /api/v1/health`. Use Pydantic schemas, UUID identifiers, consistent HTTP status/error semantics, FastAPI OpenAPI documentation, and aligned TypeScript contracts.
  5. **Message lifecycle and recovery:** Associate each generation attempt with its persisted user message and explicit `PENDING`, `COMPLETED`, or `FAILED` outcome. Retry the existing message without inserting a duplicate; persist a successful assistant response at most once; record safe failure state; and define recovery for stale pending work and the case where the provider completed but database persistence failed. Do not claim exactly-once execution against an external model provider where timeout ambiguity makes that guarantee impossible.
  6. **Concurrency:** Preserve sequential generation within each conversation while allowing independent conversations to proceed concurrently. Use PostgreSQL-backed coordination suitable for multiple workers/instances, not an in-memory-only lock. Define bounded waiting, cancellation, duplicate-generation prevention, and stale-work recovery. Do not hold a database transaction open while waiting for the model provider.
  7. **Frontend behaviour:** Retain optimistic message display with backend reconciliation, loading states, duplicate-submit prevention, retry, empty/error states, confirmed deletion, rename, responsive mobile navigation, and keyboard/accessibility support.
  8. **Security:** Keep secrets backend-only; validate and size-limit inputs; restrict CORS to configured origins; return safe client errors without stack traces or secrets; avoid logging full private conversation contents; use HTTPS when hosted; and protect the hosted single-user application through deployment-level access controls or an appropriate single-user access gate. No unintentionally public unprotected deployment.
  9. **Testing:** Use the approved pytest/pytest-asyncio/HTTPX backend stack, Vitest/React Testing Library frontend stack, and isolated PostgreSQL test database. Cover adapter behaviour with mocked provider responses, retries/timeouts, idempotency, concurrency, rollback/persistence, conversation isolation, frontend/backend integration, and manual browser/UI validation by Ayush. Define traceable acceptance criteria before implementation.
  10. **Deployment and operations:** Keep frontend and backend independently configurable and deployable, use Docker Compose for local PostgreSQL, apply Alembic migrations as a controlled step, provide health checks, configure production CORS and access protection, plan database backup/recovery, and use the selected host's secret-management facilities. Hosting providers remain unselected.
- **Explicit Step 1 exclusions reaffirmed:** Persistent cross-chat memory, embeddings/pgvector, semantic search, RAG, LangGraph, multi-agent orchestration, repository inspection, autonomous code editing, terminal execution, model routing/per-agent model selection, multi-user registration, and streaming.
- **Open technical-design items:** Exact API schemas and status mapping; prompt templates and injection-resistance details; context-budget/token-estimation strategy; durable generation coordination/lease and recovery design; transaction boundaries and persistence recovery; stale-pending policy; detailed security/access-control implementation; logging format/retention/redaction; hosting-provider selection; backup/restore procedure; and detailed test cases/acceptance thresholds remain to be specified and technically reviewed.
- **Rationale:** Consolidate the remaining agreed architecture direction into one traceable approval so the architecture can be reconciled across the existing project documents before implementation planning.
- **Approval boundary:** This approval authorizes architecture consolidation and detailed design planning only. It does not mean the architecture has been fully implemented, tested, or deployed; it does not authorize source-code changes or Antigravity execution. Any material change to this approved direction requires explanation and Ayush's approval.

## Implementation-agent replacement — 2026-12-29

Approved by Ayush on 2026-12-29 (Chat 3 / Node 1 / Day 4): Codex replaces Antigravity as primary implementation/execution agent for this project; Antigravity remains backup. Existing peer-brain governance, human approval gates, architecture and repository separation remain unchanged. Use the existing General Project Setup skill; no AGENTS.md or duplicate governance files. Default Codex model: GPT-6.2 Sol Medium (recommended, not benchmarked); Ask for approval; no additional spending. Codex reported clean main at 071bf00, 54 tests passed / 1 deprecation warning in 1.14 seconds outside the sandbox; Windows local socket operations stalled inside the sandbox. Request command-specific approval for necessary outside-sandbox execution; never disable protection permanently. Codex reported onboarding complete after reading relevant records; standalone Master Vision not found, README outdated, historical status superseded. No source/database/settings changes reported; M3-S2 remains not started and requires scoped instruction approval.
