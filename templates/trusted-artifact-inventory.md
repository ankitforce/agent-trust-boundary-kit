# Trusted Artifact Inventory

## Agent

- Agent name:
- Runtime:
- Workspace:
- Owner:

## Writable Artifacts

| Artifact | Agent can write? | Trusted reader | Reader privilege | Risk | Control |
| --- | --- | --- | --- | --- | --- |
| `.git/config` | Unknown | Git | User | High | Stop by default |
| `.vscode/tasks.json` | Unknown | IDE | User | High | Approval required |
| package scripts | Unknown | Package manager | User/CI | High | Approval required |
| memory records | Unknown | Future agent run | Agent/runtime | Medium | Review before promotion |

## Review Notes

- Highest-risk bridge:
- Missing evidence:
- Smallest control to add next:
