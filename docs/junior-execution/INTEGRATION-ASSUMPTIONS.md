# PLogIt: provisional cross-application integration ledger

This is the persistent reconciliation backlog for **PLogIt → JudgeIt evidence export**. The owner authorizes implementation using reasoned provisional assumptions while other apps are unfinished. **No entries are confirmed until the real producer and consumer are tested together.** Provisional contracts are not approval to rewrite producer-owned semantics or break deployed behavior.

After every JR involving another app, append/update the relevant entry and reference its ID from `STEP-LOG.md` and `SESSION-HANDOFF.md`. Carry the unverified integration obligation into the final session readiness verdict. A synthetic passing fixture is real evidence for *local fixture behavior only*, never for external interoperability.

## Entry template

### INT-001 | PROVISIONAL | JR-XXX | Interface or behavior

- **Scope:** PLogIt → JudgeIt evidence export
- **Producer / consumer:** PLogIt existing canonical exporter → JudgeIt
- **Current ground truth:** Repo, file paths, commit SHAs and JSON examples actually inspected; state what is verified and what is inferred
- **Recommended assumption chosen:** Explain the interim behavior and why it is reasonable
- **Assumed contract:** Version, schema path, fields, identifiers, units, null/error behavior, UTC rules and ownership
- **Replaceable integration boundary:** Adapter/validator module and tests; never direct shared database writes
- **Fixture paths:** Synthetic producer/consumer input and expected output with reproducible commands
- **Actual local test outcome:** Command, environment, exit code, expected versus observed
- **Real producer/consumer verification:** PENDING until tested with real output; link evidence when eventually confirmed
- **Reconciliation task:** Specific future adaptation and owners, applicable JR IDs or GitHub issue
- **Status:** PROVISIONAL / CONFIRMED / SUPERSEDED, never implicitly upgraded
- **References:** STEP-LOG JR, decision ID, commit SHA and PR

## Existing provisional entries

### INT-001 | PROVISIONAL | JR-016 / JR-018 / JR-020 | PLogIt → JudgeIt file-only evidence handoff

