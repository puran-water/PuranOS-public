# Specialist roles and handoffs

Each PuranOS agent works in one specialist role with its own instructions, tools and limits. The owner coordinates the work. `pe-process` runs `/proposal-workflow` and the front-end engineering workflow, drawing on the shared `/sizing-to-balance` engineering package.

## Engineering

| Role | What it delivers |
| --- | --- |
| `pe-process` | Process duties, unit sizing, engine-driven simulation and the converged whole-plant balance. Onboards existing plants from their records. |
| `pe-cad` | Process drawings, layout and GA sheets, and browser-viewable 3D plant models with each item sized from the vendor submittal on record. |
| `pe-civil` | Site and plot plans, terrain and survey, stormwater studies, storm drainage, grading and earthworks, plant roads and pavement, buried networks, the hydraulic profile and utility buildings. |
| `pe-piping` | Spec-driven 3D routing with catalogue fittings, constructability and access review, and piping take-offs. |
| `pe-mechanical` | Pumps, piping hydraulics, heat transfer, mixing, corrosion and equipment mechanics. |
| `pe-structural` | Liquid-retaining concrete tanks and other structures: analysis models, calculation reports, bar schedules and quantities for the consulting engineer to review. |
| `pe-electrical` | Load lists, cable sizing, voltage drop, fault level and network studies, and instrumentation requirements. |
| `pe-automation` | Control philosophy packages: narrative, I/O list, cause-and-effect matrix, alarm schedule and sequence charts. Offline PLC verification on two toolchains and a soft PLC, and audits of existing PLC logic. No live control authority. |
| `pe-ehs` | Plant hazards, a mitigation hierarchy for each, and handoff to the discipline that can resolve it. |
| `pe-water-supply` | Municipal treatment, distribution networks, transmission corridors and pressure zoning. |
| `pe-separation` | Membrane, resin and thermal separation advice, vendor evidence and pilot interpretation. |
| `pe-narrative` | Prose in named slots from assembled facts. Process engineering owns the technical review. |
| `pe-deliverables` | Coordinated datasheets, schedules and document packages from the engineering records. |
| `rnd` | Technology scouting: scheduled scans of patents, grants, papers and trade press for new unit operations and AI tools, each placed against the house library. |

Process simulation on the proposal path belongs to `pe-process`; separation advice does not create a second sizing authority. Civil owns site and hydraulic-profile work; piping owns routing; CAD builds and presents their accepted geometry. Electrical engineering supplies requirements to automation. EHS flags risks and routes mitigations to the discipline that can resolve them. Narrative drafting does not approve engineering or invent missing calculations. Scouting places candidates; engineers judge their value.

## Commercial, delivery and operations

- `cost-estimator` and `procurement`: scope-backed estimates, vendor quotes, lifecycle cost and ranked RFQ packages. Commercial commitments need authorized action.
- `project-management`: project state, dependencies and delivery coordination in the relevant business system.
- `project-finance`: explicit financial assumptions, scenarios and model evidence.
- `maintenance`: troubleshooting and maintenance planning from plant data and equipment manuals.
- `compliance`: environmental reporting and permit work, with every equation cited to its regulation.
- `legal`: contract terms, precedence and obligations.
- `knowledgebase`: unstructured context linked to the authoritative records.
- `pw-admin`, `pw-bookkeeper` and `pw-leadgen`: Puran Water's administrative, accounting and business development work. Portfolio-company roles have separate systems and permissions.
- `mc-lead`, `mc-story`, `mc-visual`, `mc-audio` and `mc-review`: evidence, direction, visuals, audio and independent review for films and technical communication.

A configured role is a responsibility boundary. It does not mean every tool is deployed or that a plugin is available for public installation. Public MCP packages run in a client of your choice; internal workflows and project access need a separate arrangement. A caller's model does not gain approval authority by adopting a role's instructions.

[Workflow](../../workflows.md) · [Studio](../../studio.md) · [Public packages](../../public-tools.md)
