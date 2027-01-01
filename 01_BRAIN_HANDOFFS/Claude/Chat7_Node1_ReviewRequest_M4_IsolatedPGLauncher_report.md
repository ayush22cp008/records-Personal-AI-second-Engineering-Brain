Pehle review request, project context aur records-repo workflow padh leta hoon, phir task execute karunga.

**Verdict: abhi retry mat karo.** Import wala fix narrow aur sahi hai, lekin do aur cheezein run ko kharab kar sakti hain.

## Root cause
- **VERIFIED (code se):** `python ... launcher.py` mein `sys.path[0]` launcher ka folder hota hai, `backend` nahi. `-E` ki wajah se `PYTHONPATH` bhi ignore hoga. `alembic.ini` ka `prepend_sys_path = .` tabhi lagta hai jab `command.upgrade` chalta hai, aur `app.config` usse pehle import ho raha hai.
- **INFERRED:** screenshot wala `ModuleNotFoundError` yahi tha, aur DB abhi bhi 0002 par hai. Fresh preflight se confirm karna hoga.

## Minimum corrections
**1. Import path (blocker).** `run_child` mein third-party imports ke baad aur password prompt se **pehle**:
- `backend = Path.cwd().resolve()` lo, expected absolute path se match karo, aur `app/config.py` aur `alembic/env.py` check karo.
- `sys.path.insert(0, str(backend))`
- Wahin `app.config` import karo aur verify karo ki uski `__file__` isi backend ki hai.

**2. Pytest summary filter (evidence blocker).** 60 seconds se lamba run `in 75.10s (0:01:15)` print karta hai. Current regex `fullmatch` usse drop kar dega, aur pass/skip counts kho jayenge. Regex ke end mein `(?: \(\d+:\d\d:\d\d\))?` add karo, aur `deselected|xfailed|xpassed` bhi allow karo.

**3. Read-only deadline (procedure).** 180s mein password, 4 batches aur byte-for-byte comparison realistic nahi hai. Timeout ki yahi wajah lagti hai (**INFERRED**).
- Deadline 600s karo, `-P pager=off` add karo, aur batches `\i file.sql` se chalao.
- Live sirf identity, zero competing sessions aur 3 expected tables dekho. Full comparison transcript se karo, **upgrade se pehle**.
- Ye approved "har batch ke baad compare" rule se deviation hai, isliye tumhara approval chahiye.

## Offline proof (retry se pehle)
Same parent → child command, same sanitized env, synthetic password:
- **`offline-upgrade`:** `native_connect` ki jagah `OfflineDispatchReached` raise karo. Pass tab, jab output mein yahi naam aaye aur exit 1 ho. Isse `env.py` aur routing gate dono tak pahunchna prove hota hai.
- **`offline-collect`:** `pytest --collect-only` with DB blocked, exit 0. Purana ASGI smoke is stripped env se nahi chala tha.

Connection, provider aur ASGI evidence dobara banane ki zaroorat nahi.

## Live sequence
1. Exclusive window confirm karo, phir `read-only`: exact empty 0002.
2. `upgrade` sirf ek baar.
3. `read-only`: strict 0003, zero rows.
4. `regression`: counts aur skips record karo.
5. Final `read-only`: 0003, zero rows, koi competing session ya bacha hua worker nahi, source checkpoint unchanged.

Drift, timeout ya unclear result par stop. AC1 ka fresh-chain aur legacy migration/rollback evidence **pending** rahega.

**Review limit:** maine GitHub par commit `59360390` dekha. 0003 migration aur baaki working changes wahan nahi hain, isliye un files ko verify nahi kiya. Maine kuch run, connect ya change nahi kiya.

Kya main ye review records ke Drive replica mein `Chat7_Node1_ReviewResult_M4_IsolatedPGLauncher.md` naam se save kar doon?
