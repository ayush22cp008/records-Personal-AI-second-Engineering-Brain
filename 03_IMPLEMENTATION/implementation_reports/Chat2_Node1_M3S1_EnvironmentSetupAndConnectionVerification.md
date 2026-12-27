# M3-S1 — Local Environment Setup and SQLAlchemy Connection Verification

**Project:** Personal AI Engineering Brain  
**Chat / Node / Day:** Chat 2 / Node 1 / Day 1  
**Milestone:** Step 1, M3 — PostgreSQL and Persistent Chat Backend  
**Stage:** M3-S1 — Local environment, dependencies, PostgreSQL setup, and connection verification  
**Record date:** 28 December 2026  
**Status:** Local environment and SQLAlchemy connection verification COMPLETED; database foundation implementation remains in progress.

## 1. Purpose and scope

Record the actual manual work Ayush performed to prepare the local M3 database environment and resolve the SQLAlchemy connection failure. This report preserves the troubleshooting sequence, failed attempts, diagnostic evidence, commands, corrections, and remaining work.

This is an environment/setup report, not an M3 acceptance record. It does not claim that ORM models, Alembic migrations, database tables, persistence APIs, or PostgreSQL integration tests have been implemented.

## 2. Verified final environment

| Item | Verified result |
|---|---|
| Source working directory used for commands | `C:\Users\ayush\Desktop\personal_ai_second_engineering_brain\backend` |
| Python runtime used for M3 packages | `backend\.venv\Scripts\python.exe` |
| Python version | Python 3.11.7 (previous M3-S0 inspection) |
| PostgreSQL server | PostgreSQL 19.0 |
| PostgreSQL host / port | `localhost:5433` |
| Database | `personal_ai_brain` |
| Application role | `personal_ai_app` |
| SQLAlchemy | 2.0.59 |
| Alembic | 1.20.1 |
| Psycopg | 3.3.11 (`psycopg[binary]`) |
| `.env` loading | Verified with `python-dotenv` |
| `DATABASE_URL` SQLAlchemy connection | Successful after correcting password URL encoding |

PostgreSQL 16 remains installed and was not changed or uninstalled. PostgreSQL 19 on port 5433 is the approved M3 development instance.

## 3. Dependency and database setup performed manually

Ayush manually updated `backend/requirements.txt` with the approved pins and installed them into the existing backend virtual environment:

```text
SQLAlchemy==2.0.59
alembic==1.20.1
psycopg[binary]==3.3.11
```

Installation output confirmed SQLAlchemy 2.0.59, Alembic 1.20.1, Psycopg 3.3.11, and psycopg-binary 3.3.11. Ayush also ran `pip check`; it returned `No broken requirements found.`

Ayush selected PostgreSQL 19.0 at `localhost:5433` as the official M3 local database, created database `personal_ai_brain` and application role `personal_ai_app`, and successfully authenticated as that role. PostgreSQL 16 was left untouched.

The actual database password and full connection URL are intentionally excluded from this record.

## 4. Troubleshooting chronology — what failed and why

### 4.1 Initial SQLAlchemy URL parsing failure

The first SQLAlchemy connection attempt using `.env` failed with a host-resolution message containing `789@localhost`. This was evidence that a special character in the password (notably `@`) was being interpreted as part of the URL authority instead of password data.

An initial attempt to URL-encode the password did not yet produce a successful login. A later captured run showed that host parsing had progressed to `localhost:5433`, but PostgreSQL returned `FATAL: password authentication failed for user "personal_ai_app"`. This was a server-side password rejection, not a PostgreSQL service or port failure.

### 4.2 PostgreSQL credentials were independently verified

Ayush ran this command from PowerShell:

```powershell
& "C:\Program Files\PostgreSQL\19\bin\psql.exe" -h localhost -p 5433 -U personal_ai_app -d personal_ai_brain -W
```

After entering the password interactively, the following SQL succeeded:

```sql
SELECT current_user, current_database();
SHOW port;
```

