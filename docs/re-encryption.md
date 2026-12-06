# Data Re-encryption

## Overview

After key rotation, some records are still encrypted with deprecated keys. When enabled, the `reencrypt.Job` background job finds these records and re-encrypts them with the current active key.

## How the job works

1. The job runs at a configurable interval. The default is 30 seconds.
2. It calls `keys.Manager.EnsureActive()` to get the current active key.
3. It fetches a batch of records whose `key_version` differs from the active version.
4. It processes each record according to its type.
   - For a `binary` record, it reads the blob, decrypts it with the old key, encrypts it with the new key, and saves it.
   - For other record types, it changes only the `key_version`. The record update handles payload re-encryption.
   - For both cases, it writes the new `key_version` to the record in the database.
5. It repeats the batch process until no records are left to re-encrypt.

## Data structure

The `key_versions` table stores the following fields.

| Column | Type | Description |
| --- | --- | --- |
| `id` | BIGSERIAL | Primary key |
| `version` | BIGINT | Sequential version number (UNIQUE) |
| `status` | TEXT | `active`, `deprecated`, or `retired` |
| `encrypted_key` | BYTEA | Data key encrypted with the master key |
| `key_nonce` | BYTEA | Nonce used to decrypt the data key |
| `created_at` | TIMESTAMPTZ | Time the key was created |
| `deprecated_at` | TIMESTAMPTZ | Time the key was deprecated (nullable) |
| `retired_at` | TIMESTAMPTZ | Time the key was retired (nullable) |

## Ciphertext format

The ciphertext starts with the `GK1` prefix, followed by a 12-byte nonce and the AES-256-GCM ciphertext. The prefix distinguishes encrypted payloads from legacy data.

## Monitoring

1. List the deprecated key versions.

   ```sql
   SELECT version, status, deprecated_at FROM key_versions WHERE status = 'deprecated';
   ```

2. Count the records waiting for re-encryption.

   ```sql
   SELECT COUNT(*) FROM records r
   WHERE r.key_version != (SELECT version FROM key_versions WHERE status = 'active' LIMIT 1);
   ```

3. Once re-encryption is complete, call `keys.Manager.Retire(version)` to retire each deprecated key.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The job does not process records | Check for an active key in `key_versions`. |
| Blob decryption fails | Verify the master key in the configuration. |
| Re-encryption is slow | Increase `batchSize` using the `WithBatchSize` option. |
| A blob file is missing | Check the path in `blob.path` and verify the integrity of blob storage. |
