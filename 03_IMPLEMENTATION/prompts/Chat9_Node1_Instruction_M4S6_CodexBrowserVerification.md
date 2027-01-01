# Chat 9 / Node 1 / M4-S6 — Finish guarded browser verification

Use the [original M4 plan](../../03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md#stage-plan-and-dependencies) and [Chat 8 handoff](../../01_BRAIN_HANDOFFS/ChatGPT/Chat8_Node1_End_Handoff.md). Execute after Ayush approves this checkpoint.

## Baseline and evidence

Pin source main to `548df74de7ebd97c18eedc89cf8b94963d0d0b29`. Verify local HEAD, tracked tree, index and live main. Preserve the six known untracked backend artifacts and local environment file. Stop on drift. Reuse accepted AC1–AC7 supporting evidence from the handoff and the S6 results at the pinned commit: 318 backend checks passed with one Starlette warning; 29 frontend tests, production build and typecheck passed. Guarded browser checks passed create/send/202/poll, stored reply and stable IDs after reload and reopen, dropped acknowledgement reconciliation with one persisted pair, and explicit failed Retry with the original user ID. Re-run previous checks only as needed for setup or a specific evidence gap.

## Codex verification

- Run the real frontend and FastAPI with its durable worker, an explicitly injected deterministic fake provider and synthetic fixtures. Use `http://127.0.0.1:3000` and `http://127.0.0.1:8000`. Load only the local `TEST_DATABASE_URL` into the controlled process. Verify exact driver, IPv4 loopback, port 5433, database `personal_ai_brain_test`, role `personal_ai_app`, PG19, exact `0003_generation_queue` schema and zero application rows before writes. Preserve the credential and keep it out of output.
- Exercise two independent browser tabs in one conversation. Gate the fake provider so the first message remains processing, submit the second from the other tab, and verify it waits and runs automatically in durable order. Confirm stable IDs and exactly one linked assistant reply per completed message.
- While a message is processing, switch to a different conversation and back. Verify drafts stay with their own conversations, late responses stay with the originating conversation, and the stored reply is recovered when reopening.
- Use a controlled owned fixture to check stale PROCESSING at the approved eligibility threshold. Show that a later queued message cannot overtake it, explicitly retry the stale message, and verify original identity, authoritative fenced completion and automatic progress of later work. Use existing worker-level fencing evidence where the browser cannot prove an invariant.
- Restart the backend against the same isolated database with durably accepted, never-started PENDING work. Verify automatic recovery, persisted reply after reopen and no duplicate pair. Check safe outage feedback and recovery in the browser. Where a prior dropped-acknowledgement check only demonstrated history reconciliation, exercise same-key resend when explicitly offered or cite the accepted exact-key evidence and record its environment.
- Capture actual observations, response statuses and stable synthetic identifiers. Shut down owned services/workers, remove only owned fixtures and verify the exact schema and zero application rows. Report failures or blocked cases with evidence. Keep any fixes in a separate instruction.

## Ayush’s manual spot check

After Codex reports the repeatable cases, arrange a short guarded session when Ayush is available. Ask Ayush to create a conversation, type and send a synthetic message, see the fake reply, reload and reopen. On a narrow/mobile viewport, ask Ayush to check navigation, composer usability, focus and readable feedback. Add a manual check only where Codex could not verify a required behavior. Record observed outcomes and shut down and clean up the guarded session.

Return one S6 result with exact source SHA, reused and fresh evidence, AC1–AC7 status, outstanding gaps, Ayush’s observations and postflight. Formal M4 acceptance is Ayush’s decision after review. Main DB, migrations, live model calls, dependency installs, source changes and deployment require separate approval.
