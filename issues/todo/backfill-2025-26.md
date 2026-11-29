# Backfill 2025-26 public artifacts from silver

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: gold-daily-artifacts-empty, latest-index-monotonic

## Why
Silver holds 2025-26 data through 2026-03-10, but none of it was ever published as served artifacts. Last season's history would let agents compare seasons.

## Done when
- Every 2025-26 date in silver is replayed through gold, and `served/` has the daily artifacts and 2025-26 season summaries.
- `latest.json` still points at the current season afterwards.
- Either a `nba_2025_26.duckdb` is published, or the current DB covers both seasons; the choice is written down in the agent entry point.

## Notes
- Needs [latest-index-monotonic](latest-index-monotonic.md) first, or the replay rewinds `latest.json`.
- From `meta/plans/season-2026-27-followups/09-*.md` (PR #964).
