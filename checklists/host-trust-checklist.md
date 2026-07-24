# Host Trust Checklist

- [ ] List every directory the agent can write.
- [ ] Identify Git metadata, hooks, config, and alternate Git directories.
- [ ] Identify IDE/editor task files and extension-managed files.
- [ ] Identify package-manager scripts and install hooks.
- [ ] Identify virtual environments or interpreters the host may auto-run.
- [ ] Identify local daemons the agent can reach, especially Docker.
- [ ] Identify browser-authenticated surfaces available to the agent.
- [ ] Identify APIs reachable through tools or plugins.
- [ ] Identify memory stores that can influence future runs.
- [ ] Define which actions are automatic, approval-gated, and prohibited.
- [ ] Log tool calls, approvals, denials, side effects, and rollback evidence.
- [ ] Test at least one malicious-instruction scenario before broader rollout.
