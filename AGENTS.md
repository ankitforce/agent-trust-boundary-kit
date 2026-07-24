# Agent Instructions

Read order:

1. `README.md`
2. `docs/trust-boundary-map.md`
3. `checklists/host-trust-checklist.md`
4. `checklists/action-permission-register.md`
5. `templates/trusted-artifact-inventory.md`
6. `schemas/agent-action.schema.json`

Allowed tasks:

- Fill in inventories and checklists from user-provided system descriptions.
- Classify actions as automatic, approval required, or stop by default.
- Draft incident reviews from provided facts.
- Produce concise recommendations with clear uncertainty.

Boundaries:

- Do not request or inspect secrets, cookies, tokens, browser profiles, or private credentials.
- Do not provide exploit steps beyond defensive threat-model language.
- Do not claim vendor vulnerability status unless the user provides current source evidence.
- Do not publish, push, or contact external services unless explicitly instructed.

Output style:

- Lead with the actual trust-boundary risk.
- Separate confirmed evidence from inference.
- Prefer small, actionable controls over broad policy language.
