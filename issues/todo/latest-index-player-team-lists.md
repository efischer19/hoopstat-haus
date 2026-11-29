# Player and team lists in latest.json

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: gold-daily-artifacts-empty

## Why
`served/index/latest.json` holds only `latest_date`, `available_data` and `updated_at`. No client, whether an agent or the frontend, can find a player's artifact without already knowing NBA IDs. The frontend's selectors expect `players` and `teams` arrays, which gold never writes.

## Done when
- `latest.json` has `players: [{id, name, team_id}]` and `teams: [{id, name}]` for every player and team with a daily artifact on `latest_date`, sorted by name.
- IDs match artifact filenames, so `player_daily/{latest_date}/{id}.json` resolves for every listed player.
- Existing fields are unchanged; db-compiler, `build-database.yml`, the health aggregator and the MCP proxy still parse it.
- Unit tests cover the new fields and an empty day; gold tests pass and ruff is clean.

## Notes
- `GoldProcessor.process_date()` already has the player and team DataFrames when it calls `write_latest_index`; pass them in rather than listing S3.
- Same writer as [latest-index-monotonic](latest-index-monotonic.md). That one is a `sample` task (owner writes it), so keep this change separate.
- From `meta/plans/season-2026-27-readiness/02b-*.md` (PR #964).
