# Task 2. Development tools and basic project commands

## Status
Completed.

## Goal
Provide a common set of commands for building, linting, testing, and generating contracts, along with a sample configuration, so later tasks follow the same conventions.

## Description
The specification sets requirements for quality, test coverage, and documentation. Before handing tasks to another model, document the shared commands, configuration files, and instructions for running the project so that the implementation stays consistent. This task sets up the development workflow. Business functionality is outside its scope.

## Steps
1. Create or update the `Makefile` to provide at least `fmt`, `lint`, `test`, `cover`, `proto`, and `build`.
2. Configure `.golangci.yml` and `.gitignore`, and set basic rules for generated files.
3. Add configuration templates to `configs/` and document the expected environment variables and flags.
4. Document a common way to run checks and build the project locally.
5. Verify that the development commands work with the initial project structure and require no undocumented manual steps.

## Acceptance criteria
- [x] The project has a common set of commands for formatting, linting, testing, measuring coverage, generating code, and building.
- [x] The configuration templates in `configs/` match the current MVP scope.
- [x] The project documents how to handle generated files and temporary artifacts.
- [x] The README or developer documentation explains how to run the main commands locally.
- [x] The development tools support the planned `server + cli`, `gRPC + HTTP`, and `TLS only` setup.
