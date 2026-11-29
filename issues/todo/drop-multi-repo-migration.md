# Drop the multi-repo / blueprint migration

Opened: 2026-11-29
Priority: later
Status: todo
Who: you, then agent
Size: local

## Why
Issue #693 and draft PR #694 plan 38 tickets: four blueprint template repos, then `hoopstat-data` and `hoopstat-app` cut from them, then a v1 redeploy. As of 2026-11-29 the blueprint repos exist, `hoopstat-app` exists (last pushed 2026-07-25, with this repo as a submodule), `hoopstat-data` was never created, and only ticket 01 (file mapping) landed. The plan was shaped by a GitHub-issues-plus-Copilot workflow that's no longer the constraint. Nothing in production depends on it, and keeping it open blocks simplification ("don't change X, it moves in the split").

## Done when
- The owner confirms: hoopstat-haus stays a single repo, and the blueprint repos and `hoopstat-app` are archived or left alone.
- #693 is closed and #694 closed unmerged, each with a one-line comment pointing here.
- `meta/plans/multi-epic-migration/` is deleted, and any notes elsewhere that defer work "until the split" are updated.
- A short entry in the decisions record (see [squash-adrs](squash-adrs.md)) says why.

## Notes
- Closing GitHub issues and PRs and archiving repos are GitHub changes: the owner does them or explicitly OKs them.
- If a frontend comes back, it can live in this repo (`frontend-app/`) or in `hoopstat-app`, reading the same public URLs. No split is needed for that.
