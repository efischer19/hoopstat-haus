# latest.json never moves backwards

Opened: 2026-11-29
Priority: later
Status: todo
Who: sample
Size: local

## Why
`JSONArtifactWriter.write_latest_index()` (`apps/gold-analytics/app/json_artifacts.py`) always overwrites `served/index/latest.json` with the date gold just processed. A replay, retry or backfill of an older date repoints the public index, and everything keyed off it, at stale data. The replays in [gold-daily-artifacts-empty](gold-daily-artifacts-empty.md) will do exactly that.

## Done when
- `write_latest_index(d)` writes only when no index exists, the existing one can't be parsed, or `d` is strictly newer than its `latest_date`.
- Unit tests: no index, newer (writes), same date (no-op), older (no-op), corrupt (writes).
- The key and JSON shape are unchanged.

## Notes
- `sample` task: the owner writes the code and tests.
- No locking. If concurrency ever matters, use S3 conditional writes (`If-Match`).
- From `meta/plans/season-2026-27-readiness/02-*.md` (PR #964).
