# Chat 8, Node 1 — Codex S5 browser verification and evidence report

**Status: Ready for Codex execution when Ayush hands off this instruction.** Codex owns the browser interactions, request capture, comparison, verification, and report. Ayush reviews the result and retains formal acceptance.

## Pinned scope

- [Original M4 plan, S5 and AC6](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/31926c5ad505c24af15a5143c73b1e97b58d359a/03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md#stage-plan-and-dependencies)
- [Approved S5 implementation instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/80a403f970b62876591d9a8e2cd19d4119ee805a/03_IMPLEMENTATION/prompts/Chat8_Node1_Instruction_M4S5ChatComposerSendRetry.md)
- [S5 implementation report, source fingerprints, and walkthrough](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/59d1e49137e15efa3264e76198808ff95219c70c/03_IMPLEMENTATION/implementation_reports/Chat8_Node1_ImplementationReport_M4S5ChatComposerSendRetry.md)

The basic synthetic Send and linked reply already passed in Ayush's browser. Ayush's later screenshots show two different keys accepted for the same text and conversation, with two user/reply pairs. The screenshots do not establish which UI action generated the second key. A controlled Chrome run in Chat 8 observed the same-key resend and passed the other remaining cases. Reuse this context and produce one reproducible, attributable browser evidence record. Do not infer what Ayush clicked.

## Execute the browser checks

1. Confirm the source and fixture match the S5 report's five SHA-256 fingerprints and accepted baseline. Use the existing Next.js build or run the local frontend at `http://127.0.0.1:3000` as directed in the report. Start a fresh in-memory S5 fixture from `frontend/scripts/s5-synthetic-api.mjs` and an isolated browser context. Use the local approved origin. Avoid reusing Ayush's session storage or resetting/stopping user-owned processes. If another server occupies the API port, isolate the fixture on loopback and route only the automated browser's API requests to it. Report whether requests used the direct API or an isolated route. Keep browser tooling outside the source package and preserve the source and lockfile.
2. In a new conversation, type `Synthetic loss before acceptance` and click **Send** exactly once. Capture the first outgoing POST payload and the connection drop. Reload that same tab, reopen that conversation, and wait for the successful history GET. Assert reload made zero automatic send POSTs. Click **Resend same submission** exactly once, without typing the message again. Capture the second POST payload and the 202 response. Assert both payloads have identical `idempotency_key`, `conversation_id`, and `message`; the response echoes the key; the final history contains exactly one user row and one reply linked to it.
3. Run a separate control in a new conversation. Intentionally press the regular **Send** button twice with identical ordinary text, after the first admission is confirmed. Assert the two submissions have different keys and each produces its own user row and linked reply. Label this evidence separately from the recovery case.
4. Cover the remaining S5 browser flows from the pinned walkthrough. Use independent conversations so fixtures and request counts remain attributable:

| Case | Required browser and network evidence |
|---|---|
| Loss after acceptance | Send `Synthetic loss after acceptance`. Reload the same tab and reopen the conversation. After at least six seconds from the original POST, click **Recheck history**. Verify the saved user row appears, the outbox item clears, and one reply links to that row. There must be no second Send POST. |
| Explicit failed-message Retry | Send `Synthetic fail`. Wait for **Failed**. Confirm the persisted failed row, safe provider status, and zero automatic Retry requests. Click **Retry** once. Capture one JSON Retry POST against the original message ID and verify the same user row completes and receives one linked reply. |
| Stale recovery and switch | Send `Synthetic stale`, then immediately send `Waiting behind stale`. When the first message shows **Recovery required**, verify the later message is still queued and click **Retry** once. Observe **Recovery queued**, switch to another conversation while it runs, and confirm neither message appears there. Switch back and verify the stale message completes before the waiting message, with both messages and their linked replies remaining in the original conversation. |
| Composer, mobile and drafts | Confirm Shift+Enter adds a newline without a POST and Enter sends once; exercise IME handling if automation can reliably represent it, otherwise cite the existing component test and mark manual IME unverified. On a phone-width viewport, assert navigation closes after selection, Send is reachable, and each conversation retains its own draft. |

5. On a mismatch, capture the precise browser action, POST sequence/status, key equality, and history count. Report whether the mismatch reproduces in the isolated setup. If a product defect is found, stop at review with reproduction evidence. Source changes, real API/database/provider use, migrations, and deployment are outside this instruction. Stop only the processes started for this verification.

## Report

Save one report at `04_TESTING/test_results/Chat8_Node1_TestResult_M4S5AutomatedBrowserVerification.md` in the GitHub Records repo and return its commit-pinned link. Include source and fixture fingerprints, browser and transport setup, pass/fail for each case, number of send/retry POSTs, and the decisive evidence for **same-key recovery versus two deliberate Sends**. Use masked UUIDs or equality assertions, with only synthetic message text. Record any unverified checks or deviations and the final source status. This is S5 verification evidence; acceptance remains with Ayush, and S6 owns persistent integration and final M4 acceptance.