Observed results were `personal_ai_app`, `personal_ai_brain`, and port `5433`. This established that the PostgreSQL server, database, role, and entered password worked through `psql`.

### 4.3 A global Python versus virtual-environment mismatch was found

Ayush first ran the SQLAlchemy test with the bare `python` command. The traceback showed that Python was loading from the global installation under `C:\Users\ayush\AppData\Local\Programs\Python\Python311\`, not the project virtual environment. That interpreter raised `ModuleNotFoundError: No module named 'psycopg'`.

The correct environment was then verified explicitly:

```powershell
.\.venv\Scripts\python.exe -c "import sys, sqlalchemy, alembic, psycopg; print('Python:', sys.executable); print('SQLAlchemy:', sqlalchemy.__version__); print('Alembic:', alembic.__version__); print('Psycopg:', psycopg.__version__)"
```

Observed versions were SQLAlchemy 2.0.59, Alembic 1.20.1, and Psycopg 3.3.11. All subsequent M3 Python commands use `..venvScriptspython.exe` explicitly.

### 4.4 `.env` loading was verified separately

Before loading dotenv, `os.getenv('DATABASE_URL')` returned `False`. Calling `load_dotenv()` from the normal `python -c` invocation then reported `Dotenv loaded: True` and `DATABASE_URL exists: True`.

This proved that the `.env` file was found and the variable was loaded; it did not prove that the URL's password was correct.

### 4.5 Direct SQLAlchemy authentication isolated the URL as the problem

To avoid URL parsing entirely, Ayush ran a Python script that prompted for the password using `getpass`, constructed a SQLAlchemy `URL.create(...)` object with the separate username, password, host, port, and database fields, and connected using the project virtual environment.

That test succeeded and returned:

```text
SQLAlchemy connection: SUCCESS
Database: personal_ai_brain
User: personal_ai_app
Port: 5433
```

This proved that the installed SQLAlchemy/Psycopg stack and PostgreSQL credentials were valid when the password was supplied as a separate value. `URL.create()` correctly handles special characters without requiring the caller to percent-encode them manually.

### 4.6 Password mismatch inside `DATABASE_URL` was confirmed

A comparison script loaded `.env`, parsed `DATABASE_URL` using SQLAlchemy's `make_url`, and compared the parsed password with a securely prompted password that had just succeeded in the direct `URL.create()` test.

Results:

```text
Username correct: True
Host correct: True
Port correct: True
Database correct: True
Password matches: False
```

This was the decisive evidence: the connection coordinates were correct, but the password value parsed from `.env` did not match the known-good password.

### 4.7 A `python-dotenv` here-string diagnostic issue was corrected

One diagnostic script piped from a PowerShell here-string used `load_dotenv()` without a path. In this execution mode, `python-dotenv` could not locate a calling script file and raised an `AssertionError` inside `find_dotenv()`.

The diagnostic was corrected to use `load_dotenv(dotenv_path='.env')`. This was a limitation of automatic `.env` path discovery for that piped script, not a PostgreSQL or SQLAlchemy failure.

### 4.8 `.env` was repaired with safe URL encoding

Ayush ran a local Python script that:

1. Read the existing `.env` file.
2. Prompted for the same password that had succeeded with direct SQLAlchemy authentication; input was hidden.
3. Encoded the password using `urllib.parse.quote(password, safe='')`.
4. Rebuilt the `DATABASE_URL` value with the known username, host, port, and database.
5. Required exactly one `DATABASE_URL` line before writing the file; otherwise it stopped without changing it.

The script reported `DATABASE_URL updated successfully.` The password itself was never printed or added to this record.

## 5. Final end-to-end connection verification

Ayush then ran the following command using the project virtual environment and explicitly loaded `.env` with `override=True` for this diagnostic:

```powershell
.\.venv\Scripts\python.exe -c "from dotenv import load_dotenv; import os; from sqlalchemy import create_engine; load_dotenv('.env', override=True); engine=create_engine(os.environ['DATABASE_URL'], connect_args={'connect_timeout':5}); conn=engine.connect(); print('SQLAlchemy connection: SUCCESS'); print('Database:', conn.exec_driver_sql('SELECT current_database()').scalar()); print('User:', conn.exec_driver_sql('SELECT current_user').scalar()); print('Port:', conn.exec_driver_sql('SHOW port').scalar()); conn.close(); engine.dispose()"
```

Observed final output:

```text
SQLAlchemy connection: SUCCESS
Database: personal_ai_brain
User: personal_ai_app
Port: 5433
```

**Result: VERIFIED.** The project virtual environment can connect through the corrected `DATABASE_URL` in `backend/.env` to the approved PostgreSQL 19 database.

## 6. Root cause and lessons

**Root cause:** The password represented in `DATABASE_URL` did not decode to the password that authenticated successfully. Special characters in a URL password must be percent-encoded. A raw `@` can be parsed as a URL delimiter, and an incorrectly encoded or otherwise mismatched value results in authentication failure.

Contributing diagnostic confusion:

- Using bare `python` selected global Python instead of `backend\.venv` and produced a separate missing-driver error.
- A successful `load_dotenv()` check proved only that the variable existed, not that its value was correct.
- The first host-resolution failure and later PostgreSQL password rejection were different failure modes and needed separate diagnosis.
- `load_dotenv()` automatic path discovery raised an assertion only when used from the piped PowerShell here-string; passing `.env` explicitly fixed that diagnostic.

Most useful isolation technique: first prove PostgreSQL login with `psql`, then prove SQLAlchemy login using `URL.create()` and a hidden password prompt, then compare the parsed `.env` password without displaying either value. This isolated the defect to URL configuration before changing database credentials or reinstalling packages.

## 7. Attribution and safety

- **Ayush:** manually ran all PowerShell, `psql`, Python, package verification, and local database commands; updated `backend/requirements.txt`; installed the approved packages; created/configured the local database and role; edited `.env`; and supplied the resulting command output.
- **ChatGPT:** interpreted the reported errors, identified the environment mismatch and URL/password mismatch, supplied diagnostic and correction commands, and reviewed the user-reported outputs.
- ChatGPT did not execute commands on Ayush's computer and does not claim direct access to the local environment.
- No password, API key, full `DATABASE_URL`, or `.env` content is recorded here.
- The PostgreSQL 16 installation was not altered.

## 8. Current M3-S1 boundary and remaining work

### Completed and verified
- Approved local PostgreSQL 19 instance selected and reachable on port 5433.
- `personal_ai_brain` database and `personal_ai_app` role authenticate successfully.
- Approved SQLAlchemy, Alembic, and Psycopg pins installed in `backend/.venv`.
- `pip check` reported no broken requirements.
- `.env` is found and `DATABASE_URL` is present after dotenv loading.
- SQLAlchemy connects successfully through the corrected `.env` URL.

### Not yet implemented or verified
- Application `Settings` integration for optional `DATABASE_URL`.
- Lazy SQLAlchemy engine and session lifecycle in backend source code.
- ORM declarative base and Conversation/Message models.
- Alembic initialization/configuration and initial migration.
- PostgreSQL schema creation through Alembic; no M3 tables or migrations have been created yet.
- Isolated PostgreSQL integration-test configuration and tests.
- Database-backed API routes and persistence lifecycle.

**Next authorized implementation work:** proceed within the approved M3 plan with the database foundation: configuration, lazy engine/session lifecycle, ORM base/models, Alembic setup, and initial migration. Keep source edits in the source repository and implementation/evidence records in the records repository. Do not commit/push, merge, or deploy without separate explicit approval.

## 9. Evidence limitations

This report is based on command output supplied by Ayush in Chat 2. It records the exact observed outcomes but does not independently inspect the current local `.env`, execute a new local test, or verify the working tree. The successful final connection is evidence for connectivity only; it is not evidence that application-level database integration or migrations are complete.