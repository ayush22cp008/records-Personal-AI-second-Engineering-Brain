# Chat 8, Node 1 — M4-S5 chat composer, send and Retry

**Result:** Implementation and synthetic verification passed. Ready for Ayush's S5 review. Manual browser verification is pending.

[Approved S5 instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/80a403f970b62876591d9a8e2cd19d4119ee805a/03_IMPLEMENTATION/prompts/Chat8_Node1_Instruction_M4S5ChatComposerSendRetry.md) · [Accepted S4/F9 baseline](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/192d2044c30e7b99e4ccc124c60b3d46c75f19ee/03_IMPLEMENTATION/implementation_reports/Chat8_Node1_ImplementationReport_M4S4F9FrontendFoundation.md#final-source-inventory)

## Interaction and API contract

- The active conversation has a labeled multiline composer with per-conversation drafts. It trims server-compatible Unicode whitespace, counts Unicode code points, accepts 1–4,000 characters and rejects NUL. Plain Enter submits. Shift+Enter inserts a newline. IME composition and repeated Enter do not submit.
- New Send allocates one UUID and saves `conversation_id`, `idempotency_key` and immutable normalized `message` to the tab's `sessionStorage` before `POST /api/v1/chat`. A failed storage write preserves the draft. After a reload, the outbox is rehydrated and matched against authoritative user rows by conversation, key and text. During uncertainty, a successful history read is required before explicit same-key retransmission. A missing row leaves the intent in the outbox. Only proven refusal can be explicitly abandoned.
- Valid 202 indicates durable admission. Valid 200 is a completed replay with linked server message IDs. A shaped 409 `SUBMISSION_FAILED` is durable failure. These outcomes trigger history retrieval. 409 key conflict and 429 queue full have distinct safe refusal messages. Validation, missing target and known worker unavailability are also shown safely. Transport, timeout, abort, unreadable responses, invalid acknowledgements and ambiguous database/server outcomes preserve the intent. Raw errors and response bodies are omitted.
- History supplies all displayed persisted messages in server order. Outbox entries appear separately and are suppressed once the matching user row is present. Reply links target the original server user ID. Status distinguishes queued, running, recovery required, recovery queued, failed and completed. Provider retryability is separate from server-supplied `retry_eligible`.
- Explicit Retry sends a bodyless JSON POST to `/api/v1/messages/{message_id}/retry`. The request identifies the persisted user row and a 202 must match its conversation, ID and nullable submission key. A message remains locked through the request and until a fresh history read succeeds. Another retry requires a separate eligible click.
- The existing credentials-omitting client only addresses `http://127.0.0.1:8000`. The active history starts with an immediate GET. Durable receipts and active work schedule subsequent GETs 2 seconds after the preceding request settles, up to 90 reads per cycle. Each request has a 12-second deadline. Switching conversations or leaving the page cancels the history request and timer. Recheck history starts a new cycle. List refresh restarts from offset zero when counts or ordering may change.

## Command evidence

| Check | Result |
|---|---|
| `npm test` | Exit 0. 2 files, 29 tests passed, including 7 accepted S4 tests and 22 S5 tests. Synthetic Fetch covered validation, keyboard and IME, mobile navigation controls, drafts, write-before-POST and storage error, accepted/completed/failed replay, refusals and ambiguity, reload and same-key reconciliation, duplicate suppression and reply links, bounded non-overlapping polling, conversation switches, and explicit failed/stale and ambiguous Retry. |
| `npm run typecheck` | Exit 0 after the production build. The first test typecheck found an unsupported Testing Library option, which was removed before the passing run. |
| `npm run build` | Exit 0. Next.js 15.5.31 compiled, checked types and prerendered all 4 static pages. |
| Synthetic HTTP fixture smoke | Exit 0. Used an ephemeral loopback port and exercised CORS, create, queued/running/completed, completed replay and reply links, response loss before and after admission, failed replay, failed Retry, and stale recovery with a later queued row. The sandbox denied the initial loopback connection with EACCES, so the smoke ran with command-specific outside-sandbox approval. No persistent backend, database or provider was used. |
| `git diff --check` | Exit 0. Git emitted Windows line-ending normalization notices. |

## Source checkpoint

Source `main`, HEAD, local tracking and live default main were verified at `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88` before work. The index was empty and all 48 accepted paths matched the combined manifest. The six known operational artifacts were accounted for. At postflight, HEAD and tracking main remained at that SHA, the index was empty and 46 accepted fingerprints still matched. Composer integration overlaps the two accepted S4 files `page.tsx` and `conversations.ts`. Three S5 paths are new.

| Path | Working-tree status | SHA-256 |
|---|---|---|
| `frontend/scripts/s5-synthetic-api.mjs` | `??` | `AE1F82700B207E630B6AC0006175663C365779AE49B3C211A519D7D3C856FC07` |
| `frontend/src/app/chat.test.tsx` | `??` | `EA531703264CB86E9400D40ADC97AD76B64F65B3FA37C5A8FB035881D6B8DBF4` |
| `frontend/src/app/page.tsx` | `M` | `95AB769240624AF5B3BB11B2E91449561EB569C956D29F6CDED761ED564B508D` |
| `frontend/src/lib/conversations.ts` | `??` | `6607FA2CFB656F384146C358F45D99A475CF41CAEA9599A7ED04673CDA68ABFD` |
| `frontend/src/lib/use-chat.ts` | `??` | `8A02D9A21EE8312CDF112082ED58183139A9023BA1E9EF31EBAF4467D00C350D` |

## Manual browser walkthrough for Ayush

Run this from the same reviewed source checkout. Leave the actual backend stopped. The synthetic fixture holds only in-memory test data and advances its queued work as history is polled.

1. Open a local PowerShell window and start the synthetic API. Proceed only after it prints `S5 synthetic API ready at http://127.0.0.1:8000`.

   ```powershell
   Set-Location 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\frontend'
   node .\scripts\s5-synthetic-api.mjs
   ```

2. Open a second local PowerShell window and start the built frontend. Open `http://127.0.0.1:3000` in a fresh tab.

   ```powershell
   Set-Location 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\frontend'
   npm run start
   ```

3. Click **New conversation**. Confirm the new row is selected and empty. Open DevTools **Network** and enable **Preserve log**. In **Message**, type `Synthetic hello`, press Shift+Enter, and type `second line`. The textarea should hold both lines without sending. Press Enter and check one `POST /api/v1/chat` with the three expected fields, HTTP 202, one persisted user row, and the **Queued → Running → Completed** progression. The fixture uses a roughly 4-second initial queue and 6-second running window advanced by history reads. The reply says `Synthetic assistant reply.` Click **View original message** and verify it targets the submitted row. Try Enter during active IME composition if an IME is available. It should leave the message unsent.
4. Create a second conversation and type `Draft B` without sending. Switch to the first conversation, type `Draft A`, then switch back to the second. Confirm it still contains `Draft B`. At a 390 × 844 viewport, use **Show conversations** to switch and verify the menu closes on selection, the composer fits and the Send button is reachable. Return to the desktop viewport.
5. In a new conversation, send the exact text `Synthetic loss before acceptance`. Expect the unconfirmed submission and a failed network request. Reload the same tab, reopen that conversation and wait for its history GET. Verify the pending text is restored and no POST has been issued by the reload. Click **Resend same submission** once. Compare both POST payloads in Network. The message, UUID key and conversation ID should match exactly. Confirm one user row and one linked reply.
6. In another new conversation, send `Synthetic loss after acceptance`. The first POST will lose its response and the persisted row is hidden for 6 seconds. Reload the same tab and reopen the conversation. After at least 6 seconds from the original POST, click **Recheck history**. Verify the outbox item clears when the persisted row appears, without a second POST, and that the eventual reply links to that row.
7. In a new conversation, send `Synthetic fail`. After Queued and Running, check **Failed**, the provider timeout label, and the separate note that the provider marked it non-retryable. Confirm no Retry request has been sent. Click **Retry** and check for one bodyless JSON POST ending in `/retry` using the original user ID. The same user row should progress to completion and gain a linked reply.
8. In a new conversation, send `Synthetic stale`, then send `Waiting behind stale`. Once the first row shows **Recovery required**, confirm the later row stays queued. Click **Retry** on the stale row. It should show **Recovery queued** using the same ID. While work is active, switch to another conversation. Confirm no previous message appears there. Switch back and observe the original finishing before the waiting row. Use **Recheck history** whenever needed.
9. Close the synthetic tab and stop both local processes with Ctrl+C. Record observed desktop/mobile behavior, any failing step and the relevant status codes. Persistent integration, backend restart, two-tab ordering against the real backend and formal M4 acceptance belong to S6.

Stopped at S5 review. No backend code, schema or dependencies changed in S5. The source patch remains local.
