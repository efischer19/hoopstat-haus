# Gold writes no player_daily or team_daily artifacts

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent, you for `aws login`
Size: local

## Why
The pipeline runs every day (`https://hoopstat.haus/index/latest.json` showed `latest_date: 2026-11-28` on 2026-11-29), but only `top_lists/` gets published. The 2026-11-28 Build Database run listed `served/player_daily: 0 files`, `team_daily: 0`, `season_player: 0`, `top_lists: 249`, so the DuckDB file has rows only in `top_lists` (2,328). Per-player and per-team data, the useful part, never reaches the public side. Everything an agent would want depends on this.

## Done when
- The cause is found in the gold Lambda's CloudWatch logs and fixed.
- `served/player_daily/{date}/` and `served/team_daily/{date}/` are written for each new game date, and a sample artifact loads via `https://hoopstat.haus/player_daily/{date}/{player_id}.json`.
- A failed artifact write fails the gold run (or at least makes it report an error), instead of being logged and skipped.
- The next Build Database run shows non-zero `player_daily_stats` and `team_daily_stats`.
- Missing dates since opening night (2026-10-20) are replayed (`gh workflow run silver-processing.yml -f date=...`), or the replay is filed as its own issue.

## Notes
- Suspect: `write_player_daily_artifacts` (`apps/gold-analytics/app/json_artifacts.py:107-140`) validates each row with `GoldPlayerDailyStats`, catches every exception, logs it and continues. The caller ignores the `False` return (`apps/gold-analytics/app/processors.py:985`, and `:1020` for teams). `top_lists` skips that model, which fits the symptom. Likely culprits: `minutes_played` arriving as `"MM:SS"`, a required int that's NaN, or a validator (`true_shooting_percentage`, `season`).
- A quick local check: run `_prepare_player_daily_data` + `GoldPlayerDailyStats(**...)` on one day of real silver data.
- Needs AWS access for the logs. Ask the owner to run `aws login` first.
- Covers what `meta/plans/season-2026-27-readiness/01-gold-publishing-smoke-test.md` (PR #964) set out to prove.
