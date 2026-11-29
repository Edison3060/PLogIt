# PLogIt Session 21 evidence

Phase 11 starts on unmerged Phase 10 at `b0967914dffd55ca2864ce556d66acecf9b73431`. Scope is JR-201–JR-210. Production authorization remains pending.

## JR-201

**IN REVIEW** · Inventory SSH host trust and CD ownership

The Builder Lead inspected `.github/workflows/ci.yml`, the current README, Phase 10 evidence and the November 2 suite and product rebaseline at the Phase 10 source baseline. The Actions `deploy` job waits for backend, frontend, Semgrep, Trivy, proxy and Compose. It runs only on `refs/heads/main`, rejects missing or malformed `PROD_SSH_HOST_FINGERPRINT` and passes the value as the pinned SSH action's `fingerprint` input. The shell fetches main and checks out the supplied `DEPLOY_SHA` before Compose. [Baseline CI](https://github.com/Edison3060/PLogIt/actions/runs/46097253142) reported six validation jobs successful and CD skipped. The historic deployment write-up does not establish current identity. The deployment operator owns authenticated console attestation and the repository maintainer owns the Actions secret. The exact host key presented for the configured endpoint, console authority and maintainer sign-off are pending.

## JR-202

**DONE** · Specify SSH host trust evidence and approval

DEC-2026-11-29-01 records the SHA-256 input format, independent console and hosted secret binding, safe comparison, owners and approval boundary. Review checked the source guard, the pinned action's input and checkout gating. The specification is complete. Production trust remains open.

## JR-203

**DONE** · Verify trusted SSH fingerprint on loopback

Ran `python3 docs/junior-execution/fixtures/session21_ssh.py positive /path/to/drone-ssh` with PyYAML 6.0.3, Paramiko 4.0.0, OpenSSH 10.0p2 and Drone SSH 1.8.2. The action pin at `068c0c7a4e59a5ae12fb7cb454b05735d830c82b` defaults to Drone SSH 1.8.2. The synthetic server key was generated locally. The expected fingerprint came from `ssh-keygen -lf console.pub -E sha256` against its independently held fixture public key. The actual workflow guard accepted it. The client received the same key over loopback, authenticated only with the scoped fixture public-key account and received the marker. Guard 0, SSH 0, two public-key callbacks and one accepted marker. An initial fixture run failed authentication because the test server did not advertise public-key authentication. The fixture was corrected and both cases were rerun. The marker endpoint accepts a fixed literal and executes no shell. Builder Lead reviewed.

## JR-204

**DONE** · Verify absent malformed and wrong SSH fingerprints fail closed

Ran `python3 docs/junior-execution/fixtures/session21_ssh.py negative /path/to/drone-ssh` on the same toolchain. Missing and malformed values both exited 1 in the exact workflow branch with an error, before any SSH invocation. A different valid SHA-256 value passed the syntax guard, then Drone SSH exited 1 with fingerprint mismatch. The loopback fixture observed zero authentication callbacks and zero commands in the mismatch. Builder Lead reviewed the result and confirmed the live workflow was outside the fixture.

## JR-205

**IN REVIEW** · Reconcile host trust verification and production sign-off

Re-ran positive and negative fixture cases on Phase 10's unchanged deployment source. Match succeeded. Missing, malformed and valid-looking mismatch were denied at their respective gates. The exercised code and pinned client are listed in JR-201 and JR-203. The non-main baseline CI link in JR-201 showed CD skipped. The deploy workflow, release secret and production hosts received no changes. The deployment operator must independently authenticate the production console, confirm the served key at the configured endpoint and record a redacted comparison and reviewer sign-off under DEC-2026-11-29-01. Builder Lead signs off on the isolated evidence only.

## JR-206

**IN REVIEW** · Inventory reverse proxy topology and migration evidence

