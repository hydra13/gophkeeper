# Task 8. Configuration, server startup, and TLS-only operation

## Status
Completed.

## Goal
Implement the server startup code to load a common configuration, inject dependencies, and start both HTTP and gRPC with TLS.

## Description
With the structure and transport contracts in place, the server needs startup code that connects configuration, logging, transports, middleware, auth checks, and graceful shutdown. The plan requires TLS for all network access. Use interfaces and explicit extension points so that the application is ready for the persistence and use-case layers before their full implementations are available.

## Steps
1. Extend the configuration to cover the MVP settings for HTTP and gRPC addresses, PostgreSQL, blob storage, JWT, TLS, cryptography, and upload limits.
2. Load configuration from a file, environment variables, and flags, and validate the required settings.
3. Set up application startup in `internal/app/server.go`. Connect the logger, transports, middleware, and interfaces for future repositories and services.
4. Start the HTTP and gRPC servers and expose at least the basic service endpoints, such as a health check. Implement a shared graceful shutdown that also stops background jobs cleanly.
5. Add middleware and transport-level auth and rate-limit checks for logging, authentication, and basic protection.
6. Provide a development configuration and development TLS certificates so the server can run locally with encryption enabled.

## Acceptance criteria
- [x] One command starts the server with both HTTP and gRPC transports.
- [x] The application validates its configuration before startup.
- [x] Explicit startup code connects all external dependencies and allows substitutes until the full business logic is available.
- [x] Startup without TLS is disabled or fails with a configuration error.
- [x] The transports and background jobs shut down gracefully.
- [x] The sample configuration provides everything needed to run the MVP locally.