- **Scope:** PLogIt canonical producer to unbuilt JudgeIt consumer, offline one-way file transfer only.
- **Producer / consumer:** Existing `ExportService.java` and `JsonReportStrategy.java`, authenticated leader-only `POST /api/engagements/{id}/export`, unversioned JSON. Consumer has NOT been verified.
- **Current ground truth:** `Edison3060/PLogIt@da9ebfa80d7ed9a0632af24284c95f90e49474b1`, filename-only attachments, state APPROVED (optional prior EXPORTED) and export audit/state mutation; source UUIDs from PLogIt.
- **Recommended assumption chosen:** Opt-in *separate* provisional consumer-side validation/adapter, not a producer schema migration, preserving source IDs and evidence limitations. Owner pre-authorized DEC-2026-11-06-04.
- **Assumed contract:** `contractVersion=plogit-judgeit-provisional/0.1`, `sourceApp=PLogIt`, operator-assigned `sourceNamespace`, `sourceEngagementId`, `sourceLogIds[]`, `payloadSha256`, `importKey`, `evidenceCompleteness=attachment-filenames-only-unverified`, original `payload`; UTC timestamps retained from source. Unknown versions, tampering, replay and duplicate/tenant mismatches require fail-closed receiver behavior in later real contract.
- **Replaceable boundary:** `tools/integrations/plogit_judgeit.py` and synthetic mock tests on separate feature branch `feat/plogit-provisional-handoff`, [PR #21](https://github.com/Edison3060/PLogIt/pull/21). No direct shared database, invented network receiver or credentials.
- **Fixture paths / command:** `tools/integrations/tests/test_plogit_judgeit.py` on PR #21; `python3 -m unittest discover -s tools/integrations/tests -p 'test_*.py' -v`. Files/fixtures are on separate PR, NOT Phase 01 branch; follow only after merger.
- **Actual local test outcome:** No local fixture execution in Session 02. GitHub Actions [42212049183](https://github.com/Edison3060/PLogIt/actions/runs/42212049183) completed SUCCESS with 12/12 synthetic bridge/mock tests; backend 125 and frontend 18 as separately logged.
- **Real producer/consumer verification:** **PENDING**. Current PLogIt exporter is source-inspected and separately covered by PLogIt backend tests. No JudgeIt receiver/schema, tenant authorization, real media hash or live cross-app E2E tested.
- **Reconciliation:** Future JR-101–120 and JR-221–240; compare actual JudgeIt import model, approve tenant identity, media/retention, schema and idempotency, then execute both positive and negative actual producer/consumer fixtures before CONFIRMED.
- **Status:** **PROVISIONAL**, never implicitly upgraded. No other-app test marked DONE.
- **References:** DEC-2026-11-06-04 and DEC-06..09, `STEP-LOG.md` JR-016/018/019/020, `SESSION-02-EVIDENCE.md`, feature PR #21.

## Session 02 detailed assumption notes

**Date:** 2026-11-06 UTC. **Status:** PROVISIONAL for downstream suite interfaces; never claim live integration. The binding implementation policy is [provisional suite contracts](../integrations/PROVISIONAL-SUITE-CONTRACTS.md) and DEC-2026-11-06-04. This file adds the session-specific audit required by the Builder Lead; it does not replace product specs.

| Boundary | Current proven contract | Provisional interface and fixtures | Real interoperability status | Replacement gate |
|---|---|---|---|---|
| PLogIt → JudgeIt | Leader-only POST `/api/engagements/{id}/export`; unversioned JSON, APPROVED and optional EXPORTED, filename-only attachment references, EXPORTED audit/state side effects | Separate opt-in JSON adapter `plogit-judgeit-provisional/0.1` on feature PR #21, with operator-provided namespace, immutable source log UUIDs, payload SHA-256 and source import key; 12 synthetic mock-consumer tests passed in run 42212049183 | **UNVERIFIED**: JudgeIt app not available for receiver/E2E testing. No real network transfer, user sync, evidence bytes or signed hash chain | Confirm real JudgeIt schema, auth/tenant consent, import size, replay and revisions, cross-app audit; test positive+negative real fixture E2E |
| JudgeIt → PatchIt | No PLogIt-produced ticket/finding contract | Hypothetical `remediation-tasks.json` fields maintained only as notes in PROVISIONAL-SUITE-CONTRACTS.md | **UNVERIFIED**, no app/consumer testing | Receiver implementation and explicit contract approval |
| PatchIt → GaugeIt | No PLogIt metrics or posture format | Hypothetical `posture-metrics.json` versioned file, downstream-only | **UNVERIFIED**, no app/consumer testing | Receiver implementation and explicit contract approval |

## Working rules

- No alteration of PLogIt producer JSON, role checks, CSRF, state machine, log versions, audit, export inclusion or filename-only semantics without a later scoped approval and tests.
- No invented cross-installation tenancy, shared secrets, API token transport, network endpoint, or claims that an attachment filename proves bytes or hash.
- Keep mock fixture success distinct from real JudgeIt import verification; failed/not-run integration remains pending.
- The prototype feature branch and PR #21 are open, not merged; avoid folding that work into the Phase 01 source-baseline checkpoint without its own acceptance.
- Recheck decisions in JR-017–020 and later actual integration JRs. Production merges/deployments are independently gated.

## Session 02 completion check (2026-11-06)
- JR-018 synthetic register 7/7 PASS and JR-019 unsupported-claim rejection 6/6 PASS. These tests validate **classification**, not remote interoperability or evidence integrity.
- PLogIt → JudgeIt real receiver, tenant authorization and evidence transfer **PENDING**. The optional versioned wrapper remains separate in PR #21; its 12 mock tests do not close the live-integration gate.
- DEC-06..09 real log-inclusion, media, identity, privacy questions remain owner-reserved; DEC-11 production-safe merge approval remains PENDING. No real integration marked DONE.

### INT-001 | PROVISIONAL | Session 11 producer/reader comparison

- PLogIt Phase 06 tests the existing unversioned local file contract with canonical serializer fixture at `backend/src/test/resources/exports/legacy-evidence.json`. The fixture uses deterministic synthetic values. Engagement ID is numeric and local, log IDs are UUIDs, event instants are UTC strings, and dates are date strings. Nullable fields include scope targets and tags. Media remains filename-only. Scope, issuer and tenant identity are consumer context.
- The actual JudgeIt Phase 06 Java parser (blob `994df722a4d0da16d2676fbc606ff6d1eaa892a1`) rejects genuine serializer bytes with `INVALID_TARGETS` and a targets-only diagnostic variant with `INVALID_TAGS`. The privately staged array-valued variant preserves the original source UUID and filename caveat. See [JR-109](SESSION-11-EVIDENCE.md#jr-109).
- The existing standalone PLogIt bridge remains replaceable and separate in PR #21. Its `plogit-judgeit-provisional/0.1` envelope accepts the source bytes and preserves the payload with the unverified attachment marker. It is file-only. It confers no application permissions.
- Reconcile nullable optional collections in the JudgeIt reader and schema without rewriting PLogIt exports or raw evidence. Then rerun actual producer/authorized consumer positive and negative cases for tenant scope, persistence, audit and replay. Product owners still own privacy, media, identity and compatibility decisions. JudgeIt is read-only for this session.

### INT-001 | PROVISIONAL | Session 12 completeness and compatibility

The exact unversioned PLogIt synthetic artifact continues to fail with INVALID_TARGETS. A diagnostic copy with array-valued scope targets and tags preserves source UUID, counts and the missing-media flag. A modified filename stays a reference. The parser denies a per-log hash claim, unsupported producer version and repeated source UUID in a single file. The opt-in PR #21 file wrapper still passes its fixture checks and does not stand in for JudgeIt. See [Session 12 evidence](SESSION-12-EVIDENCE.md) and DEC-2026-11-24-05. Confirm the exact producer file through the authorized consumer after a JudgeIt-owned nullable-list rule and retain original provenance. Approval of any future versioned envelope, media packaging, namespace and idempotency policy remains open.

Session 12 direct PostgreSQL verification closed the scoped diagnostic replay and denial checks. The exact source file still fails before persistence and a compatible diagnostic copy does not resolve the actual contract. Maintain INT-001 provisional and DEC-2026-11-24-05 pending. See [reconciliation](SESSION-12-EVIDENCE.md#reconciliation).


### INT-001 | PROVISIONAL | Session 13 attachment boundary\n\nThe attachment file reader and HTTP size error are internal to PLogIt. The unversioned export still emits original attachment filenames, and attachment bytes remain local to PLogIt. The existing JudgeIt nullable-list mismatch and versioning decisions remain open. Future stricter upload filename rules must account for legacy consumers and preserved evidence metadata. [Session 13 evidence](SESSION-13-EVIDENCE.md#jr-130).


### INT-001 | PROVISIONAL | Session 14 PDF and disclosure boundary

PDF is a local auditor evidence pack and does not establish JudgeIt compatibility. Keep legacy producer JSON, offline file transfer and the receiver nullable-list debt as recorded in Session 12. Transfer consent, redaction, backup and retention still require the relevant owners' policy. [Session 14 evidence](SESSION-14-EVIDENCE.md#jr-137).


### INT-001 | PROVISIONAL | Session 16 export presentation

The browser exercised existing local PDF, CSV and unversioned JSON export on synthetic records. JSON disclosure now explains raw Markdown and attachment filenames. The browser did not transfer files to JudgeIt. The exact producer nullable-list mismatch and authorized consumer reconciliation remain open. See [Session 16 evidence](SESSION-16-EVIDENCE.md#jr-160).


### INT-001 | PROVISIONAL | Session 19 dependency verification

The Boot candidate ran the existing synthetic unversioned JSON fixture and export authorization tests, and the Node candidate retained the same frontend lockfile. These regressions preserve the local producer evidence. Exact legacy nullable targets and tags still require authorized JudgeIt consumer reconciliation. No new one-way format was introduced. [Session 19](SESSION-19-EVIDENCE.md#jr-183).


### INT-001 | PROVISIONAL | Session 23 exact serializer replay

PLogIt phase baseline `d6fa5fcf9339fa34326af66ef9ea2c79d332a75e` and JudgeIt `3017ee22db2e53ceadbc64c96f9dee4e5a284897` were used. Array-valued target/tag inputs imported unchanged through the scoped consumer on disposable PostgreSQL. Nullable alternatives still reject without writes. This is conditional local interoperability. Retain legacy bytes and decide the JudgeIt compatibility rule, issuer binding, privacy and media policy before release. [JR-223](STEP-LOG.md#session-23-jr-223).

### Session 24 closeout | INT-001 remains PROVISIONAL

PLogIt regression verified the unchanged legacy producer with all 18 export tests in [exact branch CI](https://github.com/Edison3060/PLogIt/actions/runs/46481022211). Session 23 remains the evidence source for exact array-valued bytes and scoped JudgeIt direct-controller replay. JR-223/225/228/230 remain IN REVIEW. No new protected consumer HTTP or nullable acceptance was demonstrated in Session 24. JudgeIt and Privacy must reconcile nullable arrays, approved issuer and engagement binding, conflict visibility and raw evidence handling. DEC-2026-11-30-01/02 and [Session 23 evidence](SESSION-23-EVIDENCE.md) remain applicable.

### Production readiness update (2026-12-05) | INT-001

- `JsonReportStrategy` now normalizes unset `inScopeTargets`, `tags`, `members`, and `images` (`attachmentFilenames`) to empty JSON arrays (`[]`) instead of `null` (commit `adaaa26`), eliminating the producer-side `INVALID_TARGETS` / `INVALID_TAGS` mismatch with JudgeIt while keeping the unversioned legacy evidence contract intact.
- Automated regression coverage added in `ExportIntegrationTest.jsonExportGuaranteesJudgeItCompatibleArrayFieldsAndIds()`.
- `INT-001` remains **PROVISIONAL** until live end-to-end verification against the productionized JudgeIt HTTP importer (handling dotted/underscored filenames, `application/json`, and `APPROVED`→`EXPORTED` re-exports) completes.
