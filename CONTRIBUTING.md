# Contributing to PuranOS

This repository holds the public documentation for PuranOS. PuranOS itself is a private, integration-heavy monorepo, and its code is not open to outside contributions. The public engineering tools have their own repositories; [autocad-mcp](https://github.com/puran-water/autocad-mcp) accepts contributions. To report a documentation error or a defect in a public tool, open an issue in the relevant repository or [contact us](https://puranwater.com/#contact).

The rest of this page describes how changes are made inside PuranOS. Good changes improve leverage, clarity and operational reliability at the same time.

## Contribution principles

Prioritize changes that make the system:

- easier to reason about
- safer to operate
- more reusable across specialist roles
- more explicit about state and side effects

## What belongs where

### MCP servers

Put integration logic, typed operations, and API adaptation in servers.

### Specialist roles

Put role boundaries, escalation rules, and operating context in `agent-configs/`.

### Skills

Put reusable workflows and quality expectations in `skills/`.

### Orchestration

Put ingress reliability, retries, leases and execution-ledger behavior in long-running agents such as `communication-agent`.

## Documentation expectations

If you change behavior, update the docs that explain that behavior.

This repo especially needs documentation updates when you change:

- server contracts
- role boundaries
- deployment requirements
- data models
- workflow state semantics
- webhook or polling behavior

Keep documentation sanitized:

- use `example.com`
- use placeholder mailboxes
- use repo-relative paths or `/path/to/...`
- do not paste secrets or live host details

## Development workflow

1. inspect the relevant server, agent, skill, or service before editing
2. keep changes scoped
3. update docs and templates when contracts change
4. verify with the narrowest meaningful test first
5. do not revert unrelated user work in a dirty tree

## Testing guidance

This repo contains multiple independent codebases. Run the tests that match the area you changed.

Common patterns:

- Python servers: `uv run pytest`
- Python syntax checks: `python3 -m py_compile ...`
- Node services: `npm run build`, `npm run test`, or `node --check`
- server-specific smoke tests where available

For orchestration changes, include at least one validation of:

- ingress behavior
- mutation safety
- state persistence or audit trails

## Changes that require extra care

### Agent task board and orchestration

Changes to task state, dispatch, polling or execution-ledger behavior can affect every agent. Update the runtime and communication-agent docs when changing these paths.

### Shared templates

Changes to `.example` and `.template` files should preserve the repo's public-sanitized posture.

### Skills and role contracts

If a role gains or loses tool access, the surrounding docs should say why.

## Pull requests

Strong pull requests usually include:

- a clear scope
- a concrete reason for the change
- contract or migration notes when needed
- updated documentation
- proof of validation
