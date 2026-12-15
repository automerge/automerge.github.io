---
title: Repositories
template: docs
---

`@automerge/automerge` provides a JSON-like CRDT, a compact storage format, and
a sync protocol, but this still leaves a lot of plumbing to do to use it in an
application. [`@automerge/automerge-repo`](https://www.npmjs.com/package/@automerge/automerge-repo)
is that plumbing.

The entry point for an `automerge-repo` application is to create a `Repo`,
passing it a **backend** that handles persistence and synchronization. Most
applications use [`SubductionBackend`](/docs/reference/subduction/), which pairs
a [storage adapter](/docs/reference/subduction/storage/) with zero or more
[network adapters](/docs/reference/subduction/networking/):

```typescript
import { Repo } from "@automerge/automerge-repo"
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb"
import { WebSocketNetworkAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const storage = new IndexedDBStorageAdapter()
const backend = new SubductionBackend({
  storage,
  network: [
    new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com"),
  ],
})

const repo = new Repo({ backend })
```

Calling `new Repo()` with no `backend` uses an in-memory `MemoryBackend`, which
is useful for tests and throwaway peers (nothing survives process exit or syncs
over a network).

A `Repo` is a little like a database: it lets you create, load, and observe
[`DocHandle`](/docs/reference/repositories/dochandles/)s. Once you have a
`DocHandle`, you can make changes to it and listen for updates received from
other peers:

```typescript
const handle = await repo.create({ text: "" })

// Make a change and persist/sync it to connected peers
await handle.change(d => {
  d.text = "hello world"
})

// Listen for local and remote changes
handle.on("change", ({ doc }) => {
  console.log("new text is", doc.text)
})
```

Any changes you make — or receive from peers — are stored and synchronized
through the repo's backend.

## Core `Repo` API

### Document lifecycle

- `await repo.create<T>(initialValue?)`: creates a new document and resolves
  once it is stored locally.
- `repo.query<T>(id)`: returns a `DocumentQuery` for observing a document as it
  loads or arrives later from peers (recommended for apps — see
  [DocHandles](/docs/reference/repositories/dochandles/)).
- `await repo.find<T>(id, { signal }?)`: loads a document locally or from peers,
  rejecting if it is unavailable, fails, or is aborted.
- `await repo.import<T>(binary, { docId }?)`: imports an `Automerge.save()`
  binary (merging into `docId` if it already exists).
- `await repo.export(id)`: exports a document as an Automerge binary.
- `await repo.clone(handle)`: copies a document and its history under a new ID.
- `await repo.delete(id)`: deletes the local copy of a document (*does not
  delete it on other peers*).
- `await repo.removeFromCache(id)`: flushes pending writes and unloads the
  document from memory without deleting it from storage.
- `repo.metrics()`: per-document op and change counts.

Where methods accept `id`, you can pass either a document ID or an Automerge URL
(including heads or a [sub-handle](/docs/reference/repositories/sub-handles/)
path).

### Flushing and shutting down

- `await repo.flush(ids?)`: waits until pending writes are persisted locally,
  rejecting if any write has failed.
- `await repo.shutdown()`: flushes pending writes and closes the backend (logs
  errors rather than rejecting — call `await repo.flush()` first if you need to
  catch write failures). Afterwards, close your storage adapter with
  `await storage.close()`.

### Events

```typescript
repo.on("document", ({ handle }) => {})
```

- `document` `{ handle }`: fired once per load when a document is created,
  imported, or loaded.
- `delete-document` `{ documentId }`: fired when a document is deleted locally.
- `unavailable-document` `{ documentId }`: fired when a document could not be
  found locally or on connected peers (it may still arrive later).

### Identity: `repo.id` vs. `backend.peerId`

Each `Repo` has a `repo.id` (a random UUID unless set via `new Repo({ id })`),
which distinguishes individual `Repo` instances (such as separate browser tabs)
and is not authenticated. Network peer authentication belongs to the backend
(`backend.peerId`, Subduction's Ed25519 verifying key), which multiple `Repo`
instances may share.

## Extensibility

`Repo` talks to its backend through a minimal `SedimentreeBackend` interface,
which enables two extension points without forking `automerge-repo`:

- **Handle extensions:** backends can attach additional typed methods and events
  to every `DocHandle` (for example, `SubductionBackend` adds
  [ephemeral messaging](/docs/reference/repositories/ephemeral/)). Use
  `HandleOf<typeof repo, T>` in TypeScript to name extended handle types, or use
  the factories in [Framework Bindings](/docs/reference/repositories/framework-bindings/).
- **Custom document types:** Automerge is the default document type, but
  `defineDocType` lets you sync other CRDTs or data structures that can be
  represented as a sedimentree by passing `{ docType }` to `create`, `find`,
  and `query`.
