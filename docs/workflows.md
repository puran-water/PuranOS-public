# From design basis to proposal and front-end engineering

PuranOS agents take a client's design basis to a converged plant balance. The same basis carries into a technical proposal with a priced offer, and then into a front-end engineering package. A licensed engineer makes every decision.

```mermaid
flowchart TD
  A[Client basis and owner decisions] --> B[Every process unit sized]
  B --> C[Whole-plant balance converged with its recycles]
  C --> D[Retained engineering package]
  D --> E[Technical proposal and priced offer]
  D --> F[Front-end engineering package with independent review]
  D --> G[Studio review: drawings, 3D and linked evidence]
  E --> H[Authorized review and release]
  F --> H
```

## A plant design from your basis

Agents size every process unit and close the whole-plant mass and heat balance with its recycles. They deliver the block flow diagram and stream table for each scheme. Computed requirements stay separate from supplied values and from open inputs.

The design work covers:

- membrane bioreactors, digester cascades, membrane duties and odour control, modelled natively so a whole plant solves in minutes;
- forced-circulation multi-effect and MVR evaporation trains, with gas release and salt-dependent liquor properties solved inside the plant balance;
- two-, three- and four-stage gas membrane upgrading trains with recycle, rated and reconciled with the vendor's heat and material balance;
- WaterTAP/IDAES, QSDsan and PHREEQC as engines behind the plant model, with input-unit and applicability checks;
- a supplier's licensed design tool, such as an RO antiscalant projection, run headlessly for your feed with its report kept beside the basis.

When the basis changes, the affected screens and duties re-run, and stale results are refused before the plant is re-solved. Agents can also re-solve a converged plant across stated option values and report which options are infeasible, not only which are cheapest.

The engineering core is `/sizing-to-balance`. It checks coverage for every unit, pre-sizes each duty, applies a rigorous model where the duty calls for one and solves the connected plant. A missing input stays visible. A converged calculation does not turn an assumed feed into plant evidence. Code and source pins tie each result to the calculation that produced it.

## Proposal and priced offer

`/proposal-workflow` runs the sizing for each scheme. It then assembles a technical proposal and a priced commercial offer, with every running-cost head priced. Facts and tables are assembled from the engineering record. `pe-narrative` drafts the prose; `pe-process` reviews the technical text. Cost estimation prices the defined scope and keeps its commercial assumptions separate.

The hand-back is a proposal and offer ready for authorized review, with a transmittal index and the remaining conditions. Filing, sending and issue are separate decisions.

## Front-end engineering package

The sealed sizing package seeds the front-end engineering package. Discipline agents contribute datasheets, P&IDs, layouts, line and load lists, a control philosophy package and a 3D plant model. Checks find missing or conflicting information, and scoped repairs return to the responsible specialist. An independent review comes before issue. The owner decides exceptions and issue.

- One sealed process datasheet per purchased item family serves as the RFQ source.
- Each drawing number and revision is issued as one merged PDF, with a live document register.
- Nothing leaves without a provenance check on mail, uploads and calculation PDFs.

The proposal basis becomes coordinated engineering without being silently replaced by newer, unrelated project files.

## Control system from one basis

Agents write a client control philosophy package from one typed control basis and a recipe library. The package holds the narrative, I/O list, cause-and-effect matrix, alarm schedule, sequence charts and P&ID tag redlines. The recipes cover about fifty process families, each accepted on a real project.

A second model from a different vendor reviews the package as a programmer would. Control code is built, linted, unit-tested and compiled on two independent toolchains, then simulated on a soft PLC, without touching a live controller. Agents also audit an existing plant's PLC exports for logic defects such as bypassed shutdowns. Every control document can also be generated directly from the control program; the first project package made that way is in review.

## Existing and operating plants

- **Onboarding.** From a plant's records alone, agents build its engineering home: a source register, the design basis as recorded, extracted P&ID content and an as-built block flow diagram to check against the plant.
- **Live twin.** A live twin of an operating biomethane plant reads its plant data every ten minutes. It flags abnormal conditions, diagnoses likely causes and writes nightly and weekly operating reports. Operators ask what-if questions across every lever within the plant's limits.
- **Root cause.** Agents trace an operating loss to its physical cause and confirm it with a controlled field trial.
- **Expansion.** Agents size a new train around equipment already bought and the vendor's balance, then draft the RFQ and the balance request.

## Work around the engineering

- **Tender review.** A go or no-go recommendation on eligibility, risks and key dates, with pre-bid queries.
- **Design review.** A filed review of another engineer's design package against its basis.
- **Construction planning.** From an issued package, a CPM schedule, Monte Carlo finish dates built on real vendor lead times, a monthly cash curve and a 4D build playback.
- **RFQ packages.** Ranked packages for the bought-out items, each tied to its datasheet.
- **Technology scouting.** Scheduled scans of patents, grants, papers and trade press for new unit operations and AI tools. Each candidate is placed against the house process library; engineers judge its value.

## Review in Studio

[Studio](studio.md) shows retained publications from the same engineering identity and revision. Its review gates organize block flow diagrams, PFDs, P&IDs, concept geometry and their evidence. Seeing a publication in Studio does not release it.

These command names are PuranOS's internal procedures. They are not endpoints in the public MCP servers. See [public tools and their scope](public-tools.md).
