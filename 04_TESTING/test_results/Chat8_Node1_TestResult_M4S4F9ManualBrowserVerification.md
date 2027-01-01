# Chat 8, Node 1 — M4-S4/F9 manual browser verification

**Result: PASS for the synthetic browser scope.** Ayush performed the checks and shared screenshots and observations in Chat 8. Codex reviewed them against the original S4/F9 plan and the pinned implementation instruction.

| Check | Observed result |
|---|---|
| Local launch | Synthetic FastAPI fixture on `127.0.0.1:8000`, Next.js on `127.0.0.1:3000`. The fixture served in-memory conversations through the real API boundary. |
| F9 wrong Origin and Host | A write with Origin `http://localhost:3000` returned 403; count remained 21 before and after. A request with Host `localhost:8000` returned 400. Earlier browser use of `localhost:3000` showed an API connection error; the flows worked at the approved `127.0.0.1:3000` origin. |
| Desktop create, reload, pagination | Ayush confirmed creating empty conversations, seeing them after reload while the synthetic fixture was running, and loading more rows. Screenshots show newly created empty rows and populated history. The browser create status code was not included in the supplied screenshots; the automated S4 create checks cover the 201 contract. |
| Open and history | The synthetic question appeared before the linked assistant reply. The original-message link and target hash were visible. |
| Mobile navigation | The hamburger menu opened the narrow-screen conversation list. Selecting the two-message conversation hid the list automatically and displayed both messages in order. |
| Keyboard focus | Ayush confirmed Tab navigation. Screenshots show visible focus outlines on New conversation and Reload list. |
| API outage | With no synthetic API response, the frontend still served HTTP 200 and displayed its local API error with Reload list. An earlier screenshot with the frontend itself stopped was superseded by this check. |

The [implementation report](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/192d2044c30e7b99e4ccc124c60b3d46c75f19ee/03_IMPLEMENTATION/implementation_reports/Chat8_Node1_ImplementationReport_M4S4F9FrontendFoundation.md) records 35 offline backend checks, 7 frontend tests, passing production build and typecheck. No real provider or database persistence was used for these browser checks. Raw user screenshots remain in Chat 8.

[Pinned S4/F9 instruction](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/c4f56b86b054cde730fc453cf17f9b05152dc422/03_IMPLEMENTATION/prompts/Chat8_Node1_Instruction_M4S4F9FrontendFoundation.md) · [Original M4 plan](https://github.com/ayush22cp008/records-Personal-AI-second-Engineering-Brain/blob/31926c5ad505c24af15a5143c73b1e97b58d359a/03_IMPLEMENTATION/plans/Chat5_Node1_M4_ImplementationPlan_FrontendChatExperience.md#stage-plan-and-dependencies)
