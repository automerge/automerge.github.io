---
title: Storage
template: docs
---

When you edit a document through a `Repo` backed by
[Subduction](/docs/reference/subduction/), every change is persisted locally —
for example in IndexedDB in the browser or SQLite in Node.js — and survives
restarts and offline editing. This page explains how Subduction represents
documents on disk and how it keeps storage compact and safe when multiple tabs
or processes share the same store.

## Sedimentrees: Commits and Fragments

In `automerge-repo` V3, documents are stored and synchronized as
[sedimentrees](https://github.com/inkandswitch/subduction/blob/main/design/sedimentree.md).
Rather than rewriting an entire document snapshot on every edit or requiring
sync servers to parse the full Automerge commit graph, a sedimentree represents
a document's history as two kinds of content-addressed records:

- **Loose commits:** individual changes (or small batches) written incrementally
  as edits happen. Writing a change only appends a small record to storage.
- **Fragments:** compacted chunks that cover a span of the commit graph between
  a head commit and a set of boundary commits. As a document grows, clients
  periodically compact older loose commits into fragments so loading and syncing
  the document stays fast and space-efficient.

Each record carries lightweight graph metadata (commit hashes, parents, and
boundary checkpoints) alongside an opaque binary blob. Because sync servers only
inspect this metadata, they can reconcile and relay documents without loading
the Automerge document into memory — and even when the blobs are end-to-end
encrypted.

## Key Layout and Safe Concurrency

Subduction persists sedimentree records in a pluggable key/value
[`StorageAdapter`](/docs/reference/subduction/storage/) where keys are ASCII
strings and values are opaque `Uint8Array` blobs.

Multiple `Repo` instances (such as several browser tabs pointing at the same
IndexedDB database, or multiple Node.js processes opening the same SQLite file)
can safely share one storage backend:

- **Versioned store layout:** a top-level `subduction/version` key points at the
  active schema root (`subduction/v1/<nonce>/...`). If two processes initialize
  an empty store concurrently, they race via `compareAndSwap` on the version key
  so only one layout becomes authoritative.
- **Per-document incarnations:** each document has an incarnation ID stored
  under `<root>ids/<treeId>`, and its commits and fragments live under
  `<root>trees/<treeId>/<incarnation>/...`.
- **Merging concurrent creates:** when creating a document, Subduction attempts
  a `compareAndSwap` on `ids/<treeId>` from `null` to a fresh incarnation ID. If
  two processes create the same document ID at once, the loser adopts the
  winner's incarnation and writes its commits there so both histories merge
  cleanly.
- **Fencing deletes against concurrent writes:** deleting a document atomically
  swaps `ids/<treeId>` from the current incarnation back to `null` before
  removing its records. Writers verify the incarnation ID after writing and
  reject if it changed, preventing torn reads or acknowledged writes from
  straddling a deletion.

Note that sharing storage does not automatically push live UI updates between
tabs — to sync live edits between browser tabs or workers, add a
[`MessageChannelNetworkAdapter`](/docs/reference/subduction/networking/#messagechannel)
(or connect both tabs to a sync server). Even without a live channel, edits
written by different tabs to shared storage are merged automatically on reload.

## The `StorageAdapter` Interface

To support the layout and concurrency guarantees above, Subduction asks storage
adapters for consistent prefix reads, atomic batches, and single-key
compare-and-swap:

```typescript
export interface StorageAdapter {
  loadMany(keys: readonly string[]): Promise<(Uint8Array | undefined)[]>
  loadPrefix(prefix: string): Promise<[key: string, data: Uint8Array][]>
  list(prefix: string): Promise<string[]>
  compareAndSwap(
    key: string,
    expected: Uint8Array | null,
    replacement: Uint8Array | null
  ): Promise<boolean>
  saveBatch(entries: readonly [key: string, data: Uint8Array][]): Promise<void>
  removeBatch(keys: readonly string[]): Promise<void>
  removeRange(prefix: string): Promise<void>
}
```

See [Subduction: Storage](/docs/reference/subduction/storage/) for the built-in
IndexedDB, SQLite, and in-memory adapters and full contract notes.
