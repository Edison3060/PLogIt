# PLogIt: owner decisions and engineering decision log

The RES `Suite - To Be Scoped.md` and Planning Questions contain **open** decisions. Do not treat a recommendation as owner approval. Use this log to record new questions and approved answers, linked to the exact JR IDs.

## Owner-question template

### DEC-YYYY-NN | PENDING | JR-XXX | Short title
- **Question needing owner approval:**
- **RECOMMENDED ANSWER:** Specific preferred option.
- **Why recommended:** Technical/product evidence; identify verified facts versus inference.
- **Alternatives / trade-offs:**
- **Blocked JR IDs:** Exact dependencies. Continue unaffected JRs.
- **Owner response / timestamp:** Pending until explicit answer.
- **Commit/issue reference:**

## Engineering decisions (within approved scope)

Write an append-only dated entry: what was selected, why, rejected alternatives, tests/impact and commit. Routine engineering decisions may be made by the Lead; product/tenant/privacy/contract/deployment decisions require the owner.

_No execution-session decisions have been recorded._

### DEC-2026-11-06-01 | ENGINEERING CONFIRMED | JR-002 | Canonical PLogIt source identity
- **Date / observed:** 2026-11-06 UTC. Main `Edison3060/PLogIt@852cfbaa6682de8e99895a63c09515ea659e4b94`; original last-reviewed `28aa1561cb59637e954a08caf2a2ed068178a9fb`; archived RES `596f8a1ad0997f2cdacfcc859107f3b642e2e545`. 185/185 application blobs match archive; six subsequent changes only planning/docs.
- **Expected / target / responsible owner:** Canonical standalone main remains the only editable implementation (Edison3060 owner; Builder Lead reviewer); RES nested PLogIt source is reference-only. No runtime request/data wire-format changes. Existing authentication, review state, audit, JSON semantics retained.
- **Approval status:** Already required by repo AGENTS.md and planning/README.md; this entry confirms, not a new owner-level product approval. Any future divergence or migration requires explicit focused approval and tests.
- **Alternatives rejected:** Development directly in nested RES snapshot creates competing code ownership and loses provenance. Code reconstruction from copied snapshot is unnecessary and prohibited. Commit tracked in JR-002 branch history.

### DEC-2026-11-06-02 | ENGINEERING CONFIRMED | JR-007 | Preserve capture-vs-judgment boundary
- **Date / observed:** 2026-11-06 UTC, canonical source `Edison3060/PLogIt@852cfbaa6682de8e99895a63c09515ea659e4b94`. `LogEntry` has activity/review fields, no severity/CVSS/CVE/ticket properties. `EngagementController` delegates POST `/api/engagements/{id}/export` to `ExportService` with leader check.
- **Actual vs expected / target:** PLogIt creates logs and leader-controlled export; JudgeIt creates auditor findings and CVSS; PatchIt owns remediation tickets; GaugeIt owns metrics. Producer JSON remains unversioned, approved-only by default, optionally EXPORTED and attachment filenames only. Existing shape is accepted baseline, not a promised self-contained downstream contract.
- **Responsible owner / approvals:** Product boundary is already locked in PLogIt - Product Spec.md and Suite - Master Spec.md. Edison3060 owns any scope change; Builder Lead only confirms current behavior. **No approval** to add PLogIt scoring, ticket workflows or alter producer JSON.
- **Alternatives rejected:** Putting findings/CVSS/tickets into PLogIt duplicates downstream responsibilities and silently changes its data model. Introducing a versioned envelope during source baseline would break legacy consumers without an approved compatibility strategy. Pending future product changes remain separate owner decisions; none are requested for no-change verification.

### DEC-2026-11-06-03 | PENDING OWNER APPROVAL | Phase 01 gate / JR-191–JR-195, JR-231–JR-235 | Remediate inherited backend image CVE
- **Observed 2026-11-06:** GitHub Actions run https://github.com/Edison3060/PLogIt/actions/runs/42206996982 (`ec8f789a95b7d48f17b478b1cb518f91a7bad126`) passed Maven 125 tests, frontend 18, Semgrep and proxy checks; overall FAILED on Trivy backend runtime-image scan exit 1. Ubuntu 26.04 `apt` and `libapt-pkg7.0` version `3.2.0` flagged HIGH CVE-2026-109518; Ubuntu-fixed `3.2.1ubuntu0.1`.
- **Question requiring owner approval:** Permit a focused **separate security hotfix** or explicitly schedule remediation as the first authorized Phase 01B correction before any phase PR/merge? No source/package/image change was made under Session 01A's source-freeze scope.
- **RECOMMENDED ANSWER:** Authorize a narrowly scoped Docker runtime base refresh (retain an independently verified immutable digest), rebuild both images, re-run full tests plus Trivy image scans, review exact CVE results and avoid production deployment until separate approval. Prefer upstream patched image over disabling security checks.
- **Why:** The scan's pinned Ubuntu 26.04 base contains a fixable high-severity APT vulnerability. Ubuntu security notice https://ubuntu.com/security/notices/USN-8996-1 (2026-11-04, accessed 2026-11-06) confirms corrected version `3.2.1ubuntu0.1`; Ubuntu CVE page https://ubuntu.com/security/CVE-2026-109518 explains threat model. The image change has compatibility/supply-chain implications; use digest pin and CI before acceptance. The scan is genuine failed-test evidence; sources support fix but do not prove a patched image passes.
- **Alternatives / trade-offs:** Defer until planned JR-191–JR-195 image/workflow hardening (retains red CI and security risk); suppress/ignore vulnerability or loosen Trivy threshold (rejected as hiding a known fixable HIGH finding); apply a targeted APT package update during image build (possible after validation, but increases Dockerfile maintenance and mutable package behavior).
- **Affected JR IDs:** No Session 01 source/product scope JR is blocked from source-level acceptance; Phase 01 PR gate in Session 02 is blocked until CI passes; future JR-191–JR-195 and JR-231–JR-235 must reconcile the remediation and evidence. Product role boundary JR-010 is DONE for its own acceptance, not a CI sign-off or merge clearance.
- **Owner response / timestamp:** Pending. No credentials or production operations authorized.
- **Commit / issue reference:** `work/plogit-phase-01`, JR-010 closeout checkpoint; no hotfix PR yet.

