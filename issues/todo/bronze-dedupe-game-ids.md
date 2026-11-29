# Bronze fetches each box score once per game

Opened: 2026-11-29
Priority: later
Status: todo
Who: sample
Size: local

## Why
`LeagueGameFinder` returns one row per team per game, and `DateScopedIngestion.run()` (`apps/bronze-ingestion/app/ingestion.py`) fetches a box score per row. That's two identical calls per game against stats.nba.com, the endpoint that silently blocked bronze from March to October 2026. Logs also report 30 "games" for a 15-game night.

## Done when
- Box scores are fetched once per unique `GAME_ID`, in first-seen order; the stored schedule JSON is unchanged.
- Logs, `_log_ingestion_summary`, `update_bronze_summary` and the success-rate math use the unique-game count.
- Unit test: two rows sharing a `GAME_ID` produce one `get_box_score` call. A real dry run for `2025-04-13` reports 15 games.

## Notes
- `sample` task: the owner writes the code and tests.
- Merging rebuilds the armv7 image (~2.5h). Don't merge within ~3h of the Pi's 4:30am ET run.
- From `meta/plans/season-2026-27-readiness/03-*.md` (PR #964).
