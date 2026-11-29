# Publish a static entry point for agents (llms.txt)

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: gold-daily-artifacts-empty, season-summaries-in-daily-build, latest-index-player-team-lists

## Why
The fastest way to make the data useful to agents needs no server at all. Any agent that can fetch a URL or run DuckDB can already read `https://hoopstat.haus/`, but nothing tells it what's there. A single static description page is the rudimentary "MCP": public data in S3 behind CloudFront, plus instructions.

## Done when
- `https://hoopstat.haus/llms.txt` (and a copy at `/AGENTS.md`, or a link from it) is published from the repo and served with a text content type.
- It covers: what the data is (NBA, current season, regular season only, updated daily around 9am ET), the URL layout (`index/latest.json`, `player_daily/{date}/{id}.json`, `team_daily/`, `top_lists/{date}/{metric}.json`, `season_player/`, `season_team/`, `db/nba_current_season.duckdb` and `.sqlite`), the table and view names with key columns, and a few worked examples:
  - `duckdb -c "ATTACH 'https://hoopstat.haus/db/nba_current_season.duckdb' AS h (READ_ONLY); SELECT * FROM h.v_player_current_averages LIMIT 10"`
  - `curl https://hoopstat.haus/index/latest.json`
- It states that missing keys return 403, not 404 (CloudFront with OAC).
- It's tested by pointing a fresh agent session at the URL with only "use hoopstat.haus to answer: who leads the league in points per game?" and getting a correct answer.

## Notes
- Keep the schema section generated from db-compiler's schema, or check it in CI, so it can't drift.
- Upload it in `build-database.yml` next to the DB files (`served/llms.txt`), or in a separate workflow if that's simpler. Confirm the CloudFront behavior serves it with no cache surprises.
- A real MCP server comes after: [mcp-proxy-usable](mcp-proxy-usable.md).
