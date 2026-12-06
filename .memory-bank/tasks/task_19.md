# Task 19. CLI metadata support for all record types

## Status
Completed. The follow-up check passed on 2026-03-30.

## Goal
Close the gap with the specification by letting CLI users set, change, and view arbitrary text metadata for all supported record types.

## Description
The domain model, transport, and server currently support the `Metadata` field, but the main CLI workflow does not let users supply it when creating or updating records. This falls short of the original password manager design, which requires every record to store its payload along with additional text metadata. This task must close the gap in the user experience, CLI contracts, and test coverage while preserving existing workflows for supported record types.

## Steps
1. Review the current `add`, `update`, `list`, and `get` commands and determine where users should supply metadata through a flag, a separate argument, or interactive input.
2. Give CLI users an explicit, consistent way to supply metadata when creating records and updating existing ones.
3. Handle empty metadata and explicit clearing correctly, and preserve long or multiline text values exactly.
4. Verify that metadata reaches the server through `clientcore` and the API client and is preserved during sync, list, and get operations.
5. Update CLI help, usage text, and documentation to explain how to set and change metadata.
6. Add unit, smoke, and E2E tests for creating, updating, reading, and clearing metadata.

## Acceptance criteria
- [x] The CLI command for creating records lets users explicitly supply `metadata` for every supported record type.
- [x] The CLI command for updating records lets users change existing `metadata` without changing other fields.
- [x] Users can explicitly clear `metadata`. After saving and retrieving the record, the field is empty and contains none of its previous data.
- [x] In `get` and other record views, the CLI displays `metadata` consistently and preserves its formatting.
- [x] The `metadata` value reaches the server and returns intact in an end-to-end scenario.
- [x] Existing CLI workflows that omit `metadata` continue to work without requiring the new parameter.
- [x] The `--help` text, README, or other user documentation has been updated for CLI commands that now support the new way of working with `metadata`.
- [x] Automated tests separately verify creating a record with `metadata`, updating `metadata`, clearing `metadata`, and backward compatibility for the workflow without `metadata`.
