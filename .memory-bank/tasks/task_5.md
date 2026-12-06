# Task 5. HTTP auth endpoints in `api/`

## Status
Completed.

## Goal
Define endpoint-first HTTP contracts and handler skeletons for `register`, `login`, `refresh`, and `logout`.

## Description
The plan calls for an independent HTTP transport and rules out a gateway over gRPC. Each auth endpoint needs a separate package with request and response DTOs, error mappings, and a test skeleton consistent with the models and gRPC contracts.

## Steps
1. Create the `api/auth_register_v1_post`, `api/auth_login_v1_post`, `api/auth_refresh_v1_post`, and `api/auth_logout_v1_post` packages.
2. Add `handler.go`, `handler_test.go`, and a `mocks/` directory to each package.
3. Define request and response DTOs and input validation rules.
4. Document the HTTP status codes and how business errors map to transport responses.
5. Define a common way to inject dependencies into endpoint-first packages without a shared monolithic handler layer.
6. Add unit tests for successful requests, validation errors, and unauthorized access.

## Acceptance criteria
- [x] Each auth endpoint has its own package in `internal/api/`.
- [x] Every endpoint package contains `handler.go`, `handler_test.go`, and `mocks/`.
- [x] DTOs and error mappings are consistent with the models and gRPC auth contracts.
- [x] Each package can be implemented independently, with no hidden shared dependencies.
- [x] Basic unit tests cover successful and failed auth scenarios.
