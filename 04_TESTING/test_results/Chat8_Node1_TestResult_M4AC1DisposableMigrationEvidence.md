# Chat 8, Node 1 — AC1 disposable migration evidence

**Status:** Runner prepared and checked offline. Live execution is pending the two hidden password prompts in a local Windows PowerShell console.

- Ayush instructed Codex to execute the [pinned AC1 instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/ab56287cfff3bc5c242d55820dafcbf6fff13dbc/03_IMPLEMENTATION/prompts/Chat8_Node1_Instruction_M4AC1DisposableMigrationEvidence.md). The [final regression evidence](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/b20d370b100c69532ee74fbaf7d9c87a046c7155/04_TESTING/test_results/Chat8_Node1_TestResult_M4FinalGuardedBackendRegression.md) remains the regression record.
- Local HEAD and origin/main matched `59360390e4dcdbe8559b9c7afa7fb4d52cf3be88`. All 34 reviewed source paths matched their expected fingerprints and status, including the two approved replacements. The index was empty.
- External runner `m4_ac1_disposable.py` SHA-256 `AAC58FEE9980277089F881A11CBE0B140269C8B80D714256126BDA945011D745`. Uses its adjacent `m4_ac1_manifest.txt` and verifies the original launcher hash before reusing the reviewed routing and socket controls. The migration process uses the existing backend venv and normal online Alembic configuration.
- Offline validation checked the reviewed inputs, simulated native dispatch and wrong-target rejection, resolved the three revisions from the pinned Alembic configuration, and checked the migration call and transition capture with a synthetic URL. No live PostgreSQL connection or credential entry occurred.
- The runner uses in-process Alembic commands. It emits migration result codes separately from the actual runner process exit code. For the reject case it requires the exact approved refusal before comparing independent before and after snapshots.

| Case | Target | Live result |
|---|---|---|
| Fresh | `personal_ai_brain_ac1_fresh` | Pending creation, migration and postflight. |
| Legacy | `personal_ai_brain_ac1_legacy` | Pending creation, seeding, migration and exact row comparison. |
| Reject | `personal_ai_brain_ac1_reject` | Pending creation, seeding, refusal and unchanged catalog and row comparison. |

No database creation, seed insert, or migration was executed. Backend acceptance remains separate.