At `b0967914dffd55ca2864ce556d66acecf9b73431`, the root `Caddyfile` uses opt-in public Caddy TLS with /api paths preserved to the backend and remaining paths routed to frontend. `frontend/nginx.conf` serves the container SPA with deep-link fallback. It supplies no evidence of a host-level Nginx process. `docker-compose.prod.yml` removes database publication and replaces app ports with 127.0.0.1 mappings. The production Spring profile enables framework forwarded headers and secure cookies. Canonical Flyway migrations are V1–V3, with clean, incremental and transaction rollback tests in `FlywayMigrationLifecycleTest`. `scripts/verify-https.sh` defines actual HTTPS/redirect/routing/header/cookie checks for an approved domain. Baseline [run 46097253142](https://github.com/Edison3060/PLogIt/actions/runs/46097253142) passed the Caddy and Compose validation job with CD skipped. The historical proxy and checkout descriptions require authenticated read-only inventory. Responsible reviewer is the deployment operator.

## JR-207

**DONE** · Specify evidence for authenticated topology and release review

DEC-2026-11-29-02 identifies the expected topology, read-only evidence fields, actual repository defaults, ownership and observation rules. Files in the phase checkout and a synthetic proxy are sufficient for fixture testing. Operator-verified live topology is a separate acceptance criterion. Builder Lead reviewed the invariant against the current README and production Compose.

## JR-208

**DONE** · Exercise production Compose bindings and Caddy TLS on loopback

Ran `python3 docs/junior-execution/fixtures/session21_proxy.py positive /path/to/docker-compose /path/to/caddy` with Docker Compose v2.35.1 and Caddy v2.10.2. Compose rendered no DB port, 127.0.0.1:8090 and :8081 for the app, and TCP 80/443 and UDP 443 for Caddy. A temporary copy of the canonical Caddyfile changed only test addresses, ports, admin settings and certificate issuer. Real Caddy accepted the trusted fixture CA, routed /api/health to the API fixture and preserved its path, scheme, host and CSRF cookie. It passed through API 404, served the SPA marker and emitted 308 and the expected security headers. An untrusted CA produced a client certificate verification error. Earlier test attempts exposed a fixture string escape and a redirect to the canonical port 443. Fixed the fixture and asserted the redirect separately from the high-port TLS request. Canonical `caddy validate` and `sh -n scripts/verify-https.sh` passed. Prior [Phase 10 regression](https://github.com/Edison3060/PLogIt/actions/runs/46097253142) ran real PostgreSQL/Flyway with V1–V3, including clean, incremental and failure cases. This local fixture uses synthetic upstreams and performs no migrations or host inventory. Builder Lead reviewed.

## JR-209

**DONE** · Verify release inventory denies unsafe topology evidence

Ran `python3 docs/junior-execution/fixtures/session21_proxy.py negative /path/to/docker-compose /path/to/caddy`. The read-only fixture policy rejected three cases individually: absent console attestation, a genuinely different Git parent SHA as a stale checkout, and a real Compose render after a temporary third file added a public 5432 mapping. Expected and observed rejection reasons matched and exit was 0. No containers or database were started by these negative cases. The test harness expresses the release review rule. Live console authorization, clean checkout and network exposure still require operator evidence. The current CD workflow checks out the target SHA but does not implement this full inventory gate. Builder Lead reviewed.

## JR-210

**IN REVIEW** · Reconcile topology verification with production acceptance still open

The positive and negative loopback suites both passed when rerun, and the unchanged Caddyfile validation and HTTPS script syntax check passed. A local frontend regression on Node 24.22.3/npm 11.19.1 ran `npm ci --no-audit --no-fund`, `npm run lint`, `npm run build` and `npm test -- --run`. Build and lint passed and all 25 tests passed. The work adds tests and tracking. Main and the production workflow remain outside the patch. Authenticated production checkout, actual listeners and proxy, certificate and migration inventory, signed acceptance and release authorization are pending under DEC-2026-11-29-01 and DEC-2026-11-29-02. JR-190, JR-200 and INT-001 remain open. Independent Session 22 fixture work can proceed with production release acceptance withheld, provided current checks pass. Builder Lead signs off on the local verification only.

## Session 21 closeout

### Verification and provenance

The [push CI](https://github.com/Edison3060/PLogIt/actions/runs/46213968612) and [draft PR CI](https://github.com/Edison3060/PLogIt/actions/runs/46213978830) on `ea0f50f64944771a1e6c417070abee777dd1d7e0` passed backend/Maven PostgreSQL tests, frontend, isolated Compose and paired recovery, Caddy/Compose validation, Semgrep and Trivy. Both runs skipped production CD.

The latest recorded main run [42213981592](https://github.com/Edison3060/PLogIt/actions/runs/42213981592) at `0fce5181a2265af5b37a8621d0156eb2eace21f8` failed the blocking backend image scan and skipped CD on 2026-11-06. The November 2 fingerprint failure is historical. The operator still owns current production evidence.

The Builder Lead fetched and reviewed the pushed diff and reran all four fixture modes at `ea0f50f64944771a1e6c417070abee777dd1d7e0` with Python 3.12.14. The seven changed files are tracking documents and the two fixtures. Git diff whitespace check passed and the detached verification worktree was clean.

### Fixture commands

In a disposable, non-production checkout, install Paramiko 4.0.0 and PyYAML 6.0.3 in an isolated Python environment. Use the Linux [Drone SSH 1.8.2](https://github.com/appleboy/drone-ssh/releases/tag/v1.8.2) release selected by the pinned action, [Compose v2.35.1](https://github.com/docker/compose/releases/tag/v2.35.1) and [Caddy v2.10.2](https://github.com/caddyserver/caddy/releases/tag/v2.10.2). The downloaded Linux assets matched the release SHA-256 metadata or companion checksum. From the repo root:

```bash
python3 -W error docs/junior-execution/fixtures/session21_ssh.py positive /path/to/drone-ssh
python3 -W error docs/junior-execution/fixtures/session21_ssh.py negative /path/to/drone-ssh
python3 -W error docs/junior-execution/fixtures/session21_proxy.py positive /path/to/docker-compose /path/to/caddy
python3 -W error docs/junior-execution/fixtures/session21_proxy.py negative /path/to/docker-compose /path/to/caddy
sh -n scripts/verify-https.sh
```

### Pushed checkpoints

[JR-201](https://github.com/Edison3060/PLogIt/commit/11656068764852c56afca8c6e74430ad7b2682f1), [JR-202](https://github.com/Edison3060/PLogIt/commit/41a3a25fec5eefb2ec3f3c74f3edeaf5202a6b9b), [JR-203](https://github.com/Edison3060/PLogIt/commit/0dd85d098b9143b5ac06ddb5f3e8af6ba9d97b88), [JR-204](https://github.com/Edison3060/PLogIt/commit/b578b3fb7634bf53740ff14a08c7d7cd2abbdcbb), [JR-205](https://github.com/Edison3060/PLogIt/commit/1c71ffe6226f169d129823ec62d29ea6d9a92dc0), [JR-206](https://github.com/Edison3060/PLogIt/commit/36fa17b18d6c94e47ae2301fd4794e8456ad5b8c), [JR-207](https://github.com/Edison3060/PLogIt/commit/50f20afbf56ef9d04fb8ddf65ac202aa0a247d31), [JR-208](https://github.com/Edison3060/PLogIt/commit/3b873794a7bb6b3e00fc3e063b8e84b4389e524e), [JR-209](https://github.com/Edison3060/PLogIt/commit/349b5ac4563abe0ca6279d486c0865bb73629bca), [JR-210](https://github.com/Edison3060/PLogIt/commit/ea0f50f64944771a1e6c417070abee777dd1d7e0). [Draft stacked PR #36](https://github.com/Edison3060/PLogIt/pull/36) remains open.
