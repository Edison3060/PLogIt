# PLogIt release review handoff

**Resume assignment** COMPLETE

The [controller](https://github.com/Edison3060/PLogIt/blob/control/session-state/docs/junior-execution/SESSION-CONTROL.md) selects the numbered session. The [step register](STEP-REGISTER.md) records every original JR, and the [step log](STEP-LOG.md) gives its checkpoint and evidence. Use the latest GitHub branch head for `work/plogit-phase-12`. Its draft [PR #37](https://github.com/Edison3060/PLogIt/pull/37) stacks on unmerged [PR #36](https://github.com/Edison3060/PLogIt/pull/36). [Session 24 evidence](SESSION-24-EVIDENCE.md) records the tested revision and limitations.

## Written resume procedure

1. Read the controller and check the run claim before writing. Check the actual branch and compare the register with the newest Session 24 entry in the step log.
2. While Session 24 is active, resume its first `NOT STARTED` or `IN PROGRESS` JR. For each `IN REVIEW` or `BLOCKED` JR, follow its evidence link before marking anything accepted.
3. If the controller is COMPLETE, no numbered assignment remains. Keep release acceptance open and take new work only under separate authorization. For Phase 12, the first integration review is [JR-223](SESSION-23-EVIDENCE.md#jr-223) and the final provenance review is JR-230.

## Assessed roadmap work

JR-231–JR-240 are DONE for their scoped regression and handoff acceptance. The full register contains 200 DONE and 40 IN REVIEW. The phase's JR-221/222/224/226/227/229 are DONE and JR-223/225/228/230 remain IN REVIEW. The release and phase merge remain blocked.

Push [CI 46481022211](https://github.com/Edison3060/PLogIt/actions/runs/46481022211) checked out `4d4f8b024dbce84786b8eb102e7774555cc060de` and passed all six validation jobs. Draft [PR CI 46481032609](https://github.com/Edison3060/PLogIt/actions/runs/46481032609) validated merge checkout `6ef65c2a058928f008a0426e3f362a689a00b3b6`. Both skipped CD. Final branch CI is tracked on PR #37. [Validation and local replay](SESSION-24-EVIDENCE.md).

## Outstanding proposed PRs

Phase drafts are [#22](https://github.com/Edison3060/PLogIt/pull/22) through [#30](https://github.com/Edison3060/PLogIt/pull/30), [#33](https://github.com/Edison3060/PLogIt/pull/33), [#36](https://github.com/Edison3060/PLogIt/pull/36) and [#37](https://github.com/Edison3060/PLogIt/pull/37). Side proposals are [#20](https://github.com/Edison3060/PLogIt/pull/20) for APT, [#21](https://github.com/Edison3060/PLogIt/pull/21) for the provisional adapter, [#31](https://github.com/Edison3060/PLogIt/pull/31) for Spring Boot, [#32](https://github.com/Edison3060/PLogIt/pull/32) for Node and [#35](https://github.com/Edison3060/PLogIt/pull/35) for offline artifact identity. The [deliberate failure fixture #34](https://github.com/Edison3060/PLogIt/pull/34) is closed and unmerged. Keep phase ancestry until each preceding review is accepted.

## Release evidence still required

| Evidence key | Status | Evidence and owner |
|---|---|---|
| `production_proof` | BLOCKED | The deployment operator must supply authenticated host, exact source and running image identity, trusted HTTPS and a signed rollback record. No Session 24 deployment was performed. The most recent main push workflow inspected, [42213981592](https://github.com/Edison3060/PLogIt/actions/runs/42213981592), failed mandatory Trivy and skipped CD. |
| `contract_approval` | BLOCKED | PLogIt, JudgeIt and Privacy must approve any contract change, authorized issuer/engagement binding, conflict visibility and evidence handling. Keep the current unversioned file contract in use. See [DEC-2026-11-30-01/02](DECISIONS.md) and [INT-001](INTEGRATION-ASSUMPTIONS.md). |
| `judgeit_tests` | BLOCKED | JudgeIt owner must run protected HTTP end to end with exact array-valued and nullable producer files, approved trusted scope, reconstruction of provenance and denial without cross-tenant writes. The isolated Session 23 controller and database checked array-valued bytes and identity, while nullable targets and tags were rejected. [Session 23 evidence](SESSION-23-EVIDENCE.md). |

Each missing item holds release. When all three are supplied, recheck the exact proposed revision, required CI, reviewer sign-off and prior phase acceptance. Production proofs and approvals remain with the owner and operator.

## Rollback

The CI-only change has a Git revert path. Revert its checkpoint on the phase branch and rerun all required CI if the change must be removed. [Session 22 recovery evidence](SESSION-22-EVIDENCE.md) and the [recovery runbook](../operations/recovery.md) cover isolated paired PostgreSQL and attachment restoration. Production rollback requires the operator-approved immutable prior artifacts, paired checkpoints and checksums, migration compatibility and written authorization in DEC-2026-11-29-04. Those inputs are pending.
