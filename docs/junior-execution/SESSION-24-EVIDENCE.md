# Session 24 evidence

Phase 12B covers JR-231–JR-240 on `work/plogit-phase-12`. Builder Lead reviewed the checkpoints. Owner release approval is tracked separately.

## JR-231

Map full application regression and release gates.

The canonical Phase 12 baseline is `fcf8590639f57c947adf7b1e9bdae79aa1fab669`. `.github/workflows/ci.yml` owns Maven verification, npm lint/build/Vitest, isolated Compose, Semgrep blocking findings, Trivy filesystem and both runtime images, proxy validation and the main-only CD job with all six prerequisites. `SecurityConfig` owns session and CSRF enforcement. `AuthCsrfIntegrationTest`, `EngagementAuthzIntegrationTest`, `LogAuthzIntegrationTest` and `ExportIntegrationTest` assert denial and protection of persisted logs and audit evidence. `scripts/ci-compose-smoke.sh` invokes `scripts/ci-auth-smoke.sh` against disposable PostgreSQL. The package defines lint, build and test. Found that missing project files could skip validation steps and lint used `--if-present`. The exact baseline push run [46339765662](https://github.com/Edison3060/PLogIt/actions/runs/46339765662) failed Compose on a Maven Central HTTP 429. The [PR run 46339771549](https://github.com/Edison3060/PLogIt/actions/runs/46339771549) passed against its merge checkout. July planning documents describe historical snapshots. The repository maintainer owns the workflow and the Builder Lead reviewed this inventory. There was no application change.
