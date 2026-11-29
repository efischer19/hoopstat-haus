# Move from per-package Poetry to one uv workspace

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why
Each app, lib and template has its own Poetry project and lock file (about 13). That drives the Dependabot pile: 20 open PRs on 2026-11-29, some from June, many failing, plus the auto-merge and piwheels workarounds. One workspace with one lock file means one grouped update PR and one place to run tests.

## Done when
- The root `pyproject.toml` defines a uv workspace over the remaining apps and libs, with a single `uv.lock`. Local path deps become workspace members.
- CI runs `uv sync` + `uv run pytest` / `uv run ruff`. Dockerfiles (Lambda images, the Pi's armv7 bronze image) build from the workspace with `uv sync --package <app> --frozen`.
- `.github/dependabot.yml` is one `uv` entry, grouped and monthly, plus `github-actions`. The open Poetry Dependabot PRs are closed as superseded.
- `ADR-003` (Poetry) is marked superseded.
- Each deployed image is rebuilt and checked once: bronze on the Pi (outside the 4:30am ET window), silver, gold and health in Lambda.

## Notes
- Black goes too (ruff format). ADR-005 says ruff + black.
- Check how piwheels is used for armv7 wheels; uv supports extra indexes per package.
- Do it after [prune-unused-code](prune-unused-code.md) so there's less to move.
- Covers follow-up 10 (Dependabot merges triggering CI) in `meta/plans/season-2026-27-followups/` (PR #964) by removing most of the need.
