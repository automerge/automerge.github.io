---
title: Storage
template: docs
---

Subduction requires storage to store document data in. This is represented by
the `StorageAdapter` interface which is passed as a constructor argument to
`Subduction`.

Storage backends are designed to be safe to share amongst concurrent instances
of `Repo` but also have a reasonably simple interface so that they can be 
implemented across diverse backends.

## IndexedDB (Browser)

Install `@automerge/automerge-repo-subduction-storage-indexeddb`


```typescript
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb"

const storage = new IndexedDBStorageAdapter()
const backend = new SubductionBackend({ storage })

// On teardown (after repo.shutdown()):
await storage.close()
```

## SQLite (Node.js)

Install `@automerge/automerge-repo-subduction-storage-sqlite`. It uses Node's
built-in `node:sqlite` in a worker thread (Node 22.13+ / 23.4+) so database I/O
doesn't block the event loop, and creates any missing parent directories on
first use.

```typescript
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { SQLiteStorageAdapter } from "@automerge/automerge-repo-subduction-storage-sqlite"

const storage = new SQLiteStorageAdapter("./repo.sqlite")
const backend = new SubductionBackend({ storage })

// On teardown (after repo.shutdown()):
await storage.close()
```

## In-Memory (Testing)

```typescript
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { DummySubductionStorageAdapter } from "@automerge/automerge-repo-subduction/helpers/DummySubductionStorageAdapter.js"

const backend = new SubductionBackend({
  storage: new DummySubductionStorageAdapter(),
})
```

## Custom Storage Adapters

The `StorageAdapter` interface is designed to be reasonably generic so that a
wide variety of backends can implement it. Roughly speaking it is a key/value
store with range queries and an atomic compare-and-swap operation. It looks 
like this:

```typescript
export interface StorageAdapter {
  /** One consistent read, in input order; missing values are `undefined`. */
  loadMany(keys: readonly string[]): Promise<(Uint8Array | undefined)[]>

  /** Sorted entries whose key starts with `prefix`, from one consistent read. */
  loadPrefix(prefix: string): Promise<[key: string, data: Uint8Array][]>

  /** Sorted full keys beginning with `prefix`. */
  list(prefix: string): Promise<string[]>

  /** Atomically compare a key's bytes and replace them, across all connections.
   * `null` means absence (delete for replacement), distinct from empty bytes.
   * Return false without writing on mismatch; reject on storage failure.
   * Snapshot both inputs before returning control to the caller. */
  compareAndSwap(
    key: string,
    expected: Uint8Array | null,
    replacement: Uint8Array | null
  ): Promise<boolean>

  /** All entries become visible together, or none do; each replaces its key. */
  saveBatch(entries: readonly [key: string, data: Uint8Array][]): Promise<void>

  /** Removes every key, or none; missing keys are ignored. */
  removeBatch(keys: readonly string[]): Promise<void>

  /** Atomically remove keys with this prefix (all keys if empty). */
  removeRange(prefix: string): Promise<void>
}
```
