# Task 17. Testing and CI

## Status
Completed. Revalidation passed on 2026-03-30, and all acceptance criteria were met.

## Goal
Make the project reliable by covering critical components with unit, integration, and E2E tests, reaching the coverage target, and automating checks in CI.

## Description
The specification requires at least 70% test coverage. The project also needs reliable automated checks for transport contracts, migrations, sync, uploads, TLS, and CLI smoke scenarios. This task reinforces the quality of the implemented MVP while preserving the product scope.

## Steps
1. Prepare a test matrix for the domain, authentication, CRUD, uploads, sync, TLS, migrations, key rotation, and the CLI.
2. Add unit, integration, and E2E tests to bring coverage up to the target of at least 70%.
3. Configure a CI pipeline for `fmt`, `lint`, `test`, and `cover` checks, proto generation, and a CLI build smoke test.
4. Add automated checks to verify that the gRPC and HTTP transport layers behave consistently in the required scenarios.
5. Ensure the main CI pipeline does not treat the post-MVP `desktop` and `web` placeholders as finished products.

## Acceptance criteria
- [x] Overall project coverage meets the minimum requirement of 70%.
- [x] CI automatically runs linters, tests, coverage checks, and contract generation.
- [x] A test matrix covers the domain, authentication, CRUD, uploads, sync, TLS, and key rotation.
- [x] The CLI build smoke test requires `./bin/gophkeeper version` to exit successfully.
- [x] Post-MVP placeholders do not impose the CI requirements of finished clients.
- [x] To check transport contract parity, `tests/transport_parity_test.go` includes a table of HTTP/gRPC scenarios with an automated completeness check.
- [x] E2E scenarios are documented as post-MVP work, outside the scope of task_17.
