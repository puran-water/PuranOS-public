# Security policy

PuranOS agents do engineering, send mail and file documents. That work is only useful if it is also governable.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub Security Advisories or another direct private channel to the maintainers. Do not open public issues for security-sensitive findings.

## What PuranOS protects

The highest-risk surfaces in the PuranOS monorepo are:

- OAuth and API credentials
- inbound webhook secrets
- persona-specific authority boundaries
- live infrastructure details
- agent side effects such as outbound mail or task mutation

## Tracked file policy

Tracked files should be safe to publish.

That means:

- no live secrets
- no production tokens
- no private hostnames or identifying email addresses in docs and templates
- no workstation-specific local paths in public-facing documentation

Tracked `.example`, `.template`, and README files should act as documentation, not as a copy of a live environment.

## Runtime secret management

- Real `.env` files are untracked.
- Tokens and OAuth artifacts are stored outside the repository or in ignored runtime locations.
- Secret-bearing deployment values should be injected per environment, not committed.

## Agent runtime security model

### Role scoping

Each specialist role has its own configuration and tool surface. That is the first boundary.

### Tool-level enforcement

For sensitive mutations, the runtime enforces policy where the tool executes. Prompt-only restrictions are not enough for production automation.

### Durable audit trails

The communication and orchestration stack records execution attempts, state transitions, and side effects so actions can be reconstructed after the fact.

## Infrastructure hygiene

- Prefer internal origin routing for automated service-to-service traffic where appropriate.
- Keep public ingress separate from internal control paths.
- Nothing leaves without a provenance check: outbound mail, uploads and calculation PDFs are gated.
- Review service templates before public release to ensure placeholders remain generic.

## Release checklist

Before public release or open-sourcing selected parts of this repo:

1. grep documentation and templates for private domains, email addresses, IPs, and local paths
2. verify `.env` and token files remain ignored
3. confirm example configs use placeholders only
4. confirm architecture docs describe the current system rather than stale deployment history
