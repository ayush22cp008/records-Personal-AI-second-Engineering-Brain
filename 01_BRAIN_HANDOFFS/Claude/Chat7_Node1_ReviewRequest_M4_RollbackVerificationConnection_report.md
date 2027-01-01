Main records repo se ye review request padh kar task execute karta hoon.

**Verdict: fix sahi hai, lekin abhi dobara test mat chalao.** Pehle PostgreSQL server log se connection failure ka reason dekho. Review pinned records aur public `main` (`5936039`) par based hai. M4 ke working changes (fixed `session.py`, naya test) wahan nahi hain.

**Verified**
- Maine SQLAlchemy 2.0.59 + SQLite par offline reproduce kiya: `commit` event hook mein exception aaye to `session.close()` ke baad bhi connection transaction ke andar hi pool mein wapas jaata hai. `invalidate()` se agla session naya connection leta hai.
- Bina fix ke agle session ko uncommitted row bhi dikhi. Yaani ye sirf test ki problem nahi, data integrity risk bhi tha.

**Fix par concerns**
- `invalidate()` rollback ki guarantee sirf tab deta hai jab COMMIT server tak pahuncha hi na ho. Ack lost hua to commit ho chuka ho sakta hai, isliye `CommitUnconfirmed` rakhna sahi hai.
- Server disconnect ke baad locks thoda late chhod sakta hai. Agle step mein 1s `lock_timeout` lage to ye race suspect karo (inferred).

**Connection error se kya pata chalta hai**
- Failure connect karte waqt hua, test body se pehle. Schema drift prove nahi hota.
- `sqlstate=none` se kuch conclude mat karo. psycopg connect errors mein ye normally khali hi hota hai, isliye sirf SQLSTATE capture karna kaafi nahi hoga.
- psql ka success driver path ya us run mein type kiya password prove nahi karta. Galat ya paste hua password possible hai, par **unknown** hai.
- **Record gap:** fail hone wale launcher (`isolated_pg_second_worker_diagnostic.py`) ka sirf hash record mein hai, source nahi. Literal comparison purane rollback launcher se hi ho sakta hai.

**Next action (ek hi)**

Failed run ke time ki server log entry dekho. Isme na naya connection banta hai, na password lagta hai. Path default install ka maana hai, aur admin PowerShell lag sakta hai.

```powershell
Get-ChildItem 'C:\Program Files\PostgreSQL\19\data\log\*.log' | Select-String 'FATAL|PANIC' | Select-Object -Last 10
```

- **`password authentication failed`:** launcher prompt par password dhyan se type karo (paste nahi).
- **Koi aur FATAL:** pehle wahi resolve karo.
- **Koi entry nahi:** confirm karo ki logging on hai aur us time ko cover karti hai. Phir native connect par redacted, allowlisted error message capture karwao.

**Blocker clear hone ke baad**
1. `session.py` ka SHA-256 `06DF6316…A66E` match karo, aur exclusive window lo.
2. Read-only preflight: `0003`, rows `0/0`, competing sessions 0, ROLLBACK, exit 0.
3. Sirf rollback test ek baar, fake provider ke saath. `1 passed`, exit 0 chahiye.
4. Tabhi alag approval se final serial regression (expected 306 passed), phir wahi postflight.

Genuine blocker sirf native connect failure hai. Fix abhi PostgreSQL par **unverified** hai, aur S1D/S2/S3 open hi rahenge.

Isko records ke liye `Chat7_Node1_ReviewRequest_M4_RollbackVerificationConnection_report.md` naam se save kar doon?
