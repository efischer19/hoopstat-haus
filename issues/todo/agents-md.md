# Replace copilot-instructions.md with AGENTS.md

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local

## Why
`.github/copilot-instructions.md` is 110 lines written for Copilot coding PRs: ADR checklists, feature-request templates, conventions for apps and libs that are about to shrink. Agents now read `AGENTS.md`, and a root instructions file should be short.

## Done when
- A root `AGENTS.md` of at most ~40 lines: what the repo is, how to run tests and lint, where the issues live (`issues/`), how deploys happen (which workflows fire on push to `main`), and the hard rules (the 4:30am ET Pi window, OIDC, nothing private in a public repo). `CLAUDE.md` contains `@AGENTS.md`.
- Per-app detail lives in short `AGENTS.md` files next to the code only where it's really needed (bronze and the Pi, gold), not in the root.
- `.github/copilot-instructions.md`, `.github/ISSUE_TEMPLATE/` and the ADR checklist in the PR template are removed.

## Notes
- Do this after [prune-unused-code](prune-unused-code.md) and [uv-workspace](uv-workspace.md) if they land soon, so it describes the repo as it is.
