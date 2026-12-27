File aur uske referenced documents padh kar task karta hoon.

Ab source repo ka backend code dekhta hoon.

## M3 Plan Review: Ready after important corrections

Maine dono M3 documents aur `main` (`16d537d`) ka backend code padha. Ye static review hai; koi code ya test run nahi kiya, aur koi file modify nahi ki. Plan ka source baseline code se match karta hai, lekin approval se pehle ye 4 cheezein fix karo.

### 1. CRITICAL: `PENDING` message hamesha ke liye atak sakta hai

- **Plan section:** §5.3, §6.5, §7.2, §7.4
- **Problem:** `PENDING` commit ke baad aur claim se pehle process crash ho (ya claim wali DB call fail ho), to row `PENDING` reh jayegi. Retry sirf `FAILED` ya stale `PROCESSING` claim karta hai, isliye us message ka koi recovery path nahi hai. §7.4 ka "message remains recoverable" wala claim is design se poora nahi hota.
- **Minimal correction:** retry ko ek threshold se purana `PENDING` (`created_at` se) bhi atomically claim karne do, aur is failure window ka test add karo. Ye AC8 ke "failed message" scope ko thoda badhata hai, isliye tumhara explicit OK chahiye.
- **Affected:** AC7, AC8, AC9, AC11

### 2. IMPORTANT: Success path mein fencing race-safe nahi likhi

- **Plan section:** §7.1 step 4, §7.3
- **Problem:** "verify, then insert, then update" ek transaction mein hone se bhi PostgreSQL ke default `READ COMMITTED` mein atomic check nahi banta. Verify ke baad doosra request lease reclaim kar sakta hai, aur purana worker phir bhi apna response save kar dega. Unique index duplicate rokega, stale result nahi.
- **Minimal correction:** pehle conditional `UPDATE ... SET status='COMPLETED' WHERE id=:id AND status='PROCESSING' AND generation_attempt_id=:attempt RETURNING id` chalao. Row mile tabhi usi transaction mein assistant row insert karo.
- **Affected:** AC7, AC9

### 3. IMPORTANT: API contract abhi final nahi hai

- **Plan section:** §6, §6.4, §13 point 3
- **Problem:** AC6 kehta hai ki payload details implementation se **pehle** plan mein honi chahiye, par plan unhe baad ke liye chhodta hai. Do concrete risks:
  - M2 `dev_routes.py` jaisa `status_code` pass-through copy hua to Groq ka `401` client ko apne auth failure jaisa dikhega.
  - Sirf `min_length=1` se `"   "` save ho jayega, phir `ModelService` use reject karega, aur ek aisa `FAILED` message banega jo kabhi succeed nahi hoga.
- **Minimal correction:**
  - Request/response/error schemas likho.
  - Message ko persist karne se pehle trim aur validate karo, max length fix karo (M2 mein 4000 hai).
  - Mapping fix karo: `RATE_LIMITED` 429, `TIMEOUT` 504, `TRANSIENT_FAILURE` 503, `CONFIGURATION_ERROR` 500, baaki provider errors 502. Not found 404, state conflict 409, validation 422.
  - Failure body mein `error_code`, `message`, `retryable`, `message_id` aur `status` rakho.
- **Affected:** AC6, AC8, AC10

### 4. IMPORTANT: DB errors ka handling aur log privacy defined nahi

- **Plan section:** §4, §6, §10
- **Problem:** unhandled SQLAlchemy/Psycopg exception ke traceback mein bound parameters ya failing row aa sakti hai, yani poora message content logs mein. "Full prompts log mat karo" likhne se ye nahi rukta. Missing `DATABASE_URL` par app ka behaviour bhi clear nahi hai; startup par required banaya to health endpoint aur existing M2 tests toot sakte hain.
- **Minimal correction:**
  - Engine par `hide_parameters=True` lagao.
  - Central `SQLAlchemyError` handler banao jo safe response de (unavailable par 503) aur sirf exception type/SQLSTATE log kare, `str(exc)` ya traceback nahi.
  - `database_url` ko default do aur DB connection lazy rakho.
- **Affected:** AC1, AC10

### Ye decisions unchanged rakho
- No deletion, metadata-only listing, aur LLM ko sirf current message.
- Synchronous SQLAlchemy aur routes; existing `ModelClient`/Groq boundary reuse.
- Groq call ke time koi DB transaction ya row lock nahi.
- Attempt UUID fencing, lease recovery aur assistant response par partial unique index.
- Exactly-once provider execution ka claim nahi.
- Real PostgreSQL integration tests, explicit Alembic migrations, automated tests mein fake model.

### Verdict: **Ready after important corrections**

Design ki direction sahi hai, redesign ki zarurat nahi. Ye 4 corrections plan mein add karke implementation approve kar sakte ho.
