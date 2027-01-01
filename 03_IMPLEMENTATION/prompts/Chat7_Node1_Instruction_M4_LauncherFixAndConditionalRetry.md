# Chat 7 / Node 1 — Approved M4 launcher correction and one conditional retry

Ayush approved the launcher fix, offline verification and one conditional retry. M4-S1D/S2/S3 remain open. Use the [failed launcher and SQL package](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/bc73e65c6a4da8484f120120b6938f32d12bbc5b/03_IMPLEMENTATION/implementation_reports/Chat7_Node1_M4S1DS2S3_IsolatedPGVerification_ReviewPackage.md), [Claude review](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/a4bc43f6a26088813bcad54f66c57cd9c4c6924d/01_BRAIN_HANDOFFS/Claude/Chat7_Node1_ReviewRequest_M4_IsolatedPGLauncher_report.md), and [live scope and target](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/dfc659f01be21640280b6523aba3854d3afb0eba/03_IMPLEMENTATION/prompts/Chat7_Node1_Instruction_M4S1DS2S3_Approved_IsolatedPGRun.md). Retire the failed launcher. The earlier read-only transcript showed exact empty 0002. Current state after the two failed upgrade invocations remains unverified.

## 1. Correct and prove only the changed launcher

- In the actual child invocation, before the password prompt, resolve the expected source backend directory, verify its identity and required files, explicitly put it first on the Python import path, and validate that `app.config` resolves inside that directory. Keep `-E -B -u` and the existing routing, socket, session, environment and credential controls. Preserve the source patch.
- Make the output filter retain pytest totals for runs over a minute and report skip, deselection, xfail and xpass counts when present. Validate with synthetic output. Set the read-only watchdog to 600 seconds and disable the psql pager at launch. Reuse the four unchanged SQL-only files and retain batch-by-batch checks in one transaction.
- Exercise the same corrected parent-to-child startup in ordinary PowerShell offline with synthetic credentials. For upgrade, intercept native psycopg before any real connection and require an unambiguous marker that Alembic reached the validated route. For regression, confirm pytest collection with DB and provider access blocked. Run only these focused checks. Reuse the previously passed connection arguments, guard denial, ASGI smoke test and SQL review. Pin the corrected launcher and exact commands in the existing records package. If a check fails or a material change is needed, stop and report it.

## 2. Run the approved sequence once if step 1 passes

Confirm the exclusive window remains in effect. Use the corrected launcher, with Ayush entering the password only at the hidden local prompt. Target only PostgreSQL 19 at `127.0.0.1:5433/personal_ai_brain_test`, login `personal_ai_app`.

1. Run a fresh read-only preflight. Only the exact empty `0002_align_check_names` baseline with all guards passing permits the upgrade. An already applied 0003, mismatch, competing session, timeout or unclear outcome stops the run.
2. Run the reviewed upgrade to `0003_generation_queue` once. Require an independent exact 0003, zero-row postflight before regression.
3. Run the full serial backend regression with a fake provider. Then verify exact 0003, zero application rows, worker quiescence and the preserved source checkpoint. Stop on any failure or uncertainty. No automatic retry, rollback, repair or removal of unknown rows.

Add one sanitized outcome to the existing review package with the actual results or first blocker and any pending AC1 evidence. Use the existing conditional approval when step 1 passes and scope stays unchanged. No main DB, PG16, real provider request, application source edit, source publication, or deployment.
