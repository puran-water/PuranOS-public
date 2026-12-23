# Current capability notes

Reviewed December 22, 2026 against the working monorepo. This replaces the December 18 review. Two standings are used:

- **In use**: used on a real project deliverable or a live plant.
- **Built and tested**: working and tested, not yet used on a client deliverable.

Anything still being built is named as such. A capability listed here is not an offer to issue a design: every
release needs a licensed engineer's decision and authorization.

## Process engineering

| Capability | Standing | Limits |
| --- | --- | --- |
| Whole-plant sizing and balance: every unit sized, recycles converged, mass and heat closed, stream table and block flow diagram per scheme. | In use | Basis, model applicability and closure are reviewed for the actual duty. |
| More than fifty process model families inside the balance, including membrane bioreactors, digester cascades, evaporators and MVR, and two- to four-stage gas membrane upgrading. | In use for the families used on projects; built and tested for the rest | A full flowsheet runs natively in WaterTAP for only a few units. |
| A changed basis re-runs the affected checks and refuses stale results. | Built and tested | |
| Design-option sweeps across a solved plant, reporting infeasible options as well as cheaper ones. | In use (internal study) | |
| Supplier design tools run headlessly for our own feed, with the report kept with the basis. | Built and tested | Needs the supplier's licence. |
| Technology scouting across patents, grants, papers and trade press, placed against the house process library. | Built and tested | Engineers judge value. |

## Digital twins and operations

| Capability | Standing | Limits |
| --- | --- | --- |
| A live twin of an operating biomethane plant: plant data every ten minutes, abnormal-condition flags, likely causes, nightly and weekly reports. | In use on a live plant | One live twin today; other site configurations are built, not live. |
| What-if optimisation across every operating lever within the plant's limits. | In use | |
| Root-cause investigations from plant data and drawings, confirmed by field trial. | In use | |
| Expansion studies sized around equipment already bought and its measured behaviour. | In use | |
| Onboarding an existing plant from its records: source register, recorded basis, extracted P&ID content, as-built block flow diagram. | In use (partial) | The acceptance check against past queries is partial. |
| An operating knowledge store of reviewed incidents and facts, updated nightly. | In use (internal) | Capture from mail is still in trial. |
| Running the control program against modelled process physics before commissioning. | Being built | |

## Layout, 3D, civil and structural

| Capability | Standing | Limits |
| --- | --- | --- |
| Browser-viewable 3D plant model with every item sized from the vendor submittal on record and an item register naming each basis. | In use, for review | Not issued as a design model. |
| Plant layout, equipment GA and piping layout sheets, every tag checked against the engineering record. | In use | |
| Proposal-stage 3D concept views of each scheme. | In use | |
| Spec-driven 3D piping routing with take-off, reviewed for constructability, operability and safety. | In use (routing); built and tested (review lenses) | |
| Cable tray and raceway routing from the cable schedule. | Built and tested | |
| Site stormwater studies from contours, terrain models or survey points: waterlogging, retention and harvesting storage on the site map. | In use, concept level | Indicative, not a drainage design. |
| LiDAR terrain, storm drain sizing, grading with cut-and-fill balance, plant roads and pavement, utility building coordination, construction QA traceability. | Built and tested | |
| Liquid-retaining concrete tanks: analysis model, calculation report, bar schedule and quantities, with thermal, sloshing and raft checks. | Being requalified | A December 2026 review found defects in the checks. Results are not quoted until the corrected designs hold on a finer mesh. |
| Civil, structural and electrical design-code values for seven countries, held as cited data. | Built and tested | Unread, draft or superseded values are refused. |

## Control and electrical

| Capability | Standing | Limits |
| --- | --- | --- |
| Control philosophy package from one control basis: narrative, I/O list, cause-and-effect matrix, alarm schedule, sequence charts, P&ID tag redlines. | In use | |
| House library of control recipes for about fifty process families, each accepted on a real project. | In use | |
| Control code built, linted, unit-tested and simulated offline on two independent toolchains and a soft PLC, exported to vendor formats. | Built and tested | No live PLC is touched. |
| Control program written first, with every control document generated from it. | Built and tested | The first project package is in review. |
| Legacy PLC audit for logic defects; translation into house code with an equivalence check. | In use (audit); built and tested (translation) | |
| Programmer review of the control package by a second model from a different vendor. | In use | |
| ISA-101-style HMI mock-up with a binding table for the integrator. | Built and tested | A mock-up, not a SCADA system. |
| Electrical load list from the plant registry; single-line diagram, cable and motor control centre schedules, motor starting and fault level studies from one electrical basis. | In use (load list); built and tested (the rest) | Kept internal until the utility data, motor data and cable routes are confirmed. |

## Deliverables, procurement and construction

| Capability | Standing | Limits |
| --- | --- | --- |
| Technical proposal and priced offer for each scheme, every running-cost head priced. | In use | Release needs authorization. |
| Front-end engineering package coordinated across disciplines, with independent review before issue. | In use for internal review | |
| Third-party review of another engineer's design against its basis. | In use | |
| Tender go or no-go review with pre-bid queries. | In use | |
| One sealed process datasheet per purchased item family as the RFQ source. | In use | |
| Ranked RFQ packages tied to their datasheets. | Built and tested | |
| Construction schedule from an issued package, Monte Carlo finish dates on real vendor lead times, monthly cash curve, 4D playback. | Built and tested | |
| Drawing and document control: one merged PDF per drawing and revision, a live register. | Built and tested | |
| A proposal pack within a day of intake. | Being built | A target, not yet shown. |

## Client-facing

| Capability | Standing | Limits |
| --- | --- | --- |
| Public MCP intake: a prospect's agent checks fit, lists the data we need and, after email confirmation, sends a brief. | In use | Reads no project records. |
| Studio: retained drawings, concept geometry and engineering evidence reviewed in a browser. | In use (internal and controlled access) | Review standing, not issued design. |
| Interactive equipment explainers and films made from real work products. | In use | |
| Preliminary proposals through an authenticated client service. | Being built | |

## Business operations

| Capability | Standing | Limits |
| --- | --- | --- |
| Specialists dispatched from a Teams mention; requests without authority go to the principals as approve or decline cards. | In use | |
| Mail and messages sent after preview and approval; chat archives searched. | In use | |
| Contracts sent for e-signature and filed automatically when signed. | In use | |
| Agent tasks on an in-house board. | In use | |

## Public tools

The six engine servers (fluids, heat transfer, water chemistry, corrosion, QSDsan, WaterTAP) are standalone releases
last updated from PuranOS on December 18, 2026. autocad-mcp drives AutoCAD LT 2024+, supports full AutoCAD (awaiting its first field run) and accepts contributions. See
[public-tools.md](public-tools.md).

## Public versus private

These notes describe capabilities. They do not expose client or supplier records, credentials, private instructions
or commercial authority. Images in this repository come from real work, with identifiers masked; captions state their
standing.
