# Point code and docs at hoopstat.haus, not data.hoopstat.haus

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why
Everything public is served by one CloudFront distribution under `hoopstat.haus`. `data.hoopstat.haus` doesn't resolve (checked 2026-11-29), yet it's the default in `apps/mcp-local-proxy/app/http_client.py` and in the docs. The MCP proxy can't reach any data as shipped.

## Done when
- `DEFAULT_BASE_URL` in the MCP proxy is `https://hoopstat.haus` (still overridable via `HOOPSTAT_BASE_URL`), with tests updated.
- `apps/db-compiler/app/main.py`, `README.md`, `MCP_SETUP.md`, `apps/mcp-local-proxy/README.md` and `docs-src/DATABASE_GUIDE.md` are updated.
- `git grep "data\.hoopstat\.haus"` returns nothing outside ADRs and plans.
- Example URLs match real public paths (no `served/` prefix).

## Notes
- From `meta/plans/season-2026-27-readiness/06-*.md` (PR #964).
