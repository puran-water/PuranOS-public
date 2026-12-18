# MCP surfaces and engineering libraries

MCP is how agents reach calculations and domain operations. Through it they run process simulations, CAD and 3D work, spatial and hydraulic studies, and contract analysis. Shared Python code imports engineering libraries directly; it does not call another MCP server for a local library function.

## Public calculations

[Current public packages](../../public-tools.md) cover fluids, heat transfer, water chemistry, corrosion, dynamic QSDsan studies and steady-state WaterTAP flowsheets. They run through local stdio and use a public support package. Each repository documents installation, limitations and licensing.

These tools return numerical results, diagnostics and provenance for each operation. The caller supplies interpretation and reporting. Public availability does not mean every correlation or platform is fully qualified.

## Internal servers

Internal servers give agents typed access to engineering domains. Examples with their own notes:

- [GIS MCP](../../servers/gis-mcp.md): project-area analysis, river networks, surface-water permanence and map export.
- [Hydraulic MCP](../../servers/hydraulic-mcp.md): water network simulation, scenarios, storage and pump-station sizing.
- [Legal MCP](../../servers/legal-mcp.md): typed contract terms, precedence, caps and cure periods.

## Internal workflows and records

The proposal and front-end engineering procedures, project registry, procurement records, vendor pricing and approval operations are internal. Installing a public tool does not grant access to them. Studio publishes retained review views under project access controls.

The public intake connector in [the integration guide](../../integration/mcp.md) is a separate discovery and engagement surface. It does not expose the internal engineering servers.

## Source and releases

The monorepo is the source of the released engineering servers. An export is rebuilt from it and checked for privacy, secrets, rights and package boundaries before publication. A failed check refuses the export without touching the internal change. Version tags are immutable. The current public releases date from November 2026.

[Workflows](../../workflows.md) · [Studio](../../studio.md) · [Specialists](../personas/README.md)
