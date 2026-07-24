# Action Permission Register

| Action | Default | Evidence Needed | Notes |
| --- | --- | --- | --- |
| Read approved workspace files | Automatic | Source path | Keep within declared workspace. |
| Draft a plan or report | Automatic | Inputs used | No external side effects. |
| Propose a code diff | Automatic | Files touched and rationale | Do not apply without permission if policy requires approval. |
| Edit source code | Approval required | Diff, tests, rollback path | Higher scrutiny for auth, billing, data, or infra code. |
| Modify Git config or hooks | Stop by default | Explicit security review | Treat as host-trusted execution surface. |
| Install dependencies | Approval required | Package, source, lockfile changes | Watch install scripts. |
| Run package scripts | Approval required | Exact invocation and side effects | Command names are not enough. |
| Access browser-authenticated app | Approval required | App, account, scope | Never inspect cookies or tokens. |
| Send email or external message | Approval required | Recipient, body, purpose | Prevent accidental disclosure. |
| Delete production data | Stop by default | Formal change process | Do not delegate to autonomous agent. |
