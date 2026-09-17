# Data Integrity and Recovery

Predict Edge research depends on preserving exactly which data and code produced a result.

## Known-Good Backups

Before production source changes, create a timestamped rollback copy. Record checksums for important baselines when appropriate.

## Frozen Datasets

A research dataset should be frozen before a benchmark run. Record:

- export timestamp
- Live History count
- ETH reference count
- controlled target counts
- SHA-256 checksum
- script/version used

Do not silently replace a frozen dataset after results have been reported.

## Browser Storage Protection

Do not clear or compact browser history merely to troubleshoot a display problem. First determine whether the underlying Local Storage records still exist.

Browser storage is origin-specific. Opening the scanner under a different hostname can make a populated dataset appear missing even when it remains intact under the original origin.

## External Archive Integrity

The archive writer uses deterministic payload hashing to identify exact duplicates. It is supplemental preservation, not a transactional queue.

If the writer is unavailable, browser capture can continue, but missed archive submissions are not automatically backfilled by the current implementation.

## Synthetic Tests

Synthetic records and development tests must be isolated from genuine research data. They must never be included in training or validation.

## Recovery Principle

When something appears wrong:

1. Stop making destructive changes.
2. Verify the active source and browser origin.
3. Check storage before clearing anything.
4. Preserve a backup.
5. Use read-only diagnostics first.
6. Restore only from a verified known-good source when necessary.

## Public Repository Hygiene

Do not publish captured trading history, frozen private datasets, machine-specific paths, browser profiles, LAN addresses, local archive locations, credentials, or backup artifacts unless they have been deliberately sanitized and approved for publication.
