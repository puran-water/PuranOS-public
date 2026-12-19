# Public engineering tools

Open-source engineering libraries, adapted for PuranOS as MCP servers by Puran Water and free to use with any MCP client. The methods belong to the projects credited in each row. They return numbers and structured evidence; your agent writes the explanation.

## Engineering calculation servers

| Repository | Use it for | Built on |
| --- | --- | --- |
| [fluids-mcp](https://github.com/puran-water/fluids-mcp) | Pipe flow, pipe and valve sizing, fluid properties and bounded sweeps. | [fluids](https://github.com/CalebBell/fluids) and [thermo](https://github.com/CalebBell/thermo) by [Caleb Bell](https://github.com/CalebBell); [CoolProp](https://github.com/CoolProp/CoolProp) |
| [heat-transfer-mcp](https://github.com/puran-water/heat-transfer-mcp) | Heat exchangers, air cooling, heat loss, insulation and thermal properties. | [ht](https://github.com/CalebBell/ht), fluids, thermo and chemicals by [Caleb Bell](https://github.com/CalebBell); [CoolProp](https://github.com/CoolProp/CoolProp) |
| [water-chemistry-mcp](https://github.com/puran-water/water-chemistry-mcp) | PHREEQC speciation, mixing, saturation and chemical-dosing screens. | [PHREEQC](https://www.usgs.gov/software/phreeqc-version-3) (USGS) through [PhreeqPython](https://github.com/Vitens/phreeqpython) (Vitens) |
| [corrosion-engineering-mcp](https://github.com/puran-water/corrosion-engineering-mcp) | Corrosion chemistry and model-specific screening with applicability limits. | [U.S. Naval Research Laboratory corrosion models](https://github.com/USNavalResearchLaboratory/corrosion-modeling-applications), [norsokm506](https://github.com/dungnguyen2/norsokm506), PHREEQC |
| [qsdsan-engine-mcp](https://github.com/puran-water/qsdsan-engine-mcp) | Dynamic treatment-process simulation, job state and numerical time series. | [QSDsan](https://github.com/QSD-Group/QSDsan) (Quantitative Sustainable Design Group) and [BioSTEAM](https://github.com/BioSTEAMDevelopmentGroup/biosteam) |
| [watertap-engine-mcp](https://github.com/puran-water/watertap-engine-mcp) | Steady-state WaterTAP, IDAES and Pyomo flowsheets with solver diagnostics. | [WaterTAP](https://github.com/watertap-org/watertap), [IDAES](https://github.com/IDAES/idaes-pse) and [Pyomo](https://github.com/Pyomo/pyomo) |

These six servers were last updated from PuranOS on December 18, 2026. Updates are exported from real project work after privacy, secret and rights checks. Each README gives the install command, client configuration, known issues and licence inventory.

The servers run as local MCP stdio entrypoints. They install from public Git sources, including the small `puran-mcp-support` package hosted in the fluids repository. They are not published on PyPI. `v0.1.0` preserves the initial release. Each export records its PuranOS source commit in `.puran-mirror.json`, and privacy, secrets, rights and packaging checks run before any export. Installed tools change only when you reinstall or upgrade them. Pin both the server and support commits for repeatable results.

The packages do not include customer records, supplier pricing, internal project approvals or the proposal and front-end engineering workflows.

## Other public repositories

- [autocad-mcp](https://github.com/puran-water/autocad-mcp): Puran Water's own AutoCAD LT 2024+ automation on Windows, plus a separate headless DXF backend. Full AutoCAD is supported since December 2026 and awaits its first field run. It accepts contributions.
- [freecad-mcp](https://github.com/puran-water/freecad-mcp): a FreeCAD integration fork. It needs its add-on and runtime.
- [pandid](https://github.com/puran-water/pandid): a process-drawing fork. Stream labels are supplied data, not a mass-balance calculation.
- [quetzal](https://github.com/puran-water/quetzal): a FreeCAD workbench fork with its own installation and upstream requirements.
- [docuseal-customizations](https://github.com/puran-water/docuseal-customizations): published source for the Docuseal customization, with its AGPL obligations.
- [adm1-mcp](https://github.com/puran-water/adm1-mcp) and [mathcad-mcp](https://github.com/puran-water/mathcad-mcp): earlier integrations, outside the six-server export.

Archived repositories keep historical implementations. A candidate archive may gain a documentation notice while it stays archived; that is not a new release. Follow the active server READMEs for current installation.

[Puran Water](https://puranwater.com/) · [Describe your engineering need](https://puranwater.com/#contact)
