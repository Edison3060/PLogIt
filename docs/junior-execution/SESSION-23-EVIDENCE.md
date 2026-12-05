# Session 23 verification

Phase 12 is stacked on unmerged Phase 11 at `d6fa5fcf9339fa34326af66ef9ea2c79d332a75e` ([PR #36](https://github.com/Edison3060/PLogIt/pull/36)). Per-JR outcomes are in [STEP-LOG](STEP-LOG.md#session-23-jr-221). The exact [JudgeIt source snapshot](https://github.com/Edison3060/JudgeIt/commit/3017ee22db2e53ceadbc64c96f9dee4e5a284897) was read through GitHub. The runner checks each selected source and migration blob against the pinned manifest.

## Reproduce

From a non-root checkout with Java 21, PostgreSQL 17, and a JudgeIt checkout at the pinned revision (or a materialization of the manifest files), run:

```sh
bash scripts/test-session-23-legacy-handoff.sh /path/to/JudgeIt /path/to/jars /path/to/postgresql/bin
```

Use jars for Jackson core/databind 3.1.7, Jackson annotations 2.21, Spring core/beans/context/JDBC/transaction/web 7.0.10, Commons Logging 1.3.6 and PostgreSQL JDBC 42.7.12. If using unpacked PostgreSQL packages, set `PG_SHARE` to the matching data directory. A fresh loopback cluster on port 55423 is created and removed in each run. The test compiles the actual PLogIt serializer and JudgeIt controller, guard, parser and journal. It supplies synthetic report data at the serializer boundary and invokes the consumer controller directly. No external service, production data, or shared app database is used. The PLogIt integration test separately exercises its authenticated export route.

| Serializer-produced fixture | SHA-256 | JudgeIt direct controller |
| --- | --- | --- |
| [Array-valued fields](fixtures/session-23/producer-compatible.json) | `caed844d7f2842b35f5bff91ed2d4bfc39da40d47fbbf9bb640869828221dd9f` | Accepted unchanged |
| [Nullable fields](fixtures/session-23/producer-nullable.json) | `bd07afa8df0b18a2b40ecd32863835c4e573732e58a70711a328908a14254e9c` | `INVALID_TARGETS`, zero writes |

The same serializer with array-valued targets and null tags returned `INVALID_TAGS`. The successful upload preserved one selected UUID, one omitted log, the received-file digest and the missing-attachment-bytes flag. Same-scope replay reused the batch and preserved separate audit events. The handoff script also tests malformed input, duplicate source UUIDs, replay across scopes, changed content with the same UUID, and foreign detail denial. Creating a finding in the disposable schema is an explicit separate test operation. The linked record retains the exported UUID and a different finding UUID.

## Executed results

Java 21.0.13.1 and PostgreSQL 17.12. `bash -n scripts/test-session-23-legacy-handoff.sh` and the full runner exited 0. An earlier scratch attempt used a Unix socket path unavailable in the environment and was corrected to a TCP-only disposable listener. The scratch Java compiler invocation also initially rejected a wildcard classpath. The committed runner supplies an explicit jar list. Local full Maven dependency resolution failed through direct DNS and remained in dependency resolution through a loopback mirror. Independent GitHub CI is the full PLogIt regression.

Protected JudgeIt HTTP, production issuer/tenant binding, privacy approval, handling of nullable legacy fields and phase acceptance remain open. INT-001 stays provisional. No runtime application or production migration changed.


## Session 23 closeout

[Push CI 46339316327](https://github.com/Edison3060/PLogIt/actions/runs/46339316327) and [stacked PR CI 46339321888](https://github.com/Edison3060/PLogIt/actions/runs/46339321888) completed successfully against the assessed change head `954194f23c693fd9309aa179ab01cf36680841e0`. Maven `mvn -B clean verify` passed all 170 backend tests on Java 21 and PostgreSQL 16.16, including all 18 export tests, with zero failures, errors or skips. Frontend lint, build and 25 tests passed. Isolated Compose liveness and failure probes, HTTPS health and paired data/media recovery, production proxy validation, Semgrep and all blocking Trivy filesystem and final image checks passed. Production CD was skipped.

The initial Semgrep finding in the disposable harness was corrected with fixed SQL and a JDBC search path. The real serializer-to-controller replay passed again with the same checked-in file digests. The controller selects the next increment after persistence.

**READY WITH PROVISIONAL INTEGRATION** for independent Session 24 (JR-231–JR-240) on `work/plogit-phase-12`. Phase 11 acceptance and production approval remain open. INT-001 remains provisional for exact nullable legacy inputs, protected JudgeIt HTTP, trusted scope and privacy sign-off. [Phase 12 PR #37](https://github.com/Edison3060/PLogIt/pull/37) remains draft and stacked above unmerged #36. Stop before JR-231.
