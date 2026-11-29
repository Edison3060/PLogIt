# Session 22 | release parity and rollback verification

## JR-211

**Inventory deployment and health evidence | IN REVIEW**

- Source reviewed at `39e5f8db419e88294017f62422e99076d4ad0d2e`: `.github/workflows/ci.yml` deploy job, `README.md` Production HTTPS, `scripts/verify-https.sh`, `HealthController.java`, and `Dockerfile` healthchecks. Candidate CD checks out the target SHA over pinned SSH and runs Compose with `--build`. It does not attest running backend/frontend IDs against scanned images. The HTTPS verifier exercises health, headers, security cookies, SPA fallback and redirect. Health returns application, liveness and observation timestamp, with no revision or dependency readiness.
- Read job metadata via GitHub Actions for [main run 42213981592](https://github.com/Edison3060/PLogIt/actions/runs/42213981592) and [Phase 11 run 46213968612](https://github.com/Edison3060/PLogIt/actions/runs/46213968612). The latest listed main CI uses `0fce5181a2265af5b37a8621d0156eb2eace21f8`. Its backend image scan failed and CD was skipped. Phase CI passed its validation jobs and skipped CD. No deployment log from those runs establishes a current release.
- Expected authenticated operator inventory: verified production hostname, deployed release and running image IDs, with an HTTPS observation. Actual: repository hostname is an example and no approved endpoint, host-console report or image record is attached. No production probe or server mutation. Maintainer/deployment operator owns source lineage and endpoint attribution. Continue with acceptance criteria.

## JR-212

**Specify source parity and live acceptance | DONE**

Read `ci.yml`, `scripts/verify-https.sh` and `HealthController.java` against the original phase invariant. CI status is based on the target SHA and required job outcomes. Deployment status is based on the authorized run and host identity. Reachability is based on the approved hostname and a verified TLS connection. Live verification additionally requires immutable artifact lineage, service-specific running IDs, fresh health and authorized login/read evidence. Observed: these are split across source and existing scripts, and the repository has no accepted production reconciliation record. This specification authorizes a fixture only. Continue with isolated positives.

## JR-213

**Exercise isolated HTTPS revision and login parity | IN REVIEW**

Run `python3 docs/junior-execution/fixtures/session22_parity.py` after the Compose smoke in CI. It verifies checkout against the Actions event SHA, expected locally built and running image IDs for both services, a one-minute health window, a locally trusted hostname-valid TLS certificate and CSRF login plus protected reads with the seeded user. The TLS gateway is a test harness. The existing Caddy test is separate. Expected 200/UP and the seeded principal. Local `python3 -m py_compile` and `git diff --check` passed; Docker daemon unavailable locally. Exact run must be reconciled.

## JR-214

**Reject wrong revision unhealthy and stale HTTPS | IN REVIEW**

Local `python3 -B` with `runpy.run_path` on `session22_parity.py`, followed by one fresh response and four direct calls, exited 0. A stale SHA and swapped image IDs failed revision parity, HTTP 503 failed availability and an old health timestamp failed freshness. Initial import with the hyphenated path as a package failed before exercising assertions, corrected by `runpy`. CI exercises the failures across TLS where applicable, including an untrusted issuer and the wrong SAN target. Final health, session and original IDs must match. CI results pending. No production calls. Continue to parity closeout.

## JR-215

**Close release parity with live attribution pending | IN REVIEW**

The agreed four statuses are independent under DEC-2026-11-29-03. Historical main CI failed and its CD job was skipped. The prior Phase 11 validation passed with CD skipped. Local rule tests covered positive/negative classification and the executable fixture requires current CI. No operator-provided production identity, hostname observation, deployment record or backend/frontend running-image attestation. Builder Lead fixture review is complete. Deployment operator and owner sign-off absent. Keep draft #36 stacked on #33. Continue independently to recovery.

## JR-216

**Inventory rollback and paired recovery ownership | IN REVIEW**

Reviewed `docs/operations/recovery.md`, `scripts/ci-recovery-drill.sh`, `docker-compose.yml`, `README.md` container/CD notes and DEC-2026-11-27-03 and DEC-2026-11-28-05 at starting SHA `39e5f8db419e88294017f62422e99076d4ad0d2e`. The prior green [Phase 11 CI](https://github.com/Edison3060/PLogIt/actions/runs/46213968612) ran a complete synthetic DB/media checkpoint with SQL, byte comparison, runtime restart and failure checks. It did not identify an authorized production rollback target or restore an earlier application artifact. Expected authenticated owner/deployment operator inventory: retained previous source and immutable image refs, paired valid checkpoints, verified migration compatibility, operator authorization and rehearsed runbook. No usable production inventory attached. Continue with acceptance specification.

## JR-217

**Specify paired recovery and rollback acceptance | DONE**

Compared the workflow and recovery runbook to the promotion invariant. Expected: exact prior release identity, paired checkpoints, restoration record, compatibility assessment, rollback rehearsal and named operator approval. Actual: the runbook and CI drill cover pairing and read-back, and the production deploy workflow rebuilds. No prior production artifacts or operator sign-off were furnished. Approved scope is a rehearsal against disposable restored data. Continue with that rehearsal.

## JR-218

**Rehearse retained fixture images on restored database and media | IN REVIEW**

Run `bash scripts/ci-recovery-drill.sh` from the guarded Compose job. The new `session22_rollback.sh` derives two prior fixture image IDs from current payloads using a fixture-only label and starts those images alongside the original deployment on isolated ports, against the restored database and a fresh attachment volume. Required evidence: retained IDs actually running, health and SPA 200, CSRF login and authenticated attachment bytes matching the source, with the restored manifest unchanged. `bash -n` and `git diff --check` passed locally; that does not execute Docker. This is a fallback rehearsal with the same payload, with real old-release compatibility and operator production approval pending. Continue with preflight denial.

## JR-219

**Reject missing changed and incompatible rollback inputs | IN REVIEW**

Executed `bash -eu`, sourced only `require_recovery_checkpoint` from `session22_rollback.sh` and exercised the real preflight on scratch files. Valid/repaired archives passed. Missing media, changed media, destructive migration and unknown compatibility returned the expected refusal. `bash -n` passed on both scripts and `git diff --check` passed. Full drill additionally verifies CI candidate container IDs/status and intact backups before creating the restored deployment, with restored SQL equality afterward. No real destructive migration executed. Phase 11 still requires the CI and production records.

## JR-220

**Record Phase 11 release and rollback gate | IN REVIEW**

Reviewed JR-201 through JR-220 and DEC-2026-11-29-01 through -04. The phase exit requires authenticated production host identity and observable behavior, an independently proven prior production artifact and rehearsed rollback, operator sign-off and mandatory green CI. Prior evidence covers isolated SSH/Caddy and paired data. Session 22 local rule tests cover fresh/mismatched/stale HTTP inputs and checksum/compatibility rejection. The first local scratch command failed because /tmp was unavailable in this runtime. Rerunning with mktemp inside the workspace exited 0 and passed all six checksum/compatibility cases. The new Compose and retained-image runtime results need reconciliation on the exact Session 22 checkpoint. Keep production and merge on hold. Continue independently to Phase 12 only after persisting and reviewing all ten assessments.

## JR-220

**Wait for disposable rollback services before probing | IN REVIEW**

On `91f9b97ba5cf3311645b2c7c8e53a4471980e65b`, [push CI 46271367851](https://github.com/Edison3060/PLogIt/actions/runs/46271367851) and [PR CI 46271373720](https://github.com/Edison3060/PLogIt/actions/runs/46271373720) verified revision/image parity, TLS, real login and protected reads, plus all six parity denials. Both restored and then denied missing/changed media and destructive/unknown classification. Both started the derived images before the first read failed with curl exit 56 (connection reset), which the original refusal-only retry missed. Failed runs are retained. Add bounded retry-all-errors to idempotent startup reads only. No retries on login or attachment reads. `bash -n` and `git diff --check` passed. Re-run full exact-candidate CI.

## Session 22 closeout

**READY WITH PROVISIONAL INTEGRATION** for a separately started Session 23 only. Phase 11 release acceptance stays open.

- **DONE** JR-212, JR-213, JR-214, JR-217, JR-219. **IN REVIEW** JR-211, JR-215, JR-216, JR-218, JR-220. All ten have JR-numbered checkpoints on `work/plogit-phase-11` and this evidence reconciliation. See the [branch history](https://github.com/Edison3060/PLogIt/commits/work/plogit-phase-11).
- [Branch CI 46271708197](https://github.com/Edison3060/PLogIt/actions/runs/46271708197) and [stacked PR CI 46271713287](https://github.com/Edison3060/PLogIt/actions/runs/46271713287) on branch head `66b70e6b1070777c05dfe5408f5459222be333e9` and corresponding stacked test merge `2f07d9f98c9f24d5bccc05dca90837cffbd2480a`. `mvn -B clean verify` passed 170 tests with Java 21 and PostgreSQL 16.16. Node 22.23.4 install/lint/build and Vitest passed 25 tests. Compose, production proxy validation, Semgrep, and Trivy filesystem and both images passed. CD skipped. npm install still reported 18 advisories (7 high and 11 moderate) on the inherited lock under DEC-2026-11-28-03. This closeout changes tracking only and generates its own CI run.
- `python3 docs/junior-execution/fixtures/session22_parity.py` verified the actual Compose checkout, image IDs, synthetic TLS trust and hostname, direct health and authenticated reads. Wrong revision, swapped image IDs, HTTP 503, stale health, wrong issuer and wrong hostname failed explicitly. A repeat read and unchanged IDs verified preservation. Local real HTTPS used a stand-in upstream and image metadata. CI exercised the proper PLogIt backend and images.
- `bash scripts/ci-recovery-drill.sh` verified a paired PostgreSQL dump and byte archive, SQL manifest equality, audit and version history, authenticated restored media and fallback UI. The runner used two retained fixture images derived from the current application payload with separate identities. Missing and changed media, destructive and unknown migration classifications failed before fallback. Existing database/writer fault probes still passed. Initial [branch CI 46271367851](https://github.com/Edison3060/PLogIt/actions/runs/46271367851) and [PR CI 46271373720](https://github.com/Edison3060/PLogIt/actions/runs/46271373720) encountered curl exit 56 on initial startup. A local socket test reproduced reset then HTTP 200 with bounded retries, followed by the successful CI retry.
- Phase 11 remains gated by prior JR-201/205/206/210 and this session's production-only evidence and approvals. Obtain authenticated production host and topology, approved HTTPS and current deployment/scan lineage, known-good predecessor artifacts and operator-approved paired recovery, migration compatibility, retention/access and release authorization under DEC-2026-11-29-01 through 04 and the carried release decisions. The existing `INT-001` JudgeIt legacy compatibility debt continues. No new suite contract.
- [Draft PR #36](https://github.com/Edison3060/PLogIt/pull/36) stays stacked on unmerged [#33](https://github.com/Edison3060/PLogIt/pull/33). No promotion or deployment. The next independent session is JR-221–JR-230 on `work/plogit-phase-12`, to be stacked on this assessed Phase 11 branch. Stop at JR-220.
