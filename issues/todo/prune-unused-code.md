# Delete the libs, apps and workflows that don't earn their keep

Opened: 2026-11-29
Priority: later
Status: todo
Who: agent
Size: local
Blocked by: drop-multi-repo-migration

## Why
About 25k lines of Python across 6 apps and 7 libs, 18 workflows, an mkdocs site and quarantine tooling, for a pipeline that is bronze → silver → gold → one DuckDB file. Most of the scaffolding was built for a bigger, multi-repo future.

## Done when
For each item below, it's either deleted or kept with a one-line reason in the PR:
- `libs/hoopstat-mock-data` (2.2k lines), `libs/hoopstat-e2e-testing`, `testing/` and `docker-compose.test.yml`: keep only fixtures that real tests use.
- `libs/hoopstat-observability` and `libs/hoopstat-config`: fold the few used helpers into the apps, or into `hoopstat-data`.
- `libs/hoopstat-s3` and `libs/hoopstat-nba_api`: merge into the app that uses them if only one does.
- `apps/health-aggregator` and `health-aggregator.yml`: replaced by [pipeline-freshness-alert](pipeline-freshness-alert.md).
- Workflows: `quarantine-replay.yml`, `quarantine-status.yml`, `create-planned-issues.yml`, `accept-adrs.yml`, `data-dictionary.yml`, `documentation.yml` and the mkdocs site (`docs-src/`, `mkdocs.yml`, `docs-requirements.txt`).
- `templates/python-app-template`, `repomix.config.json` and `meta/PROJECT_EVALUATION_REPORT.md`-style docs that describe a past state.
- CI, Lambda deploys and Build Database still pass afterwards.

## Notes
- Removing an app that has AWS resources (health aggregator Lambda, its S3 trigger) also means a Terraform change through `infrastructure.yml`. Plan output goes in the PR, and the apply needs the owner's OK.
- Split it into several PRs if it gets big: libs first, then apps and infra, then workflows and docs.
