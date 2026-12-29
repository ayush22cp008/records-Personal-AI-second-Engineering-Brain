# M3-S3 — Persistence-first chat

Chat 3 / Node 1 / Day 4 / 29 December 2026  
**Ayush approved scoped M3-S3 implementation on 29 December 2026.** Codex may execute the local implementation and isolated tests below. ChatGPT reviews. Ayush performs manual verification and decides acceptance.

## Preflight

Read 00_PROJECT_CONTROL/General Project Setup.txt, CURRENT_STATUS.md, and these records under 03_IMPLEMENTATION/plans/:

- Chat2_Node1_M3_ImplementationPlan_PostgreSQLPersistentChat.md §§3–7, 8 (S3), 9–11.
- Chat2_Node1_M3_AcceptanceCriteria_PostgreSQLPersistentChat.md, especially AC5–7, AC9–12 as applicable to initial send.

Confirm source root, origin ayush22cp008/Personal-AI-second-Engineering-Brain, clean local main and origin/main at b814c9fd3af318d1ce3e2cf410c407807341ef1b. Preserve local work and report material drift before editing. Use backend/.venv and existing dependencies. Baseline was 67 passing tests, one existing warning on the accepted S2 tree. Keep command-specific approval for necessary outside-sandbox execution.

## Initial send only

- Implement synchronous POST /api/v1/chat in both development and production modes. In backend/app/main.py share the lazy ModelService factory currently inside the development guard. Preserve create_app(model_service=...) injection, provider settings, startup without DB or key, health, and development-only model-check registration. Keep SQL in repositories, orchestration in services, HTTP mapping in API and provider calls behind M2 ModelService.
- Use Pydantic schemas matching plan §6.4. Require conversation_id UUID and message string. Trim before checking length 1–4,000 inclusive and before saving. Invalid input → 422. Missing conversation → 404 CONVERSATION_NOT_FOUND. Neither path creates rows or calls the model. Never create a conversation implicitly.
- Reuse S1 models and S2 DatabaseManager. Commit the user row as PENDING. In a separate short transaction atomically claim that user ID only if still PENDING and role user, setting PROCESSING, fresh generation_attempt_id UUID and processing_started_at. Require UPDATE RETURNING or equivalent ownership proof and commit before generation. No claim means no model call. Update conversation.updated_at with each committed addition or state change.
- Close DB sessions before resolving/calling ModelService.generate_single_turn with only the normalized current text. Avoid lazy ORM reads during generation. Preserve M2 system prompt, budgets and provider behavior. No prior messages or new automatic retry loop.
- On success first conditionally update that PROCESSING user to COMPLETED using ID, role and matching attempt UUID. Only a returned row permits insertion of one COMPLETED assistant linked by in_reply_to_message_id in the same transaction. Roll back both on insertion failure. Preserve unique response constraint. Return 200 after commit with user_message and assistant_message per §6.4, UUID strings and UTC ISO timestamps.
- For terminal model errors including configuration during lazy creation, conditionally mark FAILED only for the owning PROCESSING attempt. Commit before reporting FAILED. Preserve user row and insert no assistant. Lost ownership on success or failure → safe 409 MESSAGE_STATE_CONFLICT, no overwrite or stale result. A DB failure must never be described as a successful model completion or an unconfirmed FAILED transition. Preserve committed PENDING/PROCESSING rows for later recovery.
- Use the §6 envelope error_code, message, retryable, message_id, status. Include persisted ID and confirmed status where applicable, null for unrelated errors. Map normalized RATE_LIMITED → 429, TIMEOUT → 504, TRANSIENT_FAILURE → 503, CONFIGURATION_ERROR → 500, remaining model errors → 502. Honor normalized retryability. Preserve S2 unavailable DB → 503 and unexpected database error → 500. Check chat validation handling in api/conversation_errors.py without changing M2 responses. No private diagnostics, input text, credentials, provider bodies, SQL parameters or traceback leakage in errors/logs.

## Required evidence

Use injected fakes only for model calls. Test production and development routing, validation including non-string, whitespace, 4,000/4,001 after trimming, invalid UUID, missing conversation, safe error mappings including empty/truncated output, timeout and configuration, and M1/M2/S2 regression behavior.

Use real PostgreSQL for transaction evidence. Verify PENDING committed before claim, then verify from an independent session during the fake call that PROCESSING is committed with a token. Demonstrate no generation transaction remains open, earlier history excluded, correct success pair and retrieval/list counts, terminal failure preserves the same user, failed claim prevents generation, replaced token blocks stale writes and assistant insert failure rolls back completion. Distinguish persistence guarantees from provider execution counts.

Use only explicit TEST_DATABASE_URL. Follow S2 safeguards before writes, including read-only identity, schema, empty fixtures and revision checks for personal_ai_brain_test on local PostgreSQL 19 port 5433 as personal_ai_app, revision 0001_initial. Never fall back to the main DB. Stop database writes on mismatch. Track test-owned IDs, clean only those rows and verify original counts afterward. No migrations, truncation, blanket deletes, PostgreSQL 16 or main database operations.

Run focused and full backend suites, pip check, git diff --check and final git status. Report exact commands, counts, skips, warnings, changed/untracked paths, isolation and cleanup evidence, limitations and manual checks for Ayush. Report blocked verification honestly. No live Groq calls.

## Stop after S3

S4 owns the retry endpoint, FAILED reclaims, stale PENDING/PROCESSING recovery and simultaneous retry tests. No frontend, deletion, new providers, dependencies, source branch changes, commit, push, PR, deployment or S4 work. No automatic acceptance.

After execution, use the GitHub records repository only for the report at 03_IMPLEMENTATION/implementation_reports/Chat3_Node1_M3S3_PersistenceFirstChat_Report.md. Check for an existing report first. Obtain required publication approval and verify the saved content. If blocked or unsure of routing, ask Ayush. Never save project records locally.
