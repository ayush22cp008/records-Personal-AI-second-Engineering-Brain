**Independent peer review — M3-S5 consolidated corrections**  
**Reviewer:** Grok (independent)  
**Date:** 30 December 2026 IST  
**Reviewed source:** Draft PR #5 — `feat/m3-s5-consolidated-corrections` @ `f1dd29c93648a9831299353681f6e4e4ab6359bc` (base: main @ `c3f662f9da9e863d4070b9828b908c64abe49664`)  
**Records references:** Instruction @ `02550ab2...`, Codex report @ `3b3503ba...`, plus Stage A / Claude / reconciliation context as linked in the review request.  
**Access:** Confirmed via GitHub API + raw file/diff retrieval of the exact 13 paths (README.md, backend/.env.example, the 11 backend modules, and the new `backend/tests/test_s5_corrections.py`). No local clone, no test execution environment matching the isolated PostgreSQL 19 fixture, no live Groq, no DB writes, no source modification.

### Verdict
**PASS FOR MANUAL VERIFICATION**

The corrected source and new tests implement the approved scope (B1, B2, B3/F8, F2, F3, F5, F6 and related privacy/ownership contracts) without introducing material regressions or security issues visible on static inspection. Codex-reported results (138 passed / 0 skipped / 1 existing warning) remain secondary evidence only; they were not independently re-executed here. No formal M3 acceptance or merge authority is claimed. Remaining gates are Ayush live/manual verification + acceptance.

### Scope confirmation
All 13 paths match the PR files list and the review-request checklist. Changes stay inside the approved instruction and Ayush’s final policy decisions (best-effort timing 30 s / 90 s / 120 s ceiling, ≤2 automatic retries; valid late completion while ownership is retained; default `openai/gpt-oss-120b` + nonempty configurable model ID only; recovery thresholds PENDING 30 s / PROCESSING 150 s / FAILED immediate / COMPLETED rejected; user-triggered only; deferred items left deferred).

### Key verification (confirmed by code)

**B1 – Supported driver + safe lazy errors**  
`backend/app/db/session.py`: `make_url` + exact `url.drivername != "postgresql+psycopg"` raises `DatabaseUnavailableError` (credential-free, `from None`). Engine creation is locked and lazy; health path remains available. Unsupported/malformed/async/other drivers and missing-driver import are normalized to 503 without leaking markers or raw exceptions. Confirmed.

**B2 – Unexpected model init/invocation normalization + fenced FAILED**  
`backend/app/llm/service.py` (`generate_single_turn` boundary) and `groq_adapter.py`: catch only `Exception` (not `BaseException`), log exception *type only*, raise clean `ModelError` (CONFIGURATION_ERROR 500 or PROVIDER_ERROR 502). When a user attempt already owns PROCESSING, existing fenced terminal write to FAILED is used; ownership loss yields 409; persistence failures surface safe DB envelopes without falsely claiming FAILED. Confirmed by inspection of the generation path and the new tests that assert single FAILED user row + no assistant insert.

**Privacy / validation / diagnostics (F2, F6, F5)**  
- `conversation_errors.py`: RequestValidationError on chat/conversation/dev paths returns a sanitized 422 envelope (no body echo).  
- `schemas/chat.py`: explicit NUL rejection on input.  
- Provider output containing `\x00` is rejected at the model boundary before reply insert.  
- Offset bounds respect PostgreSQL bigint range.  
- Config conversion and startup diagnostics suppress raw parser chains.  
Tests repeatedly assert that the synthetic marker never appears in response bodies or logs. Confirmed.

**F3 – Transient manual vs automatic retry**  
Adapter retains the approved automatic-retry limits and budget; lease expiry remains a user-triggered eligibility signal only, not proof the prior provider call stopped and not an automatic retry. Confirmed against policy statements.

**Ownership, rollback, commit-error handling**  
`services/chat.py` keeps the claim → generate → finish_attempt (fenced) pattern. Commit-failure tests (new) leave the user in PROCESSING with attempt ownership intact and return a retryable DATABASE_UNAVAILABLE envelope; no duplicate assistant rows. Confirmed by the new test assertions and the `_transaction` / `_finish` structure.

**Docs (B3/F8)**  
README and `.env.example` now document the exact driver, loopback-only posture, privacy rules, isolated test target, and current model default. Syntax of the PowerShell/Python blocks is consistent with the changes.

**Test quality**  
`test_s5_corrections.py` is focused, uses the existing chat fixtures + fakes, covers the exact correction surfaces (unsupported drivers, missing driver, factory/SDK/invocation failures, ownership replacement, NUL output, offset bounds, commit rollback, privacy markers). No live provider or main-DB interaction. Coverage of the scoped items is adequate; it does not claim to re-prove the entire prior suite.

### Findings
No high- or medium-severity acceptance blockers identified in the reviewed diff.

- **Low / observation (non-blocking):** Full-suite execution and the exact isolated-PostgreSQL-19 post-condition counts remain Codex-reported only. Independent re-run was not possible in this review environment.  
- **Low / observation:** Live end-to-end sequence (send → controlled failure → recovery → restart durability) is still required for AC4/AC7/AC8/AC11.  
- No new in-scope security or privacy leakage patterns found. Deferred items (F4 constraint names, F9 host protection, F10 dependency patch, F11 idempotency, multi-model, etc.) were correctly left untouched.

### Access limitations & test evidence
- Static review of the published PR head + raw files only.  
- No pytest execution, no PostgreSQL 19 fixture, no synthetic runtime beyond what the source itself declares.  
- Codex claim of 138/0/1 is accepted as secondary evidence only; ChatGPT’s earlier non-execution of the suite is noted. Do not treat reports as substitute for the code that was reviewed.

### Remaining manual verification & acceptance gates
1. Ayush (or delegated) live HTTP + isolated PostgreSQL sequence covering success, controlled provider/DB failure, ownership fencing, late completion, and restart durability.  
2. Confirmation that fixture tables return to the expected empty state at revision 0001_initial.  
3. Final decision on merge / M3 acceptance (this review has no authority).  
4. Any subsequent ChatGPT reconciliation of this Grok review.

**Stop.** Ready for ChatGPT reconciliation and Ayush decision. No source changes were made.
