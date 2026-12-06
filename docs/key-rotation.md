# Encryption Key Rotation

## Overview

GophKeeper uses two levels of keys for envelope encryption.

- The **master key** (`crypto.master_key` in the configuration) is a 32-byte key stored outside the database.
- Each version has a unique 32-byte **data key**. The master key encrypts the data key, and the `key_versions` table stores it in encrypted form.

Each data key goes through three states.

```
active → deprecated → retired
```

- **active** — encrypts new data and decrypts existing data.
- **deprecated** — can still decrypt data written with this key while re-encryption is in progress. New writes use the active key.
- **retired** — the key is out of use after all its data has been re-encrypted with a newer version.

## How rotation works

1. `keys.Manager.Rotate()` marks the current active key as **deprecated**.
2. It creates a new data key version and marks it as **active**.
3. All new records use the new active key.

When enabled, the `reencrypt.Job` background job finds records encrypted with deprecated keys and re-encrypts them with the current active key.

## Manual rotation

In the MVP, an operator initiates rotation by calling the `Rotate()` method on the key manager (`keys.Manager`) from server code. The MVP has no dedicated admin endpoint or built-in CLI command for rotation.

1. Check that the server is running and can connect to the database.
2. Initiate rotation using one of these methods.
   - Add a temporary call to `keys.Manager.Rotate()` in the server code and restart the server.
   - If your deployment provides an admin command in the CLI or server entry point, use it to call `Rotate()`.
3. Wait for the `reencrypt` background job to finish re-encrypting the data.
4. Call `keys.Manager.Retire(version)` for each deprecated key to mark it as `retired`.

> **MVP limitation.** Rotation requires a manual call from code. Automation is planned for after the MVP.

## Background re-encryption settings

| Parameter | Default | Description |
| --- | --- | --- |
| `batchSize` | 100 | Number of records processed per batch |
| `interval` | 30s | Time between runs |

## Incident response

### Compromised master key

Existing data keys are encrypted with the original master key. Changing the configuration and restarting the server leaves those keys wrapped with the original key. Keep it available until you have migrated the data keys and verified that the replacement can decrypt them.

1. Generate a new 32-byte master key immediately.
2. Once the data keys have been migrated, update `crypto.master_key` in the configuration.
3. Restart the server and call `keys.Manager.Rotate()` to create a new active data key.
4. Run re-encryption for all data.
5. Retire the old data keys once re-encryption is complete.

### Cannot decrypt data

1. Check that `crypto.master_key` matches the master key used to encrypt the data keys.
2. Check the key's status in `key_versions`. It must be `active` or `deprecated`.
3. Verify the integrity of `encrypted_key` and `key_nonce` in `key_versions`.
4. If the master key is lost, the data it protects cannot be recovered.

### The re-encryption job does not finish

1. Check the server logs for errors processing batches.
2. Verify that `key_versions` contains an active version.
3. Check connectivity to the database and blob storage.
4. If needed, increase `batchSize` or `interval` using the job options.
