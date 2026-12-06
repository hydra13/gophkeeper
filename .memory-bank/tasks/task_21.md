# Task 21. Fail-fast server bootstrap without stub mode

## Status
Completed.

## Goal
Remove the unsafe stub-based startup mode and make server bootstrap fail fast so that a missing database, failed migrations, or critical infrastructure failures cause the process to exit with a clear error.

## Description
A server that appears to have started successfully while running on stubs is especially dangerous for a password manager because it cannot store or synchronize data reliably. The bootstrap code currently has such paths for an empty DSN, an unavailable database, and failed migrations. Make startup predictable by terminating the process with a clear error, logs, and an exit code when a critical infrastructure problem occurs. Document and test this behavior explicitly.

## Steps
1. Find every bootstrap path that switches the server to `stub deps` or otherwise masks a critical infrastructure error.
2. Identify the dependencies required for server startup in production and development, and document them as fail-fast requirements.
3. Update `cmd/server` and its bootstrap code to stop startup with a clear message when the DSN is empty, the database connection fails, or a migration fails.
4. Ensure health and readiness checks cannot return a false positive when the persistence layer is uninitialized.
5. Update the runbook or README if startup now requires more explicit infrastructure setup.
6. Add tests for bootstrap and startup failure scenarios.

## Acceptance criteria
- [x] The server cannot start in stub mode if the required DSN or another critical infrastructure dependency is missing.
- [x] If the database connection fails, the startup process exits with a nonzero code and a diagnostic message explaining what happened.
- [x] If a migration fails, the server stops before starting the transport layers or presenting itself as ready.
- [x] No bootstrap path masks a critical persistence error by switching to a working configuration with `stub deps`.
- [x] The server startup documentation describes fail-fast behavior and makes no promise of an automatic fallback to degraded mode.
- [x] Automated tests or bootstrap checks cover an empty DSN, database failure, and migration failure.
- [x] Health and readiness checks reflect the new bootstrap behavior and report the service as unready when critical dependencies are uninitialized.
