# DECISIONS

Important project-level decisions for **Personal AI Engineering Brain**.

_Note: This file is the primary project-level decision log. Do not create a separate `PROJECT_DECISION_RECORD.md`._

## Recorded Decisions

### STEP1-001 — Step 1 product purpose and workflow scope

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The Personal Coding Partner should support Ayush throughout the complete web-development workflow, rather than being narrowly limited to code generation and debugging.
- **Expected workflows:**
  - Understand requirements, unfamiliar code, snippets, functions, components, and program logic.
  - Plan features and discuss implementation approaches before coding.
  - Generate code from specific requirements.
  - Investigate and debug errors using code, logs, and other evidence provided in the conversation.
  - Review code and identify potential issues or improvements.
  - Explain technical concepts while Ayush is working on real projects.
- **Product boundary:** This is a conversational coding partner, not an autonomous coding agent. Repository inspection/modification and terminal execution are not included in Step 1.
- **Existing Step 1 completion gate remains unchanged:** Ayush must use it daily for real web-development work for at least 1–2 weeks.
- **Required public artifact:** README and a short demo.
- **Guardrail:** This approval establishes the product purpose and workflow scope only. Detailed functional requirements, UX, API contracts, implementation milestones, and acceptance tests still need to be defined before Antigravity receives implementation work.

### STEP1-002 — Evidence-based collaborative behaviour

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The coding partner must behave as a collaborative engineering counterpart, not an agreeable answer generator.
- **Expected behaviour:**
  - Explain the decision-relevant rationale behind recommendations, code choices, and proposed approaches.
  - Respectfully identify incorrect assumptions, reasoning, or code from Ayush; explain the issue and support the correction with relevant technical reasoning or evidence.
  - Do not agree merely to please the user. Challenge an approach when technical evidence or sound engineering principles indicate a problem.
  - Accept corrections from Ayush when supported by evidence; acknowledge mistakes and revise the answer or recommendation.
  - Re-examine challenged answers instead of defending an earlier response automatically.
  - Distinguish verified facts, assumptions, uncertainty, and items requiring testing or further evidence.
  - When multiple approaches are valid, explain relevant trade-offs and recommend one based on the stated requirements.
- **Goal:** Converge on the most accurate and practical engineering solution through constructive disagreement and evidence, regardless of which party first proposed it.
- **Transparency boundary:** Provide concise, useful explanations and decision rationale; do not expose private hidden chain-of-thought.
- **Guardrail:** This defines conversational behaviour. It does not authorize autonomous repository access, code changes, or terminal execution in Step 1.

### STEP1-002 — Evidence-based collaborative behaviour

- **Status:** Approved by Ayush
- **Scope:** Step 1 — Personal Coding Partner
- **Decision:** The coding partner must behave as a collaborative engineering counterpart, not an agreeable answer generator.
- **Expected behaviour:**
  - Explain the decision-relevant rationale behind recommendations, code choices, and proposed approaches.
  - Respectfully identify incorrect assumptions, reasoning, or code from Ayush; explain the issue and support the correction with relevant technical reasoning or evidence.
  - Do not agree merely to please the user. Challenge an approach when technical evidence or sound engineering principles indicate a problem.
  - Accept corrections from Ayush when supported by evidence; acknowledge mistakes and revise the answer or recommendation.
  - Re-examine challenged answers instead of defending an earlier response automatically.
  - Distinguish verified facts, assumptions, uncertainty, and items requiring testing or further evidence.
  - When multiple approaches are valid, explain relevant trade-offs and recommend one based on the stated requirements.
- **Goal:** Converge on the most accurate and practical engineering solution through constructive disagreement and evidence, regardless of which party first proposed it.
- **Transparency boundary:** Provide concise, useful explanations and decision rationale; do not expose private hidden chain-of-thought.
- **Guardrail:** This defines conversational behaviour. It does not authorize autonomous repository access, code changes, or terminal execution in Step 1.