### 2026-11-06T11:18:58.582Z | DEC-2026-11-06-03 | OWNER APPROVED HOTFIX IMPLEMENTATION; PRODUCTION RELEASE NOT AUTHORIZED
- **Approval:** Owner follow-up “Do what you recommend...” authorizes the recommended focused CVE correction; it does NOT authorize deployment to production or crossing the explicit Session 01 boundary. The original PENDING entry above is preserved as history.
- **Implementation:** `fix/ubuntu-apt-cve-2026-109518`, commit `5c5657aa0997a53a6926ebd03375f06d776f9bc1`, [PR #20](https://github.com/Edison3060/PLogIt/pull/20). Updated only `backend/Dockerfile`. Retained digest-pinned Temurin JRE 21 and installed Ubuntu 26.04 APT 3.2.1ubuntu0.1 with `Acquire::Retries=0` and fail-closed `dpkg --compare-versions` checks. No unverified digest or scanner bypass.
- **Actual verification:** [CI run 42208728367](https://github.com/Edison3060/PLogIt/actions/runs/42208728367) **SUCCESS**: backend 125 tests, frontend 18 tests, Semgrep, proxy, Trivy filesystem and BOTH image blocking scans, image healthchecks. Trivy CVE no longer blocks rebuilt backend.
- **Remaining owner-reserved release decision:** **Keep PR #20 open/unmerged**. CI `.github/workflows/ci.yml` attempts production deployment on green pushes to `main`; a PR merge may trigger deployment. Approve a safe release/merge path separately before merge. No Session 02 work started; JR-191–JR-195 remain not yet executed under their own numbered session.
- **Sources / date:** Ubuntu https://ubuntu.com/security/notices/USN-8996-1 and https://ubuntu.com/blog/apt-vulnerability-fixes-available (2026-11-04; checked 2026-11-06); actual CI result above. These are research and real test evidence, respectively.

### 2026-11-06 | DEC-2026-11-06-04 | OWNER AUTHORIZED PROVISIONAL EXTERNAL-APP ASSUMPTIONS
- **Owner directive (2026-11-06):** “For anything that is block due to other Applications, just do it assuming what you think and how you think that application works and connect to your application. I will merge the features together later. I don't want anything to be blocked right now.”
- **Interpretation / scope:** Approves autonomous **reversible working assumptions** at PLogIt's external JudgeIt/PatchIt/GaugeIt boundaries, mocked consumers, producer contract fixtures and opt-in local JSON adapter(s). Do not BLOCK an otherwise executable JR solely because the downstream app is unbuilt or the final cross-app contract is unsettled. Execute and test the current app against provisional, documented consumer fixtures. Reconcile mappings on later integration/merge.
- **Non-negotiable safety / boundaries:** This is NOT authorization to invent functioning remote services, access another repository, deploy, send sensitive evidence or credentials to hypothetical endpoints, disable auth/privacy controls, or silently change PLogIt's approved logs/export logic. PLogIt remains activity/evidence capture; JudgeIt owns findings/CVSS; PatchIt remediation; GaugeIt metrics. Legacy leader-only export, APPROVED/optional EXPORTED and filename-only JSON remain unchanged unless a future separately scoped producer contract change is approved. External tenant association, evidence bytes, final schemas, identity mapping and status callbacks are not yet verified; keep them explicitly PROVISIONAL, no falsely green real E2E integration claims.
- **Recommended engineering pattern:** Existing one-way file JSON handoff first, versioned *adapter outside the legacy exporter*, explicit source namespace for provenance, stable unchanged source UUIDs, fail-closed shape validation, synthetic positive/negative fixtures, idempotency notes and no network calls. Treat other downstream handoff proposals as illustrative until their apps actually exist; a future team can replace the adapter and adjust contracts without rewriting PLogIt.
- **Approval limitations:** This is a standing working-assumption decision, not the `SESSION_NUMBER: 02` authorization for JR-011–020 or a production deployment/merge release authorization. Keep Session 01 status CLOSED; do not alter JR rows or advance sessions implicitly. This update only removes *other-app readiness* as a reason to mark upcoming dependent JRs BLOCKED, provided other JR prerequisites and security checks are genuinely satisfied.
- **Tracking and reference:** `docs/integrations/PROVISIONAL-SUITE-CONTRACTS.md`; a separately scoped opt-in bridge proof is developed on `feat/plogit-provisional-handoff`. External apps are NOT modified.

### 2026-11-06 | DEC-2026-11-06-04 | PROVISIONAL ADAPTER VERIFIED; DEVELOPER BRANCHES NOT RELEASED
- **Actual implementation / branches:** `feat/plogit-provisional-handoff` in [PR #21](https://github.com/Edison3060/PLogIt/pull/21) targets `work/plogit-phase-01` (not main). File-only `tools/integrations/plogit_judgeit.py` wraps the unchanged PLogIt JSON under a provisional envelope and preserves UUID/source namespace; no HTTP, no guessed credentials, no live downstream app, no evidence bytes. Minimal current PLogIt code untouched.
- **Verification:** [GitHub Actions run 42212049183](https://github.com/Edison3060/PLogIt/actions/runs/42212049183) at `ce4ab70c449b8e98b3b66b262769a508be8231c9` **COMPLETED SUCCESS**: all six validation jobs passed; bridge 12/12 tests (synthetic source fixture and simulated receiver, including duplicates, replay, tamper rejection and namespace isolation); backend Maven 125/125, frontend 18/18, Semgrep, proxy, Trivy filesystem + both blocking images, builds and healthchecks all pass. CD skipped. This is *not* real JudgeIt import integration; real downstream contract remains provisional and needs separate future E2E tests.
- **Security correction in development, release gate unchanged:** The previously tested exact Dockerfile fix (from [PR #20](https://github.com/Edison3060/PLogIt/pull/20), pinned Temurin 21 and Ubuntu APT 3.2.1ubuntu0.1) was also carried onto `work/plogit-phase-01` at `ff49cf0d359f4a226e08e6a6b9d16cab77fc5029` and onto feature branch, with a no-force reconciliation merge. PR #21 now changes only four integration-related files. Main remains unchanged and PR #20 remains OPEN awaiting separately authorized safe merge/release path.
- **Approval scope:** Owner will merge features together later. PR #21 remains OPEN, not merged. No Session 02 JR steps begun or marked DONE, no production deployment authorized. Future JR work involving other apps may use these provisional assumptions without claiming nonexistent live interoperability.

### DEC-2026-11-06-05 | ENGINEERING CONFIRMED | JR-012 | Source-grounded API/UI inventory
- **Date:** 2026-11-06 UTC. Branch reviewed at `da9ebfa80d7ed9a0632af24284c95f90e49474b1`. **Decision:** Inventory shipped surfaces only: 10 React leaf routes, six controllers with 24 HTTP mapping annotations, current DTOs and mapped regression test owners. July plan features do not become implementation evidence. No product/schema/auth change authorized by this decision.
- **Actual vs expected:** `App.tsx` and six `web/*Controller.java` files agree with `frontend/src/lib/{auth,engagements,logs}.ts` and Phase 01 roadmap. No new endpoints, CVSS/tickets, self-contained attachment claim or live cross-app integration. Some UI routes have no explicit browser E2E test, therefore journey proof remains unverified.
- **Reviewer / alternatives:** Builder Lead, source and CI review; rejected rebuilding routes merely to make old status prose true. Owner required for any new product behavior. Evidence: `SESSION-02-EVIDENCE.md` JR-011–015 and GitHub Actions run 42212527183.

### DEC-2026-11-06-06 | PENDING OWNER PRODUCT DECISION | JR-017 | Export log inclusion for downstream
- **Question:** Should future evidence handoff include states other than APPROVED/default and optional EXPORTED?
- **RECOMMENDED ANSWER:** Keep legacy PLogIt exporter unchanged. Let a separately versioned, tested future consumer define whether broader capture is required; never silently include unapproved entries. Current source `ExportService.java` and `JsonReportStrategy.java`.
- **Alternatives:** Include drafts (privacy/review leakage), silently change selection (break consumers): rejected pending explicit policy.
- **Blocked JRs:** None in this source-inventory session; future producer schema changes and live handoff require owner approval.
- **Owner response:** PENDING as of 2026-11-06. No sign-off inferred.

### DEC-2026-11-06-07 | PENDING OWNER SECURITY/PRIVACY DECISION | JR-017 | Evidence bytes, portability and integrity
- **Question:** What authorized archive/media bytes, redaction, hashes and recipient retention should accompany attachment filenames?
- **RECOMMENDED ANSWER:** Keep filename-only current JSON; design an explicit versioned, permissioned evidence bundle and tests later. Label mock `evidenceCompleteness=attachment-filenames-only-unverified`.
- **Alternatives:** Embed base64 now (privacy/size and compatibility), treat filenames as complete (incorrect): rejected.
- **Blocked JRs:** None for provisional mock; real media handoff/integrity certification pending.
- **Owner response:** PENDING as of 2026-11-06.

### DEC-2026-11-06-08 | PENDING OWNER IDENTITY DECISION | JR-017 | Cross-instance tenancy
- **Question:** How should engagement/tenant identity be proven at future JudgeIt import?
- **RECOMMENDED ANSWER:** Maintain flat engagement membership/leader authorization. In mock only, use operator-assigned stable `sourceNamespace` plus log UUID; do not infer tenant from email or expose a shared endpoint.
- **Alternatives:** Numeric engagement ID alone (collision), inferred email domains (unsafe): rejected.
- **Blocked JRs:** None for opt-in file-only adapter; real authenticated multi-tenant receiver remains unverified.
- **Owner response:** PENDING real cross-app mapping as of 2026-11-06; DEC-04 authorizes provisional mock only.

### DEC-2026-11-06-09 | PENDING OWNER PRIVACY DECISION | JR-017 | Transfer consent, retention and access
- **Question:** Which pentest evidence classifications, export/import permissions, consent, retention and deletion rules should apply across apps?
- **RECOMMENDED ANSWER:** Do not transmit sensitive evidence to an imagined receiver; retain local authorized export only and add explicit consent/retention policy before real cross-app transfer.
- **Alternatives:** Auto-upload, broad sharing, undocumented indefinite retention: rejected.
- **Blocked JRs:** None in Phase 01; real integration/data transfer pending.
- **Owner response:** PENDING as of 2026-11-06.

### DEC-2026-11-06-10 | ENGINEERING REBASELINE, FUTURE OWNER PRIORITY OPEN | JR-017 | Supported stack and migration scope
- **Observed:** Current `backend/pom.xml` Spring Boot 4.1.1 / Java 21, `frontend/package.json` React 18 / Vite 6; PostgreSQL 16. July 3.5.x and an assumed newer UI are not source facts.
- **RECOMMENDED ANSWER:** Freeze the verified working Phase 01 code; address tooling modernization only in its already numbered later phases, with current dependency advisories researched at that point.
- **Alternatives:** Rewrite or upgrade in baseline verification without focused tests: rejected.
- **Blocked JRs:** None. Future modernization priority remains owner-reserved if it changes scope.
- **Owner response:** No new stack change approved on 2026-11-06.

### DEC-2026-11-06-11 | PENDING OWNER RELEASE SAFETY DECISION | JR-019 / JR-020 | Phase 01 merge may trigger production CD
- **Observed (2026-11-06):** `.github/workflows/ci.yml` has push-to-main production `deploy` job after validation, guarded by SSH host-key fingerprint preflight. Phase 01 branch CI run 42212527183 was green and CD SKIPPED on non-main; no proof of prod deployment. Branch includes focused APT CVE fix, separate security PR #20 remains OPEN.
- **Question needing owner approval:** How should the accepted Phase 01 branch merge into main without triggering an unauthorized production deployment?
- **RECOMMENDED ANSWER:** Keep the Phase 01 PR OPEN/DRAFT for review. Establish an independently verified fail-closed manual approval environment/deployment gate (or explicitly authorize a controlled deployment window) before merging to main. Re-run all mandatory CI/security checks at the merge candidate SHA. This is the preferred safe merge path; no security bypass or CI suppression.
- **Alternatives / trade-offs:** Merge now (may deploy without permission: rejected); disable security checks or force merge (prohibited); keep PR open while safe independent future work is planned (allowed, but next phase main base may lag). A deployment workflow change is separately scoped and must be proven safe.
- **Blocked JR IDs:** None of JR-011..020 for documentation/verification. Phase 01 **merge/release gate** is BLOCKED, and beginning Session 03 on an unreconciled main would risk missing prior phase work.
- **Owner response:** PENDING, user explicitly forbids production deployment without separate authorization. No merge performed. Relevant PR to be created after Session 02; do not treat creation as merge approval.

### 2026-11-06T13:43:48.226Z | ENGINEERING RECONCILIATION | Session 02 (no new JR)
- **Decision:** Follow latest owner-approved `main@0fce5181a2265af5b37a8621d0156eb2eace21f8` policy for safe stacked work after an unmerged phase: READY WITH PROVISIONAL INTEGRATION is compatible with pending mock E2E and safe blocked main merge. Preserve DEC-11 deployment approval requirement, leave Phase 01 PR draft, and base next session phase branch on unmerged safe Phase 01 HEAD with explicit stacked ancestry.
- **Alternative rejected:** Block all safe subsequent work solely because real JudgeIt is unfinished or because main merge could deploy. This would contradict latest SESSION-PROTOCOL. Also rejected merging main unsafely or claiming phase PR accepted.
- **Evidence:** GitHub two-parent merge of 4 main docs, no code changes; CI at merge SHA to check. Owner sign-off still required to *start* Session 03; current session stops.

### 2026-11-07T04:28:46.764Z | DEC-2026-11-07-01 | JR-022,23,24 | Test-only Maven baseline hardening
- **Decision:** preserve application POM (Java21/Boot4.1.1); require `mvn -B clean verify`, Java/Maven runtime reporting and a separate isolated unsupported-release rejection in GitHub Actions. No runtime/export code or production settings changes.
- **Basis:** original Phase 02 JR-021..025 and source at 6426609e77b436e2804b9c65c9c3701134c54967; existing Phase 01 CI ran `mvn -B verify` (not clean). Local sandbox has JDK21 but no Maven/Docker; actual CI needed.
- **Alternatives rejected:** upgrading Spring or using static file assertions as a claim of tests passed; bypassing Testcontainers or altering database connections to manufacture success. Reviewer: Builder Lead.

### 2026-11-07T04:29:59.100Z | DEC-2026-11-07-02 | JR-027,028,029 | Exact LTS Node pin and isolated negative lock guard
- **Current facts:** canonical lock resolves React18.3.1, Vite6.4.3, Vitest4.1.12, TypeScript5.9.3; Vitest lock engines include Node22; source CI used floating Node20. Node.js official archive https://nodejs.org/en/download/archive/v22.23.4 (checked 2026-11-07 UTC) lists v22.23.4, updated 2026-10-20; Node20 end-of-maintenance confirmed at https://nodejs.org/en/download/archive/v20.19.5.
- **Decision:** pin GitHub Actions runtime to supported Node22.23.4 without package dependency refresh; add version reporting plus isolated malformed lock failure test. Rationale: repeatable, supported, safe, no application or JSON changes. Pass is contingent on fresh CI evidence.
- **Rejected:** retain unsupported Node20 indefinitely; change package-lock to make a failing install appear green; upgrade React/Vite and auth/export unrelated to this verification. Reviewer Builder Lead.

### DEC-2026-11-08-01 | ENGINEERING | JR-032 | Use isolated PostgreSQL16 Flyway lifecycle tests
- **Date / owner:** 2026-11-08T09:54:28.384Z, Builder Lead (routine reversible test-only design); source at `32158d0db2c46f45f4fb82912f52316077fe264d`, original Phase 02 JR-031–035.
- **Observed vs target:** canonical V1–V3 migration chain, Flyway migration and Hibernate schema validation already configured. New verification gap is an explicit V1→V3 data-preserving migration and transactional failed migration, not a feature deficit.
- **Recommended selection:** JUnit + existing Testcontainers PostgreSQL16 + Flyway API, with SQL data completely synthetic and negative migration confined to a temporary filesystem directory. Do not change schema, prod data, UUID handling, role checks, audit, evidence or unversioned JSON. Both positive and negative tests required in Actions.
- **Rejected alternatives / impact:** manually mutate real databases or edit V1/V2/V3 for a fixture (irreversible/unsafe), infer success solely from past green integration suite (does not show incremental failure case), or add extra migration tool versions (unnecessary dependency). Current isolated client lacks Maven/Docker, so executed GitHub CI will be the runtime acceptance source.
- **Approval:** covered by owner preauthorization for safe reversible engineering; separate production release owner approval DEC-2026-11-06-11 remains pending.
- **Verification / next:** JR-033 positive, JR-034 negative, JR-035 closure; existing CI and original app tests must run green.

### DEC-2026-11-08-02 | ENGINEERING | JR-037 | Ephemeral Compose smoke and fail-closed required DB credential
- **Date / owner:** 2026-11-08T09:59:28.818Z, Builder Lead (safe reversible scoped CI and validation); original JR-036–040 and canonical source.
- **Observed vs target:** existing workflow checks image healthcheck metadata and prod config but does not boot dev backend+frontend+Postgres or reject empty password early. Backend /api/health provides liveness only; prod ports already safely restricted.
- **Choice:** isolated Docker Compose v2 CI smoke with synthetic credentials, green service-health + reachable API/SPA; fail-fast `POSTGRES_PASSWORD` interpolation and disconnected-backend negative bounded test. Use named CI-only project and cleanup ephemeral resources. Preserve production compose, app APIs, auth, audit, JSON and volume semantics.
- **Alternatives rejected:** trust image metadata instead of live service probes, access real deployed instance/DB, change public /api/health semantics, remove volumes in production, or disable security gates. Run the actual new job; no fabricated pass.
- **Approval:** preauthorized routine engineering. Production main merge/CD still requires DEC-2026-11-06-11 approval, current-head green security and phase acceptance; no owner decision implied.

### DEC-2026-11-08-03 | ENGINEERING RELEASE HOLD | JR-040 | Preserve scanner gate despite external HTTP 504
- **Date:** 2026-11-08T10:12:14.837Z. **Observed:** identical executable JR-040 source `8fa9274e` has [full green push CI 42469824649](https://github.com/Edison3060/PLogIt/actions/runs/42469824649), including Trivy filesystem/backend/frontend image scans. The parallel PR run and current SHA `63bf726a7c59cdbc572d7be83719b15f07a18077` CI have upstream pinned scanner binary download HTTP 504 exit22 before scans even after bounded retries; app/DB/Compose/frontend/SAST/proxy pass.
- **Recommended decision:** keep the exact pinned checksum-verified Trivy scan and fail-closed CI gates; keep draft phase PR unmerged and JR-040 IN REVIEW for current-head security. Retry when upstream artifact download recovers or separately review a verifiable immutable distribution; do not swap to unpinned asset, ignore findings, waive CI, or approve main production deployment.
- **Trade-off:** independent Phase 03 work can safely continue in stacked branch, but no Phase 02 release/merge acceptance. Operator decision DEC-2026-11-06-11 for main CD still pending; no actual JudgeIt integration signoff.

### DEC-2026-11-09-01 | ENGINEERING | JR-042–045 | Authenticate with rotated server session ID
- **Date/owner:** 2026-11-09T18:27:07.394Z, Builder Lead under preauthorized reversible engineering scope.
- **Ground truth:** AuthController manually authenticates and writes session attribute; SecurityConfig declares session fixation migrateSession but the application code path does not explicitly invoke a session authentication strategy. No current test proves pre-login cookie ID rotation. Registration is bcrypt with generic response, logout invalidates session.
- **Recommended choice:** Add an explicit pre-authenticated-session ID rotation on successful manual controller login and full isolated lifecycle/denial regression tests. Preserve existing auth JSON, response/cookie semantics, lock and user/engagement scopes. No database/export changes.
- **Alternatives rejected:** Rely on config alone (untested manual flow); disable cookies/security; rewrite auth to JWT (out of scope). Verify actual integration CI first; keep unproven criteria IN REVIEW.
- **Primary references checked:** https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html and https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html on 2026-11-09 UTC. Current JS/Cookie CSRF specifics assessed in JR-046 onward.
- **Release:** DEC-2026-11-06-11 production CD authorization and full scanner CI remain required before any main merge. Reviewer: Builder Lead.

### DEC-2026-11-09-02 | ENGINEERING SECURITY HARDENING | JR-047–050 | Require CSRF for all unsafe API requests
- **Date/owner:** 2026-11-09T18:32:08.434Z, Builder Lead, within reversible branch-only security work authorized by playbook; no production merge/deploy.
- **Observed discrepancy:** `SecurityConfig` currently ignores CSRF for registration, login and logout despite enforced token on other unsafe API endpoints; Spring Security official CSRF guidance calls out login and logout CSRF. This is a security gap, not a product feature request.
- **Recommended option:** remove auth POST CSRF exemptions, retain CookieCsrfTokenRepository and real CSRF filter; in browser API helper, when CSRF cookie absent, first GET public `/api/health` with credentials, then send cookie-derived `X-XSRF-TOKEN` header on unsafe request, fail closed when still absent. Preserve JSON body/response, role restrictions and independent DB.
- **Compatibility:** external direct API clients posting login/register without first obtaining token will now get 403; this needs explicit release notes and owner review before merge. No acceptance claimed until real tests and current-head security scans pass. Alternatives: leave exceptions (fails invariant, logout CSRF), suppress CSRF tests (prohibited), separate unauthenticated mutation token endpoint (larger new API, not needed because existing health GET issues token).
- **Primary source checked 2026-11-09 UTC:** https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html ; local source/test snapshot at 28f48c321ecade547826277d3362af431d31072a. Phase 02 CI JR-040, DEC-11 release hold and INT-001 cross-app debt unchanged.

### DEC-2026-11-09-03 | OPEN ACCEPTANCE DEBT | JR-044–045 | Real idle session timeout
- **Date:** 2026-11-09T18:42:35.181Z; Reviewer Builder Lead. **Observed:** positive login/logout, security context, session-ID rotation, stale invalidated-session ID replay denial passed at `9ba41623dab7319f5b9951d9fff68a75f91b07e8` in [CI 42675762958](https://github.com/Edison3060/PLogIt/actions/runs/42675762958). Existing MockMvc expired-session check calls `invalidate()`; it does not exercise real container idle timeout elapsing. No clock-advance/idle-timeout test was executed.
- **Recommended safe disposition:** keep JR-044/045 IN REVIEW, carry timed idle-expiration and reuse denial test to phase acceptance or safe independent follow-up. Do not shorten production timeouts to make a smoke test pass or claim session expiration proven from revocation. No gating of independent JR-051–060 but no Phase03 release certification.
- **Alternatives rejected:** equating explicit logout with idle-timeout expiry, auto-accepting release, weakening session policy. Owners: Builder Lead test follow-up, reviewer and separate release approver. DEC-2026-11-06-11 production CD and DEC-2026-11-09-02 direct API CSRF compatibility remain release holds.

### DEC-2026-11-11-01 | ENGINEERING | JR-052–055 | Preserve server-side engagement RBAC; extend boundary tests
- **Date/owner:** 2026-11-11T12:37:44.197Z, Builder Lead; original Phase03 JR-051–055 and actual Phase03 implementation at c173e31e7fb9. Selected reversible **test-only** enhancement; no permission to widen roles or modify exports.
- **Observed:** `MembershipService.assertMember` enforces active engagement membership, 404 for outsiders/removed; `assertLeader` 403 for active non-leaders; `EngagementService.updateAndBuildDetail` checks leader before editing and publishing audit event. Existing `EngagementAuthzIntegrationTest` covers many paths, but lacks combined cross-engagement write and persisted no-mutation proof.
- **Expected API/data:** authenticated `GET /api/engagements/{id}` returns details and member role only for active members; `PUT /api/engagements/{id}` with JSON `{"description":"..."}`, valid cookie session + CSRF header, succeeds for that engagement's leader, 403 for active member, 404 outsider/removed; no engagement field or audit mutation on denial. Role cannot be assigned by client body. Internal leader transfer remains separately controlled.
- **Recommendation:** add positive member detail/leader PUT test and negative cross-engagement, member PUT, removed membership, zero persisted side-effects tests against isolated PostgreSQL16 Testcontainers. No service refactor unless actual failing test identifies a bug. Alternatives rejected: frontend gating alone, 403 outsider existence leak, changing legacy export or authorization policy. No owner-reserved decision. Acceptance pending executed CI for JR-053/054; release DEC-11 remains separate.

### DEC-2026-11-11-02 | ENGINEERING SECURITY | JR-057–060 | Dual-key login abuse throttling without small shared-IP lockout
- **Date/owner:** 2026-11-11T12:41:30.480Z, Builder Lead under safe reversible branch-only authorization; canonical AuthRateLimitInterceptor, AuthController, AuthRateLimitIntegrationTest source verified at Phase03.
- **Problem:** login currently has only a small 20/60s per-remote-IP quota. Same-NAT unrelated users can be denied by a small burst, while distributed attacks on one email evade it. Original JR-057/059 requires user/IP defenses with safe errors and unrelated-account availability. Keep registration's existing 5/600s IP throttle and pre-existing CSRF.
- **Recommended selection:** enforce two independent bounded login buckets: per normalized-email **hash** at configured `login-attempts` / 60s (across client IPs), and coarse per trusted socket remote-IP at **10×** configured attempt threshold / 60s to bound account-rotating abuse without small NAT lockout. Preserve existing generic 429+Retry-After and generic login 401; count attempted logins before password verification for known/unknown address parity. Never trust forwarded client-supplied IP headers. Reject unauthenticated request before session/DB mutation. No new network/DB/storage/services or app API format change; limits are process-local only and multi-node coordination remains release architecture debt.
- **Acceptance:** CSRF token still required for all POST. Normal two-account login same IP passes. Three invalid attempts for one account at configured test threshold=3 from varying socket IPs → next receives generic 429 without credential state, even if X-Forwarded-For forged. Unrelated second account via same IP remains 200, and user/engagement DB state not mutated by rejections. Existing duplicate-register generic 202 and per-IP registration throttle unchanged. Live tests only accepted after PostgreSQL16 Maven and full scanner/Compose regression.
- **Alternatives rejected:** disable IP limit (credential stuffing through usernames), keep only one small IP quota (NAT collateral), rely on plain IP+email pair alone (distributed/rotating bypass), leak account details in response, or store plaintext account names in limiter map. OWASP Authentication/Bot Management cheat sheets consulted 2026-11-11: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html and https://cheatsheetseries.owasp.org/cheatsheets/Bot_Management_and_Anti-Automation_Cheat_Sheet.html. Neither web reference is an executed test. Trade-off: coarse IP gate still can apply to very high shared bursts; account-wide lockouts are subject to attacker-induced DoS, follow-up shared-store/adaptive defenses may be warranted before scale. No authorization to relax mandatory controls or deploy; DEC-2026-11-06-11 still pending.

### DEC-2026-11-11-03 | ENGINEERING CORRECTION | JR-060 | Preserve original IP quota and separately configure account threshold
- **Date/owner:** 2026-11-11T12:45:42.401Z, Builder Lead review of DEC-2026-11-11-02 implementation. The first proposed 10× coarse IP threshold would loosen existing `login-attempts` per-IP protection, conflicting with this application's preserve-security priority. **Supersedes the 10× IP numeric portion of DEC-02, not its dual independent bucket concept.** This is recorded rather than silently rewriting earlier logs.
- **Final selected safety rule:** keep existing `plogit.auth.rate-limit.login-attempts:20` IP/60s exactly as deployed and add separately configurable `plogit.auth.rate-limit.login-account-attempts:5` email-hash/60s across IPs, so a small targeted burst can be stopped before it uses up the shared-IP quota. In isolated test config use IP=20/account=3/registration=2; same account 3 invalid + fourth generic 429, unrelated account same IP 200. Existing register IP quota, message shapes, CSRF, auth/engagement boundaries unchanged. Remains in-memory process-local (distributed deployment and shared NAT high-burst policy review future consideration).
- **Required acceptance:** current-head backend/PostgreSQL16, frontend, Compose, Semgrep, Trivy and proxy must execute successfully. This decision is not itself a test or deployment approval, and main production CD still explicitly withheld.

### DEC-2026-11-11-04 | ENGINEERING SCOPE | JR-062/JR-064 | Independent engagement names
- Date: 2026-11-11T19:27:53.576Z; reviewer Builder Lead. Expected product specification: authenticated users can create independent engagements; names are not globally unique and no idempotency header/contract exists. Actual POST always creates new engagement with LEADER membership. Recommended: focused positive + invalid/unauthorized regression tests without changing API semantics, flag the roadmap duplicate-create rejection criterion as unapproved rather than adding duplicate-name constraints. Alternatives rejected: silently adding name uniqueness or idempotency. No production authorization or export changes. Source baseline Phase03 ff2e2ba0, product spec Section 3; runtime test pending.

### DEC-2026-11-11-05 | PRODUCT COMPATIBILITY | JR-067/069/070 | Non-expiring v1 join codes
- Date 2026-11-11T19:31:29.369Z, reviewer Builder Lead. Original Phase04 JR-069 asks expired/revoked code rejection, but approved PLogIt Product Spec Section 3 lines 67–72 says non-expiring v1 and optional expiry deferred to v1.1. Actual JoinCode stores generatedAt/revokedAt without expiresAt; regenerate revokes and POST join grants MEMBER. Recommended test-only coverage of generation, redemption, revocation, replay, audit and no mutation; keep expired-code acceptance IN REVIEW for product decision. Alternatives rejected: time-based expiry/DB migration without approval, treating synthetic expiry as live behavior. Concurrent redemption safe 409 requires separate runtime proof beyond DB unique index. Preserve auth, CSRF, unversioned export and release holds.

### DEC-2026-11-22-01 | ENGINEERING ACCEPTANCE | JR-072–075 | Scope/RoE verification and target policy gap
- Builder Lead, 2026-11-22. Approved product spec §§2/4/7: leader manages IP/domain/CIDR allow-list and RoE; real editor is EngagementDetail.tsx. PUT /api/engagements/{id} with active authenticated leader + CSRF accepts optional startDate/dueDate (ISO LocalDate), inScopeTargets array, allowedHours (max1000), allowedTechniques/forbiddenTechniques/emergencyContacts/outOfScope (max4000 each). GET by active member returns persisted values; outsider/removed gets 404, active nonleader write 403, malformed body/oversized bounded text 400; denials must not mutate engagement/audit. Audit records field names without sensitive values. Null dates mean unchanged, not clear; unchanged behavior documented.
- Actual UpdateEngagementRequest leaves inScopeTargets unconstrained; no precise approved grammar/length/count/wildcard policy. Recommendation: preserve wire semantics, add persistence/authorization/oversize tests and a clearly labeled characterization of malformed target string acceptance, keep original JR074/075 IN REVIEW pending validated compatible policy and denial proof. Do not claim malformed JSON proves invalid target-string rejection. Reject silently restricting target formats or inventing product limits solely to mark DONE. This gap does not prevent independent log/audit verification in Session09, but blocks Phase04 acceptance. No production code change, no export/integration changes; INT-001 stays PROVISIONAL. No external research needed for repository facts.

### DEC-2026-11-22-02 | ENGINEERING ACCEPTANCE | JR-077–080 | Transactional team verification
- Builder Lead, 2026-11-22. Keep existing server-owned active-membership roles. POST /api/engagements/{id}/transfer-leadership {newLeaderId: positive user ID} with leader+CSRF returns204 for active member; fresh old/new GETs show MEMBER/LEADER, DB leader FK and exactly one active LEADER agree, one TRANSFER_LEADERSHIP audit contains old/new IDs. Old leader loses PUT/remove/transfer/audit privileges; new leader gains them. DELETE /{id}/members/{userId} by leader returns204 and preserves historical member/log rows while removing roster visibility and read privileges.
- Negatives: nonmember/removed target404, member/old leader403, missingCSRF403, malformed/nonpositive target400, stale repeated removal404, self-leader removal400, no unauthorized mutation/audit. Existing stale optimistic-lock transfer rollback and audit rollback tests remain mandatory regressions. Sequential stale requests are not evidence of genuinely simultaneous races; do not make that claim.
- UI: EngagementDetail.tsx refetches canonical engagement after mutation; role derives from response; TeamPanel hides controls for MEMBER. Add real QueryClient/jsdom role refresh regression alongside PostgreSQL16 MockMvc/DB/audit tests. DOM automation is not production/browser deployment evidence. No source behavior/API/schema/export changes; rollback added tests only, retain historical logs. All current-head CI/security/phase release gates remain mandatory. Prior Phase04 validation/expiry/duplicate-name and release debts are unchanged.

### DEC-2026-11-23-01 | JR-082 | Draft authoring contract and historical differences

2026-11-23T02:02:24Z, Builder Lead. Use the canonical server-generated UUID and authenticated author/editor, enforce DRAFT-only edits for author or active leader, and verify immutable snapshots and denied updates with PostgreSQL-backed tests. Historic post-approval leader editing, client UUIDs, and scope-checked log targets would change the existing workflow or API. No such policy change is approved. Retain optional target text, subject to the existing input bound, and carry the scope decision under the earlier Phase 04 acceptance hold.

### DEC-2026-11-23-02 | JR-087 | Review state acceptance and comment policy

2026-11-23T02:04:46Z, Builder Lead. Verify existing role- and state-based transitions with fresh reads and exact audit counts. Rejection returns to DRAFT and is preserved in audit. The DTO and audit path also accept a supplied comment on other successful actions, while the product prose describes comments only on rejection. Retain the current API and audit history pending a separately scoped decision on rejecting or ignoring other comments. No state, authorization, export, or data migration is proposed.

### DEC-2026-11-23-03 — Client revision precondition

- Owner: PLogIt product owner. Status: pending contract decision. JR-092/094/095.
- Actual: JPA detects overlapping stale transactions; current PUT contract accepts later-arriving saves from previously loaded clients because the update DTO has no expected revision. Session 10 reproduced HTTP 200 and a third snapshot after two sessions loaded the first version.
- Expected if product requires stale browser forms to be denied: the server atomically checks a caller-supplied revision and returns a safe conflict without changing current log, snapshots, or audit.
- Recommended: define a backwards-compatible rollout for an explicit precondition, then enforce only after direct API caller compatibility is verified. Preserve the existing API and export shape pending that approval. Current transaction protection was verified in CI.

### DEC-2026-11-23-04 — Verify current audit and board contracts

- Owner: PLogIt product owner. Status: verification approved within Session 10. Any expansion requires product review.
- Actual: Board shows search, activity type, outcome and review state including leader queue. The API also accepts author ID. Transactional review audit records include actor, transition states and engagement ID. Historical plans describe additional target/tag/date filters and broader audit events.
- Recommended: verify current board and review-audit behavior with a synthetic workflow and forced rollback. Keep filter and audit policy scope unchanged in this session. JR-096 through JR-100.

### DEC-2026-11-24-01 | JR-102 | Export selection and audit

2026-11-24 UTC. Owner is the PLogIt product owner. Scoped verification approved. Preserve the leader-only POST, approved-by-default selection, optional prior exports, pre-transition report states and per-log plus aggregate audit. An empty selection returns a report and aggregate audit. Changing these behaviors requires product and privacy review. The Builder Lead will verify the existing behavior with synthetic engagement data.

### DEC-2026-11-24-02 | JR-107 | Preserve the legacy wire contract

2026-11-24 UTC. Owner is the PLogIt product owner. Verification and a synthetic fixture are within scope. Keep the producer unchanged and treat consumer validation as provisional. Confirm current nullability and identifier types from runtime output. Any producer shape or privacy change and any formal consumer contract approval remain owner decisions. The suite's proposed envelope does not describe the existing export.

### DEC-2026-11-24-03 | JR-109/110 | Optional list mismatch in JudgeIt

2026-11-24 UTC. Status pending JudgeIt contract review. Owner is the JudgeIt product owner for the consumer and the PLogIt product owner for any producer change. The captured producer emits null for unset inScopeTargets and tags. The consumer refuses those values. Recommend a JudgeIt-owned compatibility rule which treats null as absent for indexing while retaining the original evidence and source identity. Producer-side normalization would change existing wire values and requires separate approval. No sibling changes were made.

### DEC-2026-11-24-04 | JR-112 | Legacy evidence privacy and completeness

2026-11-24 UTC. The PLogIt owner owns any change to disclosure, redaction, approval state selection or attachment packaging. This session verifies the existing leader-only JSON request. The response exposes active-member contact metadata, raw selected logs, scope and rules of engagement, along with an overall log count. Draft and submitted log content and attachments are excluded. Previously exported details require explicit opt-in. Selected media is represented by filename references. A receiver must surface missing media and omitted records. Keep those limits visible and verify them in isolated tests. No product policy change was approved.

### DEC-2026-11-24-05 | JR-117–120 | Versioned evidence-pack policy

2026-11-24 UTC. Status pending joint PLogIt and JudgeIt owner approval. Current PLogIt emits an unversioned engagement object and still allows nullable scope targets and tags. The draft suite envelope proposes schemaVersion, exportId, payload, producer metadata and an optional manifest. Before introducing a separately selected format, approve attachment bytes and package policy, hashing and canonicalization, issuer and tenant binding, import idempotency and revision conflict behavior. First establish the unchanged legacy contract at the real receiver, including legacy null and original evidence retention. Keep the offline file transfer and app-owned databases. The existing PR #21 adapter is an opt-in local prototype and carries no approval for a producer wire change or for JudgeIt to ingest its envelope.


### DEC-2026-11-25-01 | JR-122/124/125 | Image validation policy\n\nRetain the four existing byte-detected types and servlet limits. A complete-image integrity guarantee needs a tested decoder policy for all four formats, bounded dimensions and compatibility with stored evidence. Preserve raw evidence bytes. Re-encoding or newly rejecting detectable legacy inputs requires PLogIt owner acceptance. [Session evidence](SESSION-13-EVIDENCE.md#jr-122).


### DEC-2026-11-25-02 | JR-127/129/130 | Attachment path containment and filename policy\n\nEnforce the existing storage boundary at the shared reader for download and PDF paths. Keep uploaded bytes, generated storage names, roles, public filename metadata and legacy JSON shape. Attachment rows that reference an invalid path must fail closed. Preserve original filename metadata and keep strict path-like display-name rejection open for the PLogIt owner. Deployment and existing phase gates retain their prior status. [Session evidence](SESSION-13-EVIDENCE.md#jr-127).


### DEC-2026-11-25-03 | JR-132 | Verify the existing Markdown boundary

Builder Lead selected source-based verification of the existing parser and sanitizer, authorized log detail, and literal code-language presentation. The Product Spec §8 specifies an allowlist. Keep raw Markdown and legacy JSON as evidence and exercise rendered output separately. Owner review is required for a change to allowed external media or evidence-handling policy. [Acceptance evidence](SESSION-14-EVIDENCE.md#jr-132).


### DEC-2026-11-25-04 | JR-137/138/139/140 | Pending PDF and evidence lifecycle policy

Preserve the verified leader-only local export and existing archive semantics while testing with synthetic records. The PLogIt owner should approve aggregate PDF limits and capacity targets, an explicit sensitive field policy, and backup access and retention evidence before Phase 07 acceptance. Keep DEC-2026-11-06-09 open for cross-app transfer. Neither silent content removal nor destructive expiry is authorized. The current branch provides per-upload limits and export auditing. It has no identified aggregate render budget or field-level redaction configuration. [Acceptance evidence](SESSION-14-EVIDENCE.md#jr-137).


### DEC-2026-11-25-05 | JR-133/135 | Preserve preformatted code

Initial PostgreSQL-backed CI showed the HTML sanitizer stripped the pre wrapper from a legitimate code fence. Restore that element with an element-only policy, retaining the existing sanitizer policies. The follow-up scoped GET, sanitizer suite, frontend and PDF regressions passed. Raw evidence remains the source for existing exports. The correction can be reverted independently if needed. [Executed evidence](SESSION-14-EVIDENCE.md#reconciliation).


### DEC-2026-11-26-01 | JR-142 | Session and route acceptance

PLogIt product owner owns any change to expiry policy, membership, or redirect expectations. Builder Lead selected real browser and HTTP verification of the existing contract, with a short idle timeout confined to the local test instance. Verification includes keyboard navigation and the mobile sidebar. Existing session and CSRF controls remain authoritative.


### DEC-2026-11-26-02 | JR-143 | Mobile keyboard navigation

Builder Lead selected a named disclosure with expanded state, closed-sidebar visibility, predictable focus on repeat keyboard use and Escape restoration. This presentation-only change implements the existing responsive navigation. [JR-143 evidence](SESSION-15-EVIDENCE.md#jr-143).


### DEC-2026-11-26-03 | JR-147/149 | Distinguish loading, denial and empty results

Use explicit pending, error and success feedback for engagement reads and writes. Keep denied detail generic and preserve the existing server-side role, scope and membership policies. The PLogIt owner must approve any contract or disclosure change. W3C WAI WCAG Technique ARIA19, accessed 2026-11-26, informed the persistent alert for join and create errors. Actual screen-reader testing remains separate. https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA19.


### DEC-2026-11-26-04 | JR-152 | Log workflow and keyboard acceptance

The Builder Lead selected real browser checks with synthetic author and leader accounts, paired with PostgreSQL regression tests. Use an ordinary link to open a log by keyboard and keep the normal row pointer action. Treat failed saves as errors and keep unsaved form values in the current page. The PLogIt owner holds approval for any change to review roles, draft conflict semantics, evidence storage or export contracts. The exact test scope is in [JR-152](SESSION-16-EVIDENCE.md#jr-152).


### DEC-2026-11-26-05 | JR-157 | Export dialog accessibility and disclosure

Use a native modal dialog and browser keyboard checks to verify opening, focus confinement, Escape and focus return. Test reflow at 320 CSS pixels and normal text contrast of at least 4.5:1 for the dialog controls and explanatory text. Clarify inclusion and attachment references using the current backend contract. The PLogIt owner holds approval for changing visibility, export formats, inclusion, audit, retention or the existing JSON contract. Scope and sources are in [JR-157](SESSION-16-EVIDENCE.md#jr-157).


### DEC-2026-11-26-06 | JR-160 | Preserve the current log and export contracts

The mirrored Product Spec describes additional board filters, leader edits after approval, and customized PDF filters and sort. This phase verified the implemented flow. The server permits edits only in DRAFT, uses the existing board filter set, and applies approved plus optional previously exported inclusion rather than a custom export query. Keep the tested server rules. The product owner must approve any of those separate changes. Keep DEC-2026-11-23-03 for delayed writes to a still-DRAFT log and DEC-2026-11-25-04 for Phase 07 PDF capacity, disclosure and lifecycle policy.


### DEC-2026-11-27-01 | OPEN | PLogIt owner and database maintainer | JR-162, JR-165\n\nThe target is database enforcement of the approved enum domain alongside existing foreign keys and uniqueness. The deployed migration chain at the reviewed SHA uses unrestricted enum-shaped `VARCHAR` fields. Recommend a read-only legacy-value inventory and an approved additive constraint migration with tested rollout and rollback before tightening storage. Historical value remediation and database enforcement are pending owner review. Phase 09A uses isolated tests and preserves recorded evidence.


### DEC-2026-11-27-02 | APPROVED FOR TEST-ONLY VERIFICATION | Builder Lead | JR-167, JR-169\n\nThe service layer puts each business mutation and its audit in the same transaction. Existing rollback evidence uses an optimistic transfer failure or marks a review rollback manually. Require the real application to surface a safe error and roll back both business and audit on a rejected audit INSERT. Exercise the failure using a temporary check in an isolated Testcontainers database. Existing success tests verify commit and read-back. Keep application code and the unversioned export contract unchanged during verification.


### DEC-2026-11-27-03 | JR-172/JR-175 | Paired evidence recovery

Require a writer-quiesced checkpoint containing a PostgreSQL custom-format dump and separate attachment archive, with private checksums and restore into a fresh isolated target. Compare engagement, log, version, attachment and audit records and image bytes. Missing media, a failed restore or an incompatible application schema must stop any promotion. The source currently provisions separate volumes. The PLogIt owner and deployment operator own production backup access, encryption, retention, RPO/RTO and cutover; those decisions remain open. This session authorizes a disposable drill.


### DEC-2026-11-27-04 | JR-177/JR-178/JR-180 | Liveness and incident diagnostics

Preserve the public /api/health liveness payload. Verify PostgreSQL and storage using authenticated bounded operations, restart in dependency order, and check the logs and external responses for seeded credential and payload values. An operator readiness design should expose only dependency state to an approved audience, with generated opaque correlation IDs and allowlisted diagnostic fields. The deployment operator and PLogIt owner own production exposure, log access/retention, and response policy. This branch tests the existing endpoint and includes a deployment-independent runbook.


### DEC-2026-11-28-01 | JR-182/JR-185 | Isolated Spring Boot 4.1.3 candidate

Builder Lead approved testing a one-property Boot patch in an isolated development branch. Retain Java 21 and explicit library pins. Require the complete Maven/PostgreSQL suite, effective dependency review, immutable legacy export evidence and normal security checks before acceptance. The PLogIt maintainer owns dependency promotion and the release gates remain open. [JR-182](SESSION-19-EVIDENCE.md#jr-182).


### DEC-2026-11-28-02 | JR-187/JR-190 | Node build-stage support

The current Docker build stage pins Node 20 and CI runs Node 22.23.4. Builder Lead approved isolated verification of Node 24.22.3 LTS against the current dependency lock. Keep React, React DOM and Vite out of the Node-only proposal. Require exact digest, build and security checks, browser evidence and maintainer acceptance for promotion. [JR-187](SESSION-19-EVIDENCE.md#jr-187).


### DEC-2026-11-28-03 | OPEN | JR-190 frontend lock advisory triage

Keep the Node-only build-stage candidate isolated. The 2026-11-28 npm registry audit found 7 high and 11 moderate package entries in the existing lock. The production dependency audit reported two moderate React Router entries. Treat these as package advisory matches pending source applicability and fix review. The PLogIt maintainer owns review of the smallest supported lock changes and any compatible React Router migration. Phase 10B can exercise independent image/workflow and traceability controls with temporary synthetic inputs. Do not promote a candidate from these results alone. [Evidence](SESSION-19-EVIDENCE.md#jr-190).

### DEC-2026-11-28-04 | JR-192/JR-195 | Verify image and workflow hardening in isolation

Builder Lead approved verification of the existing controls and a synthetic scanner failure on a disposable non-main branch. Require full SHA pins for external actions, digest pins for pulled images, read-only workflow contents, no database host publication, loopback-only application ports in rendered production Compose and blocking scanner results. Base image pins coexist with build-time OS package updates. Any change to deployment gates or promotion of dependency candidates remains subject to maintainer and release acceptance. [GitHub secure-use reference](https://docs.github.com/en/actions/reference/security/secure-use) and [Docker image input policy](https://docs.docker.com/build/policies/validate-images/) reviewed 2026-11-28.

### DEC-2026-11-28-05 | JR-197/JR-200 | Scanned image identity and release provenance

Builder Lead approved an isolated CI candidate that records the source SHA, Actions run and attempt, two local image IDs, archive SHA-256, Flyway migration file hashes and an ancestral test rollback source SHA. Verify the archived images after reload, compare the packaged SQL to the same source SHA and reject a real image with changed configuration. The production target additionally requires an approved immutable registry digest for each platform image, a link to its scan and actual deployment, migration and paired recovery evidence, and an approved known-good rollback artifact. The maintainer and deployment operator own registry access, provenance signing or attestation, and promotion and rollback authorization. [Docker digest guidance](https://docs.docker.com/learn/content/prove-where-your-image-came-from/) and [GitHub attestations guidance](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations) reviewed 2026-11-28.

### DEC-2026-11-29-01 | JR-202 and JR-205 | Production SSH host trust

The current guard requires an OpenSSH-format SHA-256 value with no padding. The deployment operator must derive the expected fingerprint from the public key for the served algorithm through a separately authenticated console. The maintainer must attest that the Actions secret for the configured endpoint and port matches that value. The reviewed evidence should identify the endpoint privately, key algorithm, UTC verification time, author and repository or environment scope, and record a match result without copying credentials or secret values into Git. A missing or malformed value must stop before the SSH action. A valid-looking but wrong value must fail host verification before authentication or remote script execution. The Builder Lead approved an isolated synthetic fixture. Production access, fingerprint rotation, secret changes, release authorization and reviewer sign-off remain owner decisions. [Pinned SSH action source](https://github.com/appleboy/ssh-action/tree/068c0c7a4e59a5ae12fb7cb454b05735d830c82b), consulted 2026-11-29.

### DEC-2026-11-29-02 | JR-207 and JR-210 | Live topology evidence

The deployment operator owns a redacted read-only inventory linked to the console attestation and a timestamp. Capture the approved absolute checkout path, tracked revision and clean state, active public proxy and listener ownership, loopback-only app bindings, absence of host-side database publication, certificate hostname and validity, trusted HTTPS response and successful migration versions. Record expected and observed source and running image identities independently. Verify the chosen proxy preserves /api paths, SPA deep links, scheme and host forwarding, redirects, headers and secure cookies. Do not publish private configuration or connection credentials. Keep a shell without independently established identity, a stale checkout or a published database port blocked for release. Builder Lead approved a local fixture using the checked-in proxy and production override with loopback upstreams. The operator and maintainer retain discrepancy remediation and release approval. [Caddy HTTPS documentation](https://caddyserver.com/docs/automatic-https), consulted 2026-11-29.

### DEC-2026-11-29-03 | JR-212 and JR-215 | Release parity evidence

Keep build validation, deployment result, HTTPS reachability and live verification as independent facts. The release reviewer needs the exact CI SHA and security outcomes, deployment run and authenticated host attribution, expected and observed running image IDs for both app services, and a timestamped HTTPS observation from the approved hostname with certificate chain and hostname validation. Confirm bounded freshness, healthy response and an authorized synthetic login/read smoke. Keep credentials and cookies out of the report. A host rebuild requires independent artifact lineage before claiming scanned-image parity. Use a disposable fixture for the verification procedure. Production evidence and release approval remain with the owner and deployment operator. No workflow promotion is approved.

### DEC-2026-11-29-04 | JR-217 and JR-220 | Recovery and rollback acceptance

Require a known-good prior source SHA and immutable backend and frontend artifact IDs, a paired database and attachment checkpoint with independently stored checksums, proof of restored evidence and authenticated reads, migration compatibility review, an isolated cutover rehearsal, and the deployment operator's written production approval. Preserve the current deployment and volumes until cutover is accepted. Missing or mismatched archives, destructive or unknown migration compatibility and missing approval keep production promotion held. Session 22 rehearses the previous-image path against disposable restored DB/media; an image derived from the same application payload with a separate fixture identity proves mechanics only. The PLogIt owner and deployment operator own the production artifacts, signed approval, recovery objectives, retention, access and fallback decision. Continue independent development with the Phase 11 PR draft.


### DEC-2026-11-30-01 | JR-222 | Exact unversioned consumer compatibility

Keep exporting the established unversioned JSON. Verify array-valued and nullable files as emitted by PLogIt. If JudgeIt still refuses nullable collections, the recommended compatibility change belongs to JudgeIt, with original raw evidence retained. JudgeIt owner approval is pending. Changing producer wire values needs separate PLogIt owner approval. A sanitized test dataset is suitable for isolated checks. Release use and evidence disclosure require the relevant app, privacy and operations approvals.


### DEC-2026-11-30-02 | JR-227 | Scoped source provenance

Retain source UUID, original file digest and distinct finding identity. Use the existing server-owned scope in isolated tests and preserve separate databases and one-way offline exchange. The JudgeIt owner and Privacy must approve trusted issuer/engagement binding, conflict visibility and raw evidence handling before operational use. No contract or permission change was approved.

### DEC-2026-11-30-03 | JR-232 / JR-235 | Exact revision and fail-closed regression

The existing workflow conditionally skips Maven or frontend steps if a manifest goes missing and permits a missing lint script. Require both manifest files and run every project command, including lint. Preserve the named dependencies, scans, branch restriction and production preflight. A release review requires the actual checkout SHA, run event and six validation job outcomes, plus command and result logs for Maven, npm lint/build/Vitest, isolated HTTP and scanners. Use push CI for direct checkout proof and record any PR merge SHA separately. Backend and frontend absence are hard failures. Builder Lead approved this workflow-only correction for the draft branch. Phase and production approval remain with the repository owner and deployment operator. [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds), consulted 2026-11-30 UTC.

### DEC-2026-11-30-04 | JR-237–JR-240 | Final handoff and release state

Keep the planning copies as references. The operational reviewer starts at the live controller, phase branch register and log, and final release handoff. Require the exact assignment or COMPLETE, per-JR result, named reviewers, source and run links, outstanding PRs, deployment observation and reproducible rollback pointer. A fresh reader should locate the next unassessed assigned step while preserving prior review debt. Missing production proof, missing approval for a contract change, or incomplete JudgeIt testing each hold release on their own. Builder Lead approved the documentation and disposable handoff test. The repository owner retains phase approval and authorized release requires the deployment operator, app owners and privacy sign-off as applicable.
