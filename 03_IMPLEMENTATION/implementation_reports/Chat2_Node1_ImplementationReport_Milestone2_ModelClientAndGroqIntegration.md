# Chat 2 — Node 1 — Step 1 Milestone 2
## Antigravity Implementation Report: ModelClient and Groq Integration

**Project:** Personal AI Engineering Brain
**Chat:** 2
**Node:** 1
**Project Day:** Day 1
**Step:** 1 — Personal Coding Partner
**Milestone:** 2 — ModelClient and Groq Integration
**Approval Reference:** `06_APPROVALS/approved/Chat2_Node1_Approval_Step1_Milestone2_ModelClientAndGroqIntegration.md`
**Plan Reference:** `03_IMPLEMENTATION/plans/Chat2_Node1_M2_ImplementationPlan_ModelClientGroq.md`
**Source Branch:** `feat/m2-modelclient-groq` (https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/tree/feat/m2-modelclient-groq)
**Commit History:** `86a441c` -> `d7fff04` -> `3b3c212` -> `7449b01444c2be3098425e518211f99e3a658603`
**Status:** READY FOR FINAL REVIEW & AYUSH ACCEPTANCE (not marked accepted)

## 1. Groq SDK Version & Parameter Support

- **Installed Groq SDK:** `groq==0.37.1` (pinned `groq==0.37.1` in `backend/requirements.txt`).
- **Selected model:** `openai/gpt-oss-120b` (only approved shared model; no routing or second provider).
- **Supported request parameters used:** `groq 0.37.1` supports `chat.completions.create(..., model=..., messages=..., max_completion_tokens=..., reasoning_effort=..., timeout=...)` for `openai/gpt-oss-120b`. Deprecated `max_tokens` is not used.
- **SDK retries disabled:** `groq.Groq(..., max_retries=0)` so all retry decisions remain strictly adapter-owned.

## 2. Total Request Duration Bound

- **Configuration:** `MODEL_MAX_TOTAL_DURATION_SECONDS` (default `90.0` seconds, validated as finite and `0 < value <= 120.0` in `Settings.__post_init__`).
- **Adapter hard ceiling:** `MAX_TOTAL_DURATION_CEILING_SECONDS = 120.0` (cannot be bypassed by config or request overrides).
- **Enforcement** (`backend/app/llm/groq_adapter.py`):
  - Computes `deadline = monotonic_fn() + min(max(0.0, request.max_total_duration_seconds), 120.0)`.
  - Before each attempt, checks `remaining = deadline - monotonic_fn()`; if `remaining <= 0`, raises `ModelError(TIMEOUT, retryable=True, status_code=504)`.
  - Clamps each attempt's SDK timeout to `min(request.timeout_seconds, remaining)`.
  - Before any retry sleep, `_sleep_within_budget` checks `wait_seconds >= remaining`; if true, stops retrying without sleeping and raises `TIMEOUT` (504).

## 3. Retry Policy, Backoff/Jitter, and Error Mapping

- **Maximum retries:** `2` retries after initial attempt (3 total attempts max).
- **Backoff & jitter:** `0.5 * (2 ** attempt_index) + random.uniform(0.0, 0.25)` seconds (attempt 0: `0.5–0.75s`, attempt 1: `1.0–1.25s`).
- **`Retry-After`:** parsed as numeric seconds or HTTP-date (`email.utils.parsedate_to_datetime`) on both `RateLimitError` (429) and 5xx `APIStatusError`. If `Retry-After > 30s`, retrying stops immediately.

| Provider Condition | Retryable? | Normalized `ModelErrorCode` | HTTP Status |
|---|---|---|---|
| Missing `GROQ_API_KEY` | No | `CONFIGURATION_ERROR` | 500 |
| `AuthenticationError` (401), `PermissionDeniedError` (403) | No | `AUTH_ERROR` | 401 / 403 |
| `BadRequestError` (400), `NotFoundError` (404), `UnprocessableEntityError` (422) | No | `INVALID_REQUEST` | 400 / 404 / 422 |
| `RateLimitError` (429) with `Retry-After > 30s` | No | `RATE_LIMITED` | 429 |
| `RateLimitError` (429) exhausted | Yes | `RATE_LIMITED` | 429 |
| `APITimeoutError` or total-duration exceeded | Yes | `TIMEOUT` | 504 |
| `APIConnectionError` exhausted | Yes | `TRANSIENT_FAILURE` | 503 |
| 5xx `APIStatusError` with `Retry-After > 30s` | No | `TRANSIENT_FAILURE` | 5xx |
| 5xx `APIStatusError` exhausted | Yes | `TRANSIENT_FAILURE` | 5xx |
| Empty choices / blank content | No | `EMPTY_OUTPUT` | 502 |
| `finish_reason == "length"` | No | `TRUNCATED_OUTPUT` | 502 |
| Other provider / unexpected error | No | `PROVIDER_ERROR` | 502 / status |

All client-facing error messages are sanitized (no API keys, stack traces, or raw provider payloads).

