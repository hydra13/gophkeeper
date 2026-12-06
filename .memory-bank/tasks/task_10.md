# Task 10. Cryptography, key management, and re-encryption

## Status
Completed.

## Goal
Implement server-side data encryption using `master-key + versioned data keys`, secure password storage, and managed key rotation with background re-encryption.

## Description
The plan requires these features in the MVP and rules out deferring them as technical debt. The server must encrypt payloads, manage the `key_version` lifecycle (`active/deprecated/retired`), and gradually re-encrypt older data while the service stays online.

## Steps
1. Choose and document how to encrypt payloads and hash passwords.
2. Implement `encrypt/decrypt` services that use `key_version`.
3. Implement `key_manager` to issue, activate, deprecate, and retire versions of data keys protected by the master key.
4. Associate each record with its `key_version` and keep older data readable after rotation.
5. Implement an idempotent background job that re-encrypts older records in batches using the current key.
6. Write unit and integration tests for encryption, key rotation, reading older data, and re-encryption.

## Acceptance criteria
- [x] User passwords are stored only as hashes.
- [x] The server encrypts payloads and associates them with a `key_version`.
- [x] Key versions follow a lifecycle with the states `active`, `deprecated`, and `retired`.
- [x] A job re-encrypts older data in batches.
- [x] After rotation, existing records remain readable, and new records use the active key.
- [x] Tests verify the cryptographic behavior.
