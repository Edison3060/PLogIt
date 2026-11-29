# PLogIt Session 21 evidence

Phase 11 starts on unmerged Phase 10 at `b0967914dffd55ca2864ce556d66acecf9b73431`. Scope is JR-201–JR-210. Production authorization remains pending.

## JR-201

**IN REVIEW** · Inventory SSH host trust and CD ownership

The Builder Lead inspected `.github/workflows/ci.yml`, the current README, Phase 10 evidence and the November 2 suite and product rebaseline at the Phase 10 source baseline. The Actions `deploy` job waits for backend, frontend, Semgrep, Trivy, proxy and Compose. It runs only on `refs/heads/main`, rejects missing or malformed `PROD_SSH_HOST_FINGERPRINT` and passes the value as the pinned SSH action's `fingerprint` input. The shell fetches main and checks out the supplied `DEPLOY_SHA` before Compose. [Baseline CI](https://github.com/Edison3060/PLogIt/actions/runs/46097253142) reported six validation jobs successful and CD skipped. The historic deployment write-up does not establish current identity. The deployment operator owns authenticated console attestation and the repository maintainer owns the Actions secret. The exact host key presented for the configured endpoint, console authority and maintainer sign-off are pending.

## JR-202

**DONE** · Specify SSH host trust evidence and approval

DEC-2026-11-29-01 records the SHA-256 input format, independent console and hosted secret binding, safe comparison, owners and approval boundary. Review checked the source guard, the pinned action's input and checkout gating. The specification is complete. Production trust remains open.