## 4. Automated Tests Executed & Actual Results

Command executed in `backend/.venv`:
``powershell
.\.venv\Scripts\python.exe -m pytest -v
``
Result: **`48 passed, 1 warning in 0.63s`** (exit code `0`).

Breakdown:
- `tests/test_config.py` (16 tests): defaults (`openai/gpt-oss-120b`, `2048`, `medium`, `90.0`, `2`, `30.0`, `30.0`) + rejection of invalid/non-finite/over-ceiling values.
- `tests/test_dev_route.py` (6 tests): `POST /api/v1/dev/model-check` disabled (404) outside `APP_ENV=development`; enabled in development; safe `ModelError` mapping.
- `tests/test_groq_adapter.py` (21 tests; includes `test_5xx_http_date_retry_after_under_cap_retries`): success+usage, `max_completion_tokens` (no `max_tokens`), `reasoning_effort`, empty/truncated output, transient 500 retry, `Retry-After` numeric & HTTP-date on 429 and 5xx, `Retry-After > 30s` immediate stop, total-duration stop before sleep, per-attempt timeout clamping, connection/rate-limit/timeout exhaustion, 401/403/400/404/422 no-retry + no secret leak.
- `tests/test_health.py` (1 test): `GET /api/v1/health` returns HTTP 200 `{"status":"ok"}`.
- `tests/test_prompts_service.py` (4 tests): role separation, empty message rejection, approved model/config/`reasoning_effort` propagation, normalized `INVALID_REQUEST`.

Non-blocking warning: `StarletteDeprecationWarning` from `fastapi.testclient` regarding `httpx` vs `httpx2`.

## 5. Repository References

- **Source branch:** https://github.com/ayush22cp008/Personal-AI-second-Engineering-Brain/tree/feat/m2-modelclient-groq
- **Latest source commit:** `7449b01444c2be3098425e518211f99e3a658603`
- **Records repository:** https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain (`main`)

**Do not merge, deploy, start M3, or mark M2 accepted. Pending Ayush review and real local Groq verification.**

## 6. Post-Review Test Reliability Fixes (27 December 2026)

Following direct source review, two test-only corrections were committed to the M2 source branch:

- `backend/tests/test_groq_adapter.py`: the HTTP-date `Retry-After` test now freezes the adapter clock and asserts the exact five-second wait. This prevents ordinary exponential backoff from satisfying the test accidentally.
- `backend/tests/test_config.py`: the defaults test now removes `MODEL_MAX_TOTAL_DURATION_SECONDS` and other relevant environment overrides, and stubs `load_dotenv()` so a developer's local `.env` cannot affect the defaults assertion.

Source commits:
- `34c34924d1965b19a46766d9fce6286377db9ea0` — verify HTTP-date `Retry-After` is honored.
- `64e200f0abeb9368ec6157de39e75a1477b151a0` — isolate settings defaults from local environment.

**Post-fix automated test verification (reported by Ayush, 27 December 2026):**

Ayush reran the full suite locally from the backend directory using:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Result: **48 passed, 1 warning in 0.65s** (Python 3.11.7, pytest 8.4.2, Windows win32).

Reported test breakdown:
- `tests/test_config.py`: 16 passed.
- `tests/test_dev_route.py`: 6 passed.
- `tests/test_groq_adapter.py`: 21 passed, including HTTP-date `Retry-After` coverage.
- `tests/test_health.py`: 1 passed.
- `tests/test_prompts_service.py`: 4 passed.

The sole warning is a `StarletteDeprecationWarning` from `fastapi/testclient.py`: using `httpx` with `starlette.testclient` is deprecated; install `httpx2` instead. It did not fail the test run.

**Evidence provenance:** This is Ayush's reported local test result; ChatGPT did not execute the suite independently. The post-fix result supersedes the earlier pre-fix test result.

**Real local Groq API verification (reported by Ayush, 27 December 2026):**

Ayush confirmed a successful live request through Swagger UI to `POST http://127.0.0.1:8000/api/v1/dev/model-check`.

Request:
```json
{
  "message": "Explain the difference between an API and a database in simple terms."
}
```

Observed result:
- HTTP **200 OK**.
- Returned model: `openai/gpt-oss-120b` (the approved model).
- `finish_reason: "stop"` (normal completion; no truncation reported).
- Usage: 127 prompt tokens, 491 completion tokens, 618 total tokens.
- Response content: a coherent Markdown explanation comparing APIs and databases, including a comparison table.
- Response content type: `application/json`.

**Evidence provenance:** The live request and response details are user-reported from Ayush's local Swagger UI test. ChatGPT did not independently call the user's local server or Groq account.

This provides user-reported real-provider evidence for AC3 (service → ModelClient interface → Groq adapter → Groq API → normalized response). The full automated suite also passed after the two test reliability fixes.

**Remaining:** Final source/report review and Ayush's explicit M2 acceptance. M2 is not yet marked accepted. No merge, deployment, or M3 authorization is implied.
