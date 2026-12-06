# Task 11. Auth use cases, tokens, and device-aware sessions

## Status
Completed.

## Goal
Implement a shared auth use-case layer, store device-aware sessions, and connect the auth logic to the HTTP and gRPC transports.

## Description
The original project requires registration, authentication, and authorization. The plan also requires `device_id`, a device name, a client type, and `last_seen_at` to support sync across clients and access revocation. This task covers only auth.

## Steps
1. Implement `register`, `login`, `refresh`, and `logout`, plus `logout-all-devices` if needed.
2. Define the format, lifetimes, and renewal rules for access and refresh tokens.
3. Store and update device-aware sessions in the database.
4. Connect the auth use cases to the HTTP auth endpoint packages in `api/` and the gRPC auth service in `internal/rpc` according to the agreed transport contracts.
5. Implement HTTP middleware and gRPC auth checks to verify the token and validate the session.
6. Write unit and integration tests for successful requests, session expiration, revoking device access, and authorization errors.

## Acceptance criteria
- [x] Users can register and authenticate over both transports.
- [x] The access and refresh token flow works consistently across HTTP and gRPC.
- [x] Each active session stores `device_id`, the device name, the client type, and `last_seen_at`.
- [x] The HTTP auth endpoint packages in `api/` and the gRPC auth service in `internal/rpc` share the same use-case layer.
- [x] Middleware and gRPC auth checks protect private methods from unauthorized access.
- [x] Tests cover the auth scenarios.
