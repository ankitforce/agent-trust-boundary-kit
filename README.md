# Agent Trust Boundary Kit

This repository accompanies the Substack article **The Agent Trust Boundary**.

Canonical article: https://ankitkumar3514.substack.com/p/the-agent-trust-boundary

## What Is This?

A practical kit for mapping the real trust boundary around an AI agent. The boundary is not only the model or sandbox process. It includes files, configuration, host tools, memory, local daemons, APIs, and connected apps that may later trust what the agent writes.

## Start Here

- `docs/trust-boundary-map.md` - the core model.
- `checklists/host-trust-checklist.md` - what to inspect before rollout.
- `checklists/action-permission-register.md` - classify automatic, approval-gated, and prohibited actions.
- `templates/trusted-artifact-inventory.md` - inventory agent-writable artifacts and trusted readers.
- `templates/agent-incident-review.md` - review incidents and near misses.
- `schemas/agent-action.schema.json` - machine-readable action record.

## What Can A Human Use Here?

Use the checklists to review a coding agent, customer-service agent, personal assistant, or enterprise workflow agent before giving it more authority.

## What Can An Agent Do Here?

An agent can read `AGENTS.md`, fill out the inventories, classify actions, and produce a concise risk review. It should not change production systems, credentials, or external publishing surfaces.

## Intentionally Excluded

This is not exploit code, a vendor scorecard, or legal/compliance advice. It is a field kit for safer agent rollout discussions.
