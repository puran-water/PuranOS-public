# The skill model

## Why this exists

Engineering firms lose institutional knowledge every time a senior engineer leaves, changes roles or forgets how a problem was solved three projects ago. Sizing procedures, equipment selection logic and deliverable formats live in people's heads rather than in systems.

Skills are how PuranOS makes that knowledge durable and executable by agents. Its agents use skills to design stormwater storage, route cable trays, curate CAD library families from vendor data, build control code and screen tenders, among many other tasks.

## What a skill is

A skill is a markdown file that encodes an operating procedure. It says which MCP tools to call, in what order and with what parameters, which checks to run between steps and what the output must look like.

A skill is not a prompt template. A prompt template describes what you want. A skill describes how to get it reliably. Repeatability and auditability are non-negotiable in engineering work.

A skill is not a script. Scripts break when inputs vary. A skill is a declarative procedure that an agent follows within its role, adapting to the project while keeping to the defined workflow.

## Skill anatomy

Every skill has two parts: YAML frontmatter for metadata, and a structured markdown document for the workflow.

### Frontmatter

```yaml
name: mle-bioreactor-sizing
description: >
  Size an MLE bioreactor from influent characterization and effluent targets.
  Use when pe-process needs biological treatment sizing or when the user
  requests activated sludge design.
user-invocable: true
```

| Field | Purpose |
|---|---|
| `name` | Kebab-case identifier matching the skill directory name |
| `description` | When to activate, with trigger phrases so the agent recognizes relevant requests |
| `user-invocable` | Whether a user can start the skill directly, or only other workflows can call it |

### MCP tool map

Lists which tools are called, from which MCP servers and for what purpose. This scopes the skill to the tools its target role has. A skill cannot reference tools outside that role's MCP configuration.

### Execution workflow

Ordered steps with explicit tool calls. Each step says what to do and what to verify before moving on. Steps may branch. For example: if the influent BOD/COD ratio is below 0.4, flag the case for a supplemental carbon evaluation.

### Output contract

Defines the required structure of the output: mandatory sections, data provenance (which tool produced each value), format and the sections included only when relevant.

### Risk boundaries

What the skill must not do, when to escalate to a human reviewer and what credibility limits apply to inputs. A sizing skill working from preliminary model inputs flags that its outputs inherit that credibility level.

## Illustrative example: equipment list generation

An equipment list skill encodes what a senior engineer does when assembling an equipment list from sizing results:

1. **Query the design state.** Read the plant-state registry for the current process unit topology and stream conditions.
2. **Extract equipment from sizing results.** For each process unit, collect the items produced by upstream sizing skills: pumps, blowers, tanks, membranes and heat exchangers.
3. **Validate each item.** Check it against the equipment-item schema: correct tag format (an ISA 5.1 area-code-sequence pattern), required attributes present and capacity units consistent with the process unit type.
4. **Assign tags.** Apply the tagging convention: area code from the ISA-95 hierarchy position, equipment code from the process-unit taxonomy and a sequence number in order of appearance.
5. **Aggregate and cross-check.** Total connected load, total flow capacity and material consistency across the plant.
6. **Generate the deliverable.** Produce the equipment list with a typed artifact envelope that declares its version, its upstream sizing artifacts and its conformance claims.
7. **Register the artifact.** Write the equipment list to the artifact registry so downstream artifacts, such as cost estimates, procurement packages and I&C schedules, can declare their dependence on it.

The skill does not hold the knowledge to size the equipment. That lives in the simulation engines and their sizing skills. This skill holds the procedural knowledge to assemble, validate, tag, format and register the results. That procedural knowledge is what disappears when a senior engineer moves on.

## How skills relate to the architecture

| Relationship | Mechanism |
|---|---|
| Skills scope to roles | An equipment list skill runs under `pe-deliverables`, not `pe-process`. The role's MCP configuration sets which tools are available. |
| Skills call MCP tools | Every tool a skill references must resolve to a tool on the target role's MCP server list. |
| Skills produce schema-validated outputs | Equipment items conform to the equipment-item schema. Deliverables carry artifact envelopes. Credibility metadata carries from inputs to outputs. |
| Skills compose | A cost estimation skill depends on the equipment list skill's output. The artifact registry tracks these dependencies. |
| Skills improve | A project may refine a skill with better heuristics, new edge cases or stronger checks. An owner decision can become a house rule that the skill must follow. |

## Why domain expertise is the bottleneck

The hard part of a skill is not the markdown or the tool-call syntax. It is knowing the right workflow: which parameters to check first, what heuristics apply to an equipment type, when conservative assumptions are warranted and what a reviewer expects to see.

That knowledge comes from years of sizing treatment systems, running procurements or producing engineering deliverables. It cannot be extracted from documentation or inferred from code. It is the accumulated judgment of practitioners who have done the work many times.

## Further reading

- [Specialist roles](../architecture/personas/README.md): how skills are scoped to roles.
- [Identity and connected records](../architecture/ontology-layers/README.md): the records that skill outputs must conform to.
- [Skills as expertise](../archive/2026-11/approach/skills-as-expertise.md) and [engineering engines](../archive/2026-11/approach/engineering-engines.md): earlier design notes, archived November 2026.
