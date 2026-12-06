# Task 16. CLI client in `cmd/client/cli`

## Status
Completed. Revalidation passed on 2026-03-29.

## Goal
Implement a fully functional CLI client that covers the required GophKeeper user workflows and uses the shared client core.

## Description
The CLI is the required client for the first release. Users must be able to register, log in, synchronize data, and work with secrets. The CLI must perform these operations through `pkg/client_core` without duplicating business logic.

## Steps
1. Choose a CLI framework or implement a minimal custom command structure.
2. Add the `register`, `login`, `list`, `get`, `add`, `update`, `delete`, `sync`, and `logout` commands.
3. Disable input echo for sensitive fields and handle binary files securely.
4. Add formatted output for records, sync status, conflict errors, and technical errors.
5. Use `pkg/build_info` to display the binary's version and build date.
6. Write E2E or smoke tests for the main CLI user workflows.

## Acceptance criteria
- [x] The CLI resides in `cmd/client/cli`.
- [x] The CLI supports registration, login, CRUD, sync, and logout.
- [x] Commands use the shared client core and avoid duplicating business logic.
- [x] Input echo is disabled for sensitive values.
- [x] Users can see the binary's version and build date.
- [x] E2E or smoke tests verify the main CLI workflows.
