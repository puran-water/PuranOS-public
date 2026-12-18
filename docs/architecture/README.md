# PuranOS architecture

PuranOS runs teams of specialist AI agents that design, review and operate water, wastewater and waste-to-value plants. The agents deliver plant balances, proposals, front-end engineering packages, control philosophy packages, 3D plant models and a live operating twin. Underneath, they connect specialist reasoning to engineering code, domain records and retained review evidence. The monorepo is the source of truth; [public packages](../public-tools.md) expose selected calculations.

```mermaid
flowchart TD
  A[Source basis and authorized task] --> B[Specialist agents and shared procedures]
  B --> C[Engineering libraries and MCP tools]
  C --> D[Domain records and retained artifacts]
  D --> E[Proposal and front-end engineering packages]
  D --> F[Studio review publications]
  G[Execution ledger: attempts and recovery] --- B
  H[Owner decisions as house rules in shared code] --> C
```

## Engineering continuity

[Sizing-to-balance](../workflows.md) produces the package that the proposal and front-end engineering procedures use. Source revisions, calculation evidence, equipment identity and stream states keep downstream documents tied to their engineering basis. Studio shows retained publications from those records.

Libraries own computations. MCP servers expose typed operations to agents. Agents interpret inputs, investigate findings and draft prose. Domain writers and permissions govern what is stored and which transitions are allowed. Review and issue stay distinct from a finished calculation.

## How corrections compound

- Each owner decision becomes a named house rule enforced in shared code, so the next project inherits it.
- A second model from a different vendor reviews every change before it lands. Blocking findings become tracked gaps.
- A defect found during project work is fixed in shared code at once. Each fix is labelled as number-changing or not, with the outputs it touches, so a pinned project adopts it deliberately.

## State has an owner

Engineering records, commercial scope and business transactions live in their domain systems. Execution ledgers keep attempts, leases and recovery evidence. Agent tasks run on an in-house board. A portfolio company's ERP and Puran Water's own workflows do not share one blanket write authority.

Unstructured context lives in the knowledge layer with source links. It supplements the authoritative records; a chat transcript does not replace them.

## Role and access boundaries

[Specialists](personas/README.md) have defined responsibilities. The owner coordinates work; `pe-process` runs the proposal and front-end engineering procedures. Tool exposure and authenticated policy set the actions each run can take.

[Runtime](agent-runtime/README.md) · [MCP surfaces](mcp-servers/README.md) · [Identity](ontology-layers/README.md) · [Studio](../studio.md)
