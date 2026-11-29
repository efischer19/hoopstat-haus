# README says honestly what works

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: agent-entry-point

## Why
The README describes a finished product. On 2026-11-29 the true state was: the daily pipeline runs and publishes `latest.json` and `top_lists`; per-player, per-team and season data are not published; there's no frontend and no installable MCP server.

## Done when
- A "Project status" section right under the one-line description: 3–8 plain bullets on what works, what's partial and what's planned, dated.
- The quick start shows what works today (`llms.txt`, the DuckDB one-liner, the `uvx` MCP command once [mcp-proxy-usable](mcp-proxy-usable.md) lands). Anything that doesn't work is removed or caveated.
- The rest of the README is cut to match the pruned repo.
