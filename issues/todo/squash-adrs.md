# Squash the ADRs into one short decisions record

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent, you to review
Size: local
Blocked by: drop-multi-repo-migration

## Why
`meta/adr/` has 41 ADRs plus an accept workflow. Many describe tools being replaced (Poetry, black, mkdocs, the multi-repo plan) or features never built. An agent reading them can't tell which still hold.

## Done when
- `docs/decisions.md` holds the decisions that are still true, one short dated entry each (AWS + Terraform + OIDC, single environment, medallion in S3 with Parquet, public static artifacts behind one CloudFront domain, the Pi runs bronze, all compute client-side for MCP, and so on), plus the new ones (single repo, uv, markdown issues).
- `meta/adr/` is deleted (git keeps the history), along with stale `meta/*.md` strategy docs and the old `meta/plans/` folders, once their open items are in `issues/`.
- No live doc still links to a removed ADR.
