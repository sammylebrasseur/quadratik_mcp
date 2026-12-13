# brand_6_mcp_server/ — Quadratik MCP server (the root's `mcp_server/` until 2026-11-30)

Git submodule of `entity_1` (the entity-1 monorepo, itself a submodule of the `quadratik` MASTER MONOREPO): **moved from the root's `mcp_server/` and renamed `brand_6_mcp_server/` on 2026-11-30** (brand 6 = Quadratik in `master.brands`; the GitHub repo was renamed the same day, the old URL redirects — the 2026-11-30 section of `../CLAUDE.md`). The root `CLAUDE.md` holds the entity/brand/offer taxonomy, the rules, the Quadratik.AI product offer, the key URLs and the company strategy; this file holds what the monorepo knows about this directory.

- Framework: FastMCP (Python)
- github {
  `url`: `https://github.com/sl-holdings/brand_6_mcp_server` (PUBLIC; named `quadratik_mcp` until 2026-11-30 — the old URL redirects; the GitHub org was renamed `quadratik-ai` → `sl-holdings` on 2026-09-27; GitHub redirects the old URLs for now)
  `branches`: [`main`, `development`]
}
- deployment {
  `hosted_on`: `Railway`,
  `url`: `https://quadratikmcp-production.up.railway.app`,
  `state`: NOT LIVE — the URL answers HTTP 404 `Application not found` (measured 2026-12-13; the user the same day: "This server is not live"). Since when is not established.
}

## MCP marketplace status

- **Smithery**: Published
- **Official MCP Registry**: Published as `io.github.quadratik-ai/quadratik` — [https://registry.modelcontextprotocol.io/servers/io.github.quadratik-ai/quadratik](https://registry.modelcontextprotocol.io/servers/io.github.quadratik-ai/quadratik). **Broken by the org rename (2026-09-27):** the registry ties an `io.github.<org>` namespace to membership of that GitHub org, so that listing can no longer be updated or removed from our side. `server.json` now carries `io.github.sl-holdings/quadratik` and the real repo URL (`sl-holdings/brand_6_mcp_server` since the 2026-11-30 repo rename, `sl-holdings/quadratik_mcp` before; the old file pointed at a `quadratik-ai/quadratik` repo that never existed in the org), so the NEXT `mcp-publisher publish` (after `mcp-publisher login github` as a member of `sl-holdings`) creates a fresh listing under the new namespace — NOT done yet; the old listing keeps pointing at the same Railway URL, and PulseMCP will pick the new one up on its weekly ingest. Smithery is tied to the GitHub repo as well — re-check its listing / deploy hook after the rename.
- **Glama**: Submitted as Connector (pending review)
- **mcp.so**: Submission failed due to auth glitch, needs retry
- **PulseMCP**: Auto-ingests from official MCP registry weekly, no manual submission needed

## MCP marketplace description

> Search, save, and export from a database of 220M+ B2B contacts. Filter by job title, seniority, industry, location, company size, and more.

## MCP server notes

- Transport: stdio (local) and streamable HTTP (hosted)
- API key accepted via `X-API-Key` header or `?apiKey=` query param
- Search works without auth (masked results); write operations require API key
