# Make the MCP proxy installable and useful

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: public-data-url, gold-daily-artifacts-empty

## Why
`apps/mcp-local-proxy` has two tools, `get_index` and `get_artifact(resource_uri)`, so a model has to know NBA IDs and the S3 layout already. It pins `mcp ^1.27` (2.x renamed `FastMCP` to `MCPServer`), its import package is literally `app`, and it was never published (PyPI 404 for `hoopstat-mcp` and `hoopstat-mcp-proxy`, checked 2026-11-29).

## Done when
- The proxy runs on mcp 2.x, and the package is renamed (for example `hoopstat_mcp`) with the `hoopstat-mcp` console script.
- It installs straight from GitHub with no PyPI step: `uvx --from "git+https://github.com/efischer19/hoopstat-haus#subdirectory=apps/mcp-local-proxy" hoopstat-mcp`. That command is documented in `MCP_SETUP.md` and in [agent-entry-point](agent-entry-point.md).
- Tools a model can use: `search_players(name)`, `search_teams(name)`, `get_latest_leaders(metric?)`, and `query_sql(sql)`, which runs a read-only query against the public DuckDB file via httpfs with row and time limits. Add `get_player_season` / `get_team_season` once the season tables are populated.
- Docstrings say what each tool returns and that season stats are regular season only.
- Tests use fixtures, with no live network. Verified once in a real MCP client over stdio.

## Notes
- `query_sql` alone covers most questions; the other tools are conveniences. DuckDB can be an optional extra if the install size matters.
- PyPI publishing (trusted publisher, `publish-mcp-proxy.yml`) is optional and needs the owner on pypi.org. File it separately if wanted.
- A hosted remote MCP (e.g. a Lambda function URL) is new AWS infrastructure. Owner decision; not in scope.
- Replaces follow-ups 07 and 08 in `meta/plans/season-2026-27-followups/` (PR #964).
