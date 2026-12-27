# Chat 2 / Node 1 — M3 Acceptance Criteria
## PostgreSQL and Persistent Chat Backend

**Status:** ACCEPTANCE CRITERIA FINALIZED by Ayush on 27 December 2026.  
**Implementation status:** NOT APPROVED / NOT STARTED.  
**Source milestone:** M3, following accepted and merged M2.  
**Purpose:** Define the acceptance contract before preparing the implementation plan or authorizing implementation.

## 1. Objective

Replace M2's temporary stateless development-only model-check flow with a persistence-aware chat backend. Store conversations and messages in PostgreSQL, reuse the existing provider-independent ModelClient and Groq adapter, and implement a reliable message-generation lifecycle with retry support.

M3 is a milestone within the current Step 1 — Personal Coding Partner. It does not by itself declare Step 1 complete. The broader Step 1 daily-use and public-artifact gates remain tracked separately in the authoritative Build Order Plan.

## 2. Final user decisions

The following decisions were explicitly supplied by Ayush and are locked for M3 unless new technical evidence or a material requirement change justifies reopening them:

1. **Conversation deletion:** No deletion feature in M3. Neither soft-delete nor permanent-delete API is included.
2. **Conversation listing:** Return conversation metadata only. Do not include message previews or message content in list results.
3. **Model context:** Send only the current user message to the LLM. Do not send prior conversation messages as generation context in M3.
4. **Additional requirements:** None.

Retrieving a conversation may return its persisted message history for the application/client, but that history must not be fed into the LLM in M3. Persistence/history retrieval and model context are separate concerns.

## 3. Acceptance criteria

### M3-AC1 — PostgreSQL configuration
- PostgreSQL connection settings are supplied through backend environment configuration.
- Database credentials are not hardcoded or exposed in source control.
- Connection/setup failures are handled with safe, normalized errors.
- Local development setup is documented.

### M3-AC2 — Database architecture and separation
- SQLAlchemy is integrated for persistence.
- Database models, session lifecycle, and repository/data-access responsibilities are separated from API handlers and LLM/provider code.
- Existing M2 ModelClient, application-owned request/response/error types, Groq adapter, and provider boundary are reused.
- Groq SDK/provider-specific types do not leak into database or API domain layers.

### M3-AC3 — Alembic migrations
- Alembic is configured and migration history is committed.
- A fresh PostgreSQL database can be created to the current schema using migrations.
- Upgrade instructions are documented and verified.
- No manual table creation is required.

### M3-AC4 — Conversation persistence and APIs
- A conversation has a stable unique identifier and creation/update timestamps.
- The API can create, list, and retrieve conversations.
- Listing returns metadata only; no message preview or message body is included.
- Retrieving one conversation returns its persisted messages in a deterministic order.
- Conversations and their messages survive backend process restarts.

### M3-AC5 — Message persistence and integrity
- Each message has a stable unique identifier and belongs to a conversation through a foreign key.
- User and assistant roles are represented explicitly.
- Message content, status, and timestamps are persisted.
- Database constraints and indexes support referential integrity and the required lookup patterns.
- Invalid conversation references and invalid message states are rejected safely.

### M3-AC6 — Chat and conversation API contract
The implementation exposes documented, validated API endpoints for:
- Creating a conversation.
- Listing conversation metadata.
- Retrieving one conversation with its message history.
- Sending a user message through the persistence-aware chat flow.
- Retrying generation for an existing failed user message.

The final route/method/payload details must be specified in the M3 implementation plan before implementation. The API must not expose the M2 development-only model-check route as the production chat contract.

### M3-AC7 — Persistence-first generation lifecycle
- Persist the user message before calling the ModelClient.
- A newly accepted user message enters the PENDING state.
- Call the existing ModelClient using only the current user message; do not include prior conversation messages.
- On successful generation, persist exactly one assistant response for that user message and mark the user message COMPLETED.
- On a terminal generation failure, preserve the user message and mark it FAILED.
- A provider/network failure must not erase the persisted user message.
- The lifecycle and state transitions are deterministic and covered by tests.

### M3-AC8 — Retry existing failed messages
- A failed user message can be retried through a dedicated retry operation.
- Retry operates on the existing persisted user message; it does not insert a duplicate user message.
- A successful retry persists one assistant response and transitions the original user message to COMPLETED.
- A message already COMPLETED cannot be regenerated through the retry operation.
- Invalid, missing, or non-retryable message states return clear normalized errors.
- Retry behavior remains bounded by the existing M2 ModelClient/provider timeout and retry policy.

### M3-AC9 — Duplicate and concurrency protection
- Concurrent retry attempts cannot create multiple assistant responses for the same user message.
- Enforce the invariant using appropriate database constraints and transaction/locking strategy, not only an in-process check.
- State transitions are safe under concurrent requests and process restarts.
- Do not claim exactly-once execution at the external Groq/provider level. A timeout or network failure can leave provider execution ambiguous; the application must prevent duplicate persisted assistant responses.

### M3-AC10 — Error handling, privacy, and regression safety
- Database, validation, and provider failures produce safe, normalized API errors.
- No stack traces, API keys, credentials, or provider-sensitive internals are exposed to clients.
- Logs do not contain credentials or full private prompts/responses.
- Existing M2 timeout, bounded retry, empty/truncated output, and provider error behavior remain intact.
- Existing health endpoint continues to work.

### M3-AC11 — Automated and manual verification
- Unit tests cover services, repositories, validation, and state transitions where applicable.
- Integration tests run against PostgreSQL, not only SQLite or mocks, for database-specific behavior.
- Tests cover fresh migrations, conversation creation/list/retrieval, message persistence, restart durability, successful generation, failed generation, retry, duplicate prevention, and concurrent retry behavior.
- M1 and M2 regression suites pass.
- Ayush manually verifies the local end-to-end chat flow, persistence after backend restart, and retry behavior against the configured local PostgreSQL/Groq setup.
- Evidence provenance must distinguish tests run by Ayush, Antigravity, and ChatGPT. No test is claimed as executed unless evidence is available.

### M3-AC12 — Scope discipline
M3 does NOT include:
- Conversation deletion (soft or permanent).
- Message-history context sent to the LLM; only the current user message is sent.
- Message previews in conversation listing.
- Frontend chat UI.
- Authentication or multi-user support.
- Cross-chat memory or long-term application memory.
- Embeddings, vector search, or RAG.
- LangChain or LangGraph.
- Agents, tools, or multi-agent execution.
- Streaming, WebSockets, or background job infrastructure.
- Deployment or production infrastructure.
- Multiple providers, model routing, or per-agent model selection.
- Autonomous repository or terminal capabilities.

## 4. Acceptance and authorization rules

- These criteria define what M3 must satisfy; they do not assert that any M3 component is implemented.
- The next authorized activity is to prepare and review a detailed M3 implementation plan, including exact API contracts, schema, transaction/locking design, local PostgreSQL setup, staged work, and test strategy.
- M3 implementation must not begin until Ayush explicitly approves that implementation plan and scope.
- Source commits/pushes, merge, and deployment remain subject to their existing separate authorization boundaries.
- M3 is accepted only after evidence for every applicable criterion is reviewed and Ayush explicitly accepts the milestone.

## 5. Decision provenance

Ayush finalized the following three scope decisions in Chat 2 on 27 December 2026:
- Conversation deletion: No deletion in M3.
- Conversation listing: Metadata only.
- Message history: Current message only.
- Additional requirements: None.

The 12 acceptance criteria above were finalized from those decisions and the proposed M3 scope. Any implementation detail not explicitly fixed here must be resolved in the implementation plan without changing these scope decisions.
