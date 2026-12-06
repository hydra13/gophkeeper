# Task 18. Documentation and MVP release

## Status
Completed. Revalidation passed on 2026-03-30, and all acceptance criteria were met.

## Goal
Prepare the project for the MVP release by updating the documentation, describing operational procedures, and defining the actual scope of the first release.

## Description
Even with the code complete, the project can only meet the original specification if it documents exported entities, explains how to run the project, and explicitly defines its scope. This task completes the backlog and makes the project ready to hand over, build, and maintain.

## Steps
1. Update `README.md` and the architecture documentation to cover the actual MVP scope, including `server + cli`, `gRPC + HTTP`, `TLS only`, sync, chunked uploads, and server-side encryption.
2. Document how to start the local environment, apply migrations, configure development TLS, and run a basic smoke test.
3. Prepare operational documentation for key rotation, re-encryption, and handling key-related incidents.
4. Verify that exported packages, types, and functions are documented.
5. Explicitly record that `desktop`, `web`, OTP, TUI, and import/export are outside the MVP and belong in the backlog.
6. Conduct a final release readiness review using the quality, security, and documentation checklist.

## Acceptance criteria
- [x] The documentation reflects the actual MVP scope and clearly distinguishes post-MVP functionality from delivered features.
- [x] The documentation covers local startup, migrations, TLS configuration, and a basic smoke test.
- [x] Exported packages and types are documented.
- [x] Operational instructions cover key rotation and re-encryption.
- [x] The documentation explicitly states what the MVP includes and what is in the backlog.
- [x] The final release readiness review is complete.
