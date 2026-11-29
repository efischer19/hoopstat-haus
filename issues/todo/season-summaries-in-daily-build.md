# Daily build generates season summaries

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: gold-daily-artifacts-empty

## Why
Season-to-date aggregates (`served/season_player/{season}/`, `served/season_team/{season}/`) are only written by gold's CLI (`season-players` / `season-teams` in `apps/gold-analytics/app/main.py`). Nothing runs them, so `player_season_summary` and `team_season_summary` in the public DuckDB file are always empty. "How is X doing this season?" is the first question an agent will ask.

## Done when
- `.github/workflows/build-database.yml` runs gold `season-players` and `season-teams` for the current season before compiling (season derived from today's date, Oct–Jun → `YYYY-YY`, overridable by a dispatch input).
- This runs in GitHub Actions with OIDC, not in the gold Lambda (5-minute timeout).
- The cron sits after the pipeline (for example `0 11 * * *`, with a comment about the Pi's 4:30am ET run). GitHub currently starts the `0 6` job 6–10 hours late, which hides the ordering bug.
- A dispatched run produces non-empty season tables for 2026-27, regular season (`002`) games only.
- The step logs its duration, so growth through the season is visible.

## Notes
- The OIDC role for Build Database may need silver read and `served/season_*` write; check `infrastructure/main.tf`. An infrastructure change goes through `infrastructure.yml`.
- From `meta/plans/season-2026-27-readiness/04-*.md` (PR #964).
