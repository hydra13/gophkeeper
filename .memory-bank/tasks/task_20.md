# Task 20. Align the CLI with the TLS-only server and make the quick start reproducible

## Status
Completed. The follow-up check passed on 2026-03-30.

## Goal
Align the default address and TLS configuration for the CLI and server with the quick start so users can follow the documented startup procedure without undocumented manual adjustments.

## Description
The CLI currently defaults to a different address and can connect without TLS, while the server starts only with TLS. This makes the secure startup procedure described in the project concept and README ambiguous and prone to failure in practice. Align the defaults, the way users supply the development certificate, and the quick start documentation so users can start the local environment, register, log in, and work with data right away.

## Steps
1. Define the standard addresses, certificates, and environment variables for local startup in development and in the quick start.
2. Make the default CLI address match the actual server address. If a different address is needed, explicitly keep both values in sync through configuration and documentation.
3. Remove the implicit insecure connection path from the standard CLI workflow and support loading the TLS certificate or CA for connecting to the TLS-only server.
4. Make the development workflow convenient by including a development certificate bundle in the repository or providing clear instructions for generating a certificate and passing it to the CLI.
5. Recheck the bootstrap and CLI commands in the README and other runbooks to ensure the quick start is complete and self-contained.
6. Add smoke and integration coverage for a successful CLI connection to the local server over TLS using the documented procedure and for the expected error with an invalid TLS configuration.

## Acceptance criteria
- [x] The CLI defaults to the documented gRPC endpoint that the server actually listens on in the basic local setup.
- [x] The main CLI connection path uses TLS exclusively. Switching to `insecure` requires an explicit choice of development mode.
- [x] Users can follow the documented quick start without hidden steps and complete the `register/login/add/list` workflow in the CLI.
- [x] The CLI certificate or trust bundle path is either configured by default or clearly documented and required in the startup examples.
- [x] TLS configuration errors produce clear messages that identify the problem without misclassifying it as a different network or domain error.
- [x] The README, runbooks, and CLI help agree on ports, addresses, TLS mode, and required startup parameters.
- [x] Automated checks confirm that the CLI connects over TLS with the documented configuration and fails to connect without the correct certificate.
