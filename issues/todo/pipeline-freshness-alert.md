# Alert when the pipeline stops producing fresh data

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why
Bronze failed every day from 2026-03-10 to 2026-10-10 and nothing noticed. The empty player artifacts in [gold-daily-artifacts-empty](gold-daily-artifacts-empty.md) went unnoticed too, because Build Database stays green with zero rows.

## Done when
- A scheduled workflow (daily, after Build Database, plus `workflow_dispatch`) fails when:
  - `https://hoopstat.haus/index/latest.json` `latest_date` lags the last date with completed NBA games by more than 1 day (no false alarms on off days or the All-Star break; skipped off-season), or
  - bronze `_metadata/summary.json` `last_successful_run` is older than ~30 hours, or
  - the compiled DB has 0 rows in `player_daily_stats` during the season.
- The job summary prints what it checked. A failed scheduled run plus GitHub's email is the whole alert (no SNS or Slack).

## Notes
- Get game dates from `cdn.nba.com`'s static schedule JSON; stats.nba.com may block GitHub runners.
- Could replace `apps/health-aggregator` outright; see [prune-unused-code](prune-unused-code.md).
- From `meta/plans/season-2026-27-readiness/05-*.md` (PR #964).
