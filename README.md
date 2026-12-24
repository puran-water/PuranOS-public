# PuranOS

PuranOS is the working system behind [Puran Water](https://puranwater.com/). Teams of specialist AI agents engineer
industrial water, wastewater and waste-to-value plants across the asset's life. A licensed engineer makes every
decision and authorizes every release.

This repository describes what the agent teams do. The working system, client records and internal configuration
are private. Selected engineering tools are public: see [Public engineering tools](#public-engineering-tools).

![A whole biogas plant modelled in 3D from its drawings and records](docs/assets/plant-model.jpg)

*An operating biogas plant, modelled whole from its drawings and records. The same model carries the plant's
digital twin.*

## Where it came from

Our founder is a builder, owner and operator of industrial wastewater and waste-to-value plants first. PuranOS began,
and continues to be iterated, as the agentic tools that work called for.

So on these pages *in use* means one thing: the tool has carried a real project deliverable or runs on a live plant.
Anything short of that is marked.

## Across the asset's life

| Stage | What the agents deliver | Standing |
| --- | --- | --- |
| Development | Tender go or no-go reviews with pre-bid queries. Third-party review of another engineer's design. | In use on real work |
| Engineering | Whole-plant sizing and balance, design-option sweeps, proposals and priced offers, control philosophy packages, concept-level stormwater studies. Front-end engineering packages and 3D plant models, so far for internal review. | In use on real work |
| Engineering | Storm drain, grading and plant road design. Electrical single-line diagrams and studies. Offline PLC verification. | Built and tested |
| Engineering | Liquid-retaining concrete tank design. | Being requalified |
| Procurement | Process datasheets as the RFQ source. Ranked RFQ packages from the priced bill. | In use / built and tested |
| Construction | Schedules with Monte Carlo finish dates on real vendor lead times, cash curves and 4D playback. | Built and tested |
| Operations | A live, calibrated twin of an operating biomethane plant. What-if optimisation, root-cause investigations, expansion studies, onboarding an existing plant from its records. | In use on a live plant |

*In use* means used on a real project deliverable or a live plant. *Built and tested* means working and tested, not
yet used on a client deliverable. [Current capability notes](docs/current-state.md) give the detail and the limits.

## Design a plant from a client's basis

Agents size every process unit and close the whole-plant mass and heat balance, recycles included. More than fifty
process model families plug into that balance, from membrane bioreactors and digesters to evaporators and gas
membrane upgrading. When the basis changes, the affected checks re-run. The same basis carries into the proposal, the
priced offer and the front-end engineering package.

![Coordinated P&ID sheets, a block flow diagram, a process datasheet, a stream table, a line list and a calculation sheet from real projects](docs/assets/engineering-package.jpg)

*Sheets from real packages: a coordinated P&ID set, a block flow diagram, a process datasheet, a stream table, a line
list and a calculation sheet. Identifiers masked.*

![A hydraulic profile of a water reuse plant: tanks, water levels, pumps and the energy line through a membrane bioreactor and reverse osmosis](docs/assets/hydraulic-profile.png)

*A hydraulic profile drawn from the plant's levels and pumped lines: water levels in blue, the energy line in red. A
review drawing; levels marked P are proposed.*

## Put it on the site and in 3D

Agents fit the plant to its site, produce layout and GA sheets, route piping with its take-off, and build a 3D model
in which every item is sized from the vendor submittal on record. Civil agents find waterlogging from terrain data and
size storage, drains, platforms and roads. Structural agents draft liquid-retaining concrete tanks with their
calculation reports and bar schedules; those checks are being requalified.

![A site plan, a 3D model of a water reuse plant and a cutaway of a containerised pilot plant](docs/assets/layout-to-3d.jpg)

*From a site plan to 3D: a water reuse plant and a containerised pilot plant. Review models, not issued designs.*

![A 3D model of a gas compression bay with its compressor, coolers, filters, vessels and routed piping](docs/assets/gas-bay-model.jpg)

*One bay of a biogas plant expansion, modelled before it is built: low-pressure gas in blue, high-pressure gas in
orange, each line routed from the P&ID. The existing plant and the membrane rack are left out. A review model, not an
issued design.*

## Control it

Agents write the client's control philosophy package from one control basis: narrative, I/O list, cause-and-effect
matrix, alarm schedule, sequence charts and P&ID tag redlines. A house library of control recipes, each accepted on a
real project, covers about fifty process families. Control code is built, unit-tested and simulated offline on two
independent toolchains and a soft PLC. A second model from a different vendor reviews the package as a programmer
would.

## Plan the build

Agents can turn an issued package into a construction schedule with Monte Carlo finish dates built on real vendor lead
times, a cash curve and 4D playback. This is built and tested, not yet used on a client deliverable.

![Two charts of simulated finish dates: a histogram by week and the chance of finishing by each month](docs/assets/finish-dates.png)

*A finish date as a range, not a promise: 5,000 simulated schedules for one plant, in months after notice to proceed.*

## Run it with a calibrated twin

A live twin of an operating biomethane plant reads plant data every ten minutes. The plant is run by a developer our
founder part-owns. The twin flags abnormal conditions, diagnoses their likely causes and writes nightly and weekly
reports. Operators ask what-if questions across every
lever within the plant's limits, and the optimiser finds the best reachable operating point.

![The twin's model of a two-stage gas membrane upgrading train, with its explanation of each stage](docs/assets/twin-membranes.jpg)

*The twin explains its own equipment: two membrane stages that take carbon dioxide out of the gas, drawn as built
from the plant's records.*

Agents trace an operating loss to its physical cause and confirm it with a field trial. Expansion studies are sized
around the equipment already bought and what it actually does. Each refit on operating data sharpens the models that
design the next plant.

![A screw compressor cutaway explainer from the twin, beside a trend from the plant's operating data](docs/assets/operations.jpg)

*Inside the twin: how the feed-gas compressor works, and a trend from the plant's operating data.*

## Bring an existing plant in

From a plant's records alone, agents build its engineering home: a source register, the design basis as recorded,
extracted P&ID content and an as-built block flow diagram to check against the plant. Existing PLC programs are read
for logic defects and translated into house code with an equivalence check.

## Explain it

Agents build interactive explainers for the equipment we specify and produce films from real work products.

![An interactive explainer for an agitated thin-film dryer, showing the liquor turning to powder down the heated wall](docs/assets/explainer-dryer.jpg)

*How an agitated thin-film dryer turns liquor into powder down its heated wall.*

[![A frame from our film: sixteen real work products from specialist agents working one request at once](docs/assets/film-teams.jpg)](https://puranwater.com/)

*An email in, a workflow running: one request worked by the specialist team at once. A frame from
[our film](https://puranwater.com/).*

## How the work compounds

- Every owner decision becomes a house rule enforced in shared code. The next project inherits it.
- A second model from a different vendor reviews engineering changes before they land.
- A defect found on one project is fixed in shared code at once. A pinned project adopts the fix deliberately.
- Operating data recalibrates the models, and the calibrated models design the next plant.

## Work with Puran Water

- [Ask us through your agent](https://puranwater.com/#mcp): your AI agent can check fit, list the data we need and,
  after you confirm by email, send us a brief. Endpoint: `https://intake.puranwater.com/mcp`.
  [Details](docs/integration/mcp.md).
- [Deliverables your team's agents can use](docs/integration/deliverables.md): documents and structured records for
  the same design.
- [Book a call](https://calendar.app.google/M1jzSdCB51sYiWux6) or write through [puranwater.com](https://puranwater.com/#contact).

## Public engineering tools

| Repository | Use it for | Built on |
| --- | --- | --- |
| [fluids-mcp](https://github.com/puran-water/fluids-mcp) | Pipe flow, pipe and valve sizing, fluid properties and bounded sweeps. | [fluids](https://github.com/CalebBell/fluids) and [thermo](https://github.com/CalebBell/thermo) by [Caleb Bell](https://github.com/CalebBell); [CoolProp](https://github.com/CoolProp/CoolProp) |
| [heat-transfer-mcp](https://github.com/puran-water/heat-transfer-mcp) | Heat exchangers, air cooling, heat loss, insulation and thermal properties. | [ht](https://github.com/CalebBell/ht), fluids, thermo and chemicals by [Caleb Bell](https://github.com/CalebBell); [CoolProp](https://github.com/CoolProp/CoolProp) |
| [water-chemistry-mcp](https://github.com/puran-water/water-chemistry-mcp) | PHREEQC speciation, mixing, saturation and chemical-dosing screens. | [PHREEQC](https://www.usgs.gov/software/phreeqc-version-3) (USGS) through [PhreeqPython](https://github.com/Vitens/phreeqpython) (Vitens) |
| [corrosion-engineering-mcp](https://github.com/puran-water/corrosion-engineering-mcp) | Corrosion chemistry and model-specific screening with applicability limits. | [U.S. Naval Research Laboratory corrosion models](https://github.com/USNavalResearchLaboratory/corrosion-modeling-applications), [norsokm506](https://github.com/dungnguyen2/norsokm506), PHREEQC |
| [qsdsan-engine-mcp](https://github.com/puran-water/qsdsan-engine-mcp) | Dynamic treatment-process simulation with numerical time series. | [QSDsan](https://github.com/QSD-Group/QSDsan) (Quantitative Sustainable Design Group) and [BioSTEAM](https://github.com/BioSTEAMDevelopmentGroup/biosteam) |
| [watertap-engine-mcp](https://github.com/puran-water/watertap-engine-mcp) | Steady-state WaterTAP, IDAES and Pyomo flowsheets with solver diagnostics. | [WaterTAP](https://github.com/watertap-org/watertap), [IDAES](https://github.com/IDAES/idaes-pse) and [Pyomo](https://github.com/Pyomo/pyomo) |
| [autocad-mcp](https://github.com/puran-water/autocad-mcp) | AutoCAD LT 2024+ automation, full AutoCAD support awaiting its first field run, and a headless DXF backend. Contributions welcome. | Puran Water's own code; headless backend on [ezdxf](https://github.com/mozman/ezdxf) |

The six engine servers were last updated from PuranOS on December 18, 2026. Each README gives the install command,
client configuration, known issues and licences. [Distribution and other public repositories](docs/public-tools.md).

## Read further

[Current capability notes](docs/current-state.md) · [Specialist roles](docs/architecture/personas/README.md) ·
[Workflows](docs/workflows.md) · [Studio](docs/studio.md) · [Architecture](docs/architecture/README.md) ·
[Documentation index](docs/README.md)
