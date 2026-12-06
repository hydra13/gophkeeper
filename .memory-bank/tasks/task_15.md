# Task 15. Shared client core and local cache

## Status
Completed. Revalidation passed on 2026-03-29, the findings were resolved, and all acceptance criteria were met.

## Goal
Create a shared client layer for the CLI that provides an API client, authentication flow, sync engine, local cache, and management of pending operations independently of any specific UI.

## Description
The client must avoid direct access to the transport and local storage. Design `pkg/client_core` for the current CLI and a possible future `desktop` client. Defer `web`-specific design because the plan calls for separate security work for the web client.

## Steps
1. Design the `pkg/api_client`, `pkg/client_core`, and `pkg/cache` packages with clear responsibilities.
2. Implement client transport adapters so the transport can be replaced without rewriting the client use-case layer. The CLI MVP may use a single default transport.
3. Add the application-level methods `Login`, `ListRecords`, `GetRecord`, `SaveRecord`, `DeleteRecord`, and `SyncNow` to the client core.
4. Implement a local cache for metadata, payloads, pending operations, and the state of unfinished uploads and downloads.
5. Support offline use and resend changes when connectivity is restored.
6. Cover the shared client core with unit tests and scenarios for offline use and resynchronization.

## Acceptance criteria
- [x] The CLI uses `pkg/client_core` and never accesses the transport or repositories directly.
- [x] The local cache supports metadata, payloads, pending operations, and upload and download state.
- [x] The shared client core is independent of any specific UI.
- [x] The layer targets the CLI MVP and defers web-specific design decisions.
- [x] Tests cover offline use, retries when sending changes, and recovery of uploads and downloads.
- [x] The boundaries between `api_client`, `client_core`, and `cache` are documented, and the code respects them.
