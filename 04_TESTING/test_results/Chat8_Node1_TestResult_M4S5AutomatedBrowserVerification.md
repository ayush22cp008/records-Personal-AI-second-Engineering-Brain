# Chat 8, Node 1 — M4-S5 automated browser verification

**Result: Six browser cases passed.** The controlled run distinguished same-key recovery after a lost response from two deliberate Sends with identical text. Browser runner exit `0`. Formal S5 acceptance remains with Ayush.

[Pinned verification instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/4e4f007c58bc84584f2e651c501c221bb75fb9f8/03_IMPLEMENTATION/prompts/Chat8_Node1_Instruction_M4S5AutomatedBrowserVerification.md) · [S5 implementation and accepted fingerprints](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/59d1e49137e15efa3264e76198808ff95219c70c/03_IMPLEMENTATION/implementation_reports/Chat8_Node1_ImplementationReport_M4S5ChatComposerSendRetry.md)

## Setup and reproduction

- Rebuilt the reviewed Next.js 15.5.31 production frontend with `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000`. Build exited `0`. Used headless Google Chrome `159.0.8154.113` and cached Playwright Core `1.66.1`, kept outside the source tree. Each case used a fresh Chrome context and its own conversation. The recovery case reloaded the same tab inside its context.
- Both well-known loopback ports were occupied in the browser execution environment. The initial startup probes stopped before browser interaction because the owned Next process returned `EADDRINUSE`. The completed run kept browser URLs at `http://127.0.0.1:3000` and `http://127.0.0.1:8000`, routing requests from its isolated Chrome contexts to its own production frontend and fresh synthetic fixture on ephemeral loopback ports. In the completed run, the fixture used port `53817`. Other origins were blocked. This was a browser-only isolated route. No user-owned server or browser storage was used or stopped.
- The runner captured browser request, response and failure events. It matched fields and reply IDs in memory and emitted equality assertions, status codes and row counts. The fixture closed the first connection in each loss scenario and the browser recorded `net::ERR_CONNECTION_CLOSED`. Final rows and associations were checked from successful browser history GETs and rendered history. Browser timing was real elapsed time.
- Local runner `s5-browser-controlled.mjs` has SHA-256 `587B0D7DDC2B5CB602A8DD856543F96377DEC53B679D8B2061E4F790349C4DE1`. On this checkout, the reproducible command from a local PowerShell is:

  ```powershell
  Set-Location 'C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\frontend'
  $env:NEXT_PUBLIC_API_BASE_URL = 'http://127.0.0.1:8000'
  npm run build
  if ($LASTEXITCODE -eq 0) { node 'C:\Users\ayush\.codex\visualizations\2027\01\01\01a2d193-b768-7281-9473-03a26dd34a1b\s5-browser-controlled.mjs' }
  ```

## Browser evidence

| Case | Result | Send POSTs | Retry POSTs | Browser and network observations |
|---|---|---:|---:|---|
| Loss before acceptance | Pass | 2 | 0 | Clicked regular **Send** once for `Synthetic loss before acceptance`. The first connection closed. Reloaded the same tab and reopened the same conversation. A successful history GET returned zero rows and reload sent zero POSTs. Clicked **Resend same submission** once without retyping. The two payloads matched for `idempotency_key`, `conversation_id`, and `message`. HTTP 202 echoed the same key. The outbox cleared and final history had one matching user row and one linked reply. |
| Two deliberate Sends | Pass | 2 | 0 | Clicked regular **Send** with `Identical ordinary synthetic text`. After HTTP 202 and persisted history confirmation, retyped the same text and clicked regular **Send** again. Both requests returned 202 for the same conversation and text. The two keys differed, each acknowledgement echoed its own key, and the server allocated two distinct user IDs. Final history had two user rows and one linked reply per user row. |
| Loss after acceptance | Pass | 1 | 0 | Sent `Synthetic loss after acceptance` once and observed the connection close. Reloaded and reopened the same conversation. Clicked **Recheck history** 6,210 ms after the original POST. The successful GET matched the original key and cleared the outbox. One user row and one linked reply remained. No second Send POST occurred. |
| Explicit failed-message Retry | Pass | 1 | 1 | `Synthetic fail` reached persisted Failed. The browser displayed the safe timeout explanation and the provider's non-retryable status. Before clicking **Retry**, zero Retry POSTs occurred. One click sent one bodyless `application/json` POST to the original user ID and returned 202 for that same ID and key. That user row completed with one linked reply. |
| Stale recovery and switch | Pass | 2 | 1 | `Synthetic stale` showed Recovery required while `Waiting behind stale` remained queued. Explicit Retry returned 202 for the original stale ID. The browser showed Recovery queued, then Running. Switched to an empty conversation during Running and verified zero leaked rows. After switching back, history captured the stale user complete with its linked reply while the waiting user was still queued. Final history contained both original users with their two linked replies in completion order. |
| Composer, phone-width navigation and drafts | Pass | 1 | 0 | Shift+Enter inserted a newline with zero Send POSTs. Plain Enter sent the exact multiline text once and returned 202. At 390 × 844, selection closed navigation, Send was visible and reachable, and drafts survived switching between two conversations. Native browser IME was not exercised. The existing component test covers composition events. |

The earlier screenshots establish that the same text and conversation were accepted with two different keys and produced two pairs. They do not establish the action that created the second key. The isolated browser run did not reproduce a key change on the explicit recovery action. The separate deliberate-Send control reproduced the two-key, two-pair outcome through two observed regular Send clicks.

## Source postflight

The preflight and postflight matched all 51 expected product paths, including the five S5 files below and the remaining accepted backend and S4 baseline. The six known operational artifacts were accounted for. Source branch `main`, HEAD and tracking main were `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`. The index was empty and `git diff --check` exited `0`. No source or lockfile changes were made during verification.

| Path | SHA-256 |
|---|---|
| `frontend/scripts/s5-synthetic-api.mjs` | `AE1F82700B207E630B6AC0006175663C365779AE49B3C211A519D7D3C856FC07` |
| `frontend/src/app/chat.test.tsx` | `EA531703264CB86E9400D40ADC97AD76B64F65B3FA37C5A8FB035881D6B8DBF4` |
| `frontend/src/app/page.tsx` | `95AB769240624AF5B3BB11B2E91449561EB569C956D29F6CDED761ED564B508D` |
| `frontend/src/lib/conversations.ts` | `6607FA2CFB656F384146C358F45D99A475CF41CAEA9599A7ED04673CDA68ABFD` |
| `frontend/src/lib/use-chat.ts` | `8A02D9A21EE8312CDF112082ED58183139A9023BA1E9EF31EBAF4467D00C350D` |

The runner closed its Chrome contexts, fixture and owned frontend process. This run used synthetic data only. Manual native IME and persistent integration remain outside this evidence. Stopped at the S5 review checkpoint.
