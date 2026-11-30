# Session 24 evidence

Phase 12B covers JR-231–JR-240 on `work/plogit-phase-12`. Builder Lead reviewed the checkpoints. Owner release approval is tracked separately.

## JR-231

Map full application regression and release gates.

The canonical Phase 12 baseline is `fcf8590639f57c947adf7b1e9bdae79aa1fab669`. `.github/workflows/ci.yml` owns Maven verification, npm lint/build/Vitest, isolated Compose, Semgrep blocking findings, Trivy filesystem and both runtime images, proxy validation and the main-only CD job with all six prerequisites. `SecurityConfig` owns session and CSRF enforcement. `AuthCsrfIntegrationTest`, `EngagementAuthzIntegrationTest`, `LogAuthzIntegrationTest` and `ExportIntegrationTest` assert denial and protection of persisted logs and audit evidence. `scripts/ci-compose-smoke.sh` invokes `scripts/ci-auth-smoke.sh` against disposable PostgreSQL. The package defines lint, build and test. Found that missing project files could skip validation steps and lint used `--if-present`. The exact baseline push run [46339765662](https://github.com/Edison3060/PLogIt/actions/runs/46339765662) failed Compose on a Maven Central HTTP 429. The [PR run 46339771549](https://github.com/Edison3060/PLogIt/actions/runs/46339771549) passed against its merge checkout. July planning documents describe historical snapshots. The repository maintainer owns the workflow and the Builder Lead reviewed this inventory. There was no application change.

## JR-232

Specify exact revision and mandatory exit criteria.

DEC-2026-11-30-03 defines the gate evidence and approves a CI-only correction within the bounded session. The evidence input identifies the checkout SHA, workflow trigger, job names and conclusions, commands and redacted logs. The six validation jobs must pass and every required backend and frontend command must execute. Missing manifests or lint must fail. CD stays main-only with its existing dependencies and preflight. A failed, skipped or missing mandatory validation holds release. The maintainer owns approval of the phase candidate and the deployment operator owns production proof. On a validation branch CD is expected to be skipped.

## JR-233

Require manifests and frontend lint in CI.

The previous checkout could report green while required build or test steps were skipped. Made required manifests fail explicitly and made lint mandatory in `.github/workflows/ci.yml`. The commit starts branch CI with the full existing job set. Test outcome will be recorded after the run finishes.

### JR-233 result

Record passing exact revision regression.

Exact [push CI 46481022211](https://github.com/Edison3060/PLogIt/actions/runs/46481022211) completed successfully at checkout `4d4f8b024dbce84786b8eb102e7774555cc060de`. `mvn -B clean verify` passed 170 tests, including 18 export tests, on Temurin 21.0.13.1 and PostgreSQL 16.16 with zero failures, errors or skips. `npm ci`, `npm run lint`, `npm run build` and `npm test` passed. Vitest reported 25 tests in seven files. All 6 required jobs succeeded. Semgrep reported zero findings. Trivy 0.76.1 passed the blocking source and both runtime-image scans. Proxy, isolated Compose HTTP registration/login, CSRF denials with stable engagement count, logout/replay, upload denial without rows or files, trusted HTTPS and paired recovery all passed. CD was skipped. The local npm sequence also exited 0 on Node 24.22.3 and npm 11.19.1 with 25 tests. Proof consists of CI job logs and synthetic server fixtures.

## JR-234

Verify failure blocks validation and deployment.

Ran the two exact manifest guards from the corrected workflow in empty disposable directories with Bash. Both returned exit 1 and identified the absent file. Each returned exit 0 once its manifest existed. Ran exact `npm run lint` in a synthetic package with no lint script. npm 11.19.1 returned exit 1 and printed `Missing script`, while the package was the only file left. Examined actual main push [42213981592](https://github.com/Edison3060/PLogIt/actions/runs/42213981592): mandatory backend image Trivy failed, overall CI failed and CD was skipped. The discarded synthetic Semgrep fixture [46152779031](https://github.com/Edison3060/PLogIt/actions/runs/46152779031) also exited 1 and was never merged. The assessed workflow still requires all six successful jobs and `main` for CD. The positive isolated HTTP run at assessed SHA verified denied operations did not create engagement or attachment records. This session neither triggered main nor used production credentials.

## JR-235

Close regression gate with reviewed CI correction.

Builder Lead reviewed the workflow correction against the six required push jobs at `4d4f8b024dbce84786b8eb102e7774555cc060de`, the local absent-input fixture and the historical actual main failed-check denial. `git diff --check fcf8590 HEAD` passed. There are no runtime, persistence, authorization, evidence privacy or unversioned export changes. If needed, revert only the CI change on the phase branch and rerun mandatory validation before review. A passing build does not authorize deployment. Final-head CI, stacked phase and release approval remain required before promotion. DEC-2026-11-30-03 records reviewer scope.

## JR-236

Map live progress and historical planning references.

The mirrored `Project Info/HANDOFF.md` preserves July deployment and stack claims with a later rebaseline notice. `Project Info/08-junior-execution-roadmap/PROGRESS-TRACKER.md` is a template whose 12 rows still say NOT STARTED. On Phase 12 baseline `fcf8590639f57c947adf7b1e9bdae79aa1fab669` the canonical `STEP-REGISTER.md` contains all 240 original IDs and `STEP-LOG.md` and `SESSION-HANDOFF.md` own actual outcomes. The controller branch owns assignment. Phase 12 release state and rollback support are traceable to PR #37, the GitHub runs and `SESSION-22-EVIDENCE.md`. Builder Lead owns verification records. Maintainer and operator own phase and release decisions. Historic copies are preserved.

## JR-237

Specify and write final handoff acceptance.

Added `SESSION-24-RELEASE-HANDOFF.md` with branch/proposed PRs, tested evidence, deployment and rollback records, open decisions and an exact resume procedure. Verified GitHub status for PRs #20 through #37 and latest observed main push CI. The live step register distinguishes accepted JR evidence from phase and production approval. The handoff requires evidence from the deployment operator, app owners and Privacy before reconsidering blocked release. DEC-2026-11-30-04 records acceptance criteria.

## JR-238

Replay the written assignment in a fresh worktree.

From a detached fresh worktree of `b3b64c1c64d19ccc2d2f8a0b63337f1ebb1297f5`, ran `python3 docs/junior-execution/fixtures/session24_verify_handoff.py HandoffVerification.test_new_reader_resumes_first_unassessed_final_jr -v` under Python 3.12.14. The fresh reader found one ordered entry for each of 240 original JRs, resolved all linked local evidence paths, preserved earlier JR-223 review and matched JR-238 to the saved resume assignment. The additional interruption fixture retained an earlier review and found JR-238 IN PROGRESS before later unstarted steps. One test passed, exit 0. This simulates a new reader without using prior conversation.

## JR-239

Verify incomplete release evidence stays blocked.

From clean checkpoint `49ddf4522328fcd4b1e945aded7e54ab90a6598d`, ran `python3 docs/junior-execution/fixtures/session24_verify_handoff.py HandoffVerification.test_missing_release_evidence_remains_blocked -v`. The declared live evidence held release and the nine omission, false and unknown synthetic cases each returned BLOCKED. Supplying all fixture inputs yielded review eligibility only. Python reported one test passed, exit 0. `git diff --exit-code` confirmed no tracked mutation. The fixture tests the written release decision and never calls GitHub mutations, production or either application's database.

## JR-240

Close final JR and retain phase release holds.

Both written handoff fixtures passed (`python3 docs/junior-execution/fixtures/session24_verify_handoff.py -v`, Python 3.12.14, two tests, exit 0) against the preceding reviewed checkpoint `d8e512781633ce8e72716f3f0205cc912531ef85`. `git diff --check fcf8590 HEAD` passed and differences after the tested workflow SHA are evidence docs and the test fixture. Direct push CI 46481022211 validated `4d4f8b024dbce84786b8eb102e7774555cc060de`. PR CI 46481032609 passed all six jobs at merge SHA `6ef65c2a058928f008a0426e3f362a689a00b3b6`. Both skipped CD. Review of the full Phase 12 gate leaves JR-223/225/228/230 IN REVIEW because exact nullable fields, guarded JudgeIt HTTP and production privacy/issuer acceptance remain open. Phase 11 acceptance and authenticated production parity, rollback and release authorization also remain open. Builder Lead sign-off covers local scoped steps. Owner and deployment operator release sign-off are pending. PR #37 stays draft and unmerged. See the release handoff and DEC-2026-11-30-03/04 for rollback and next authorized action.
