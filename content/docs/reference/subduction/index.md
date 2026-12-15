---
title: Subduction
template: docs
---

Subduction is a `SedimentreeBackend` for `automerge-repo`. That is, it's a sync
protocol designed to synchronize any kind of CRDT, provided that CRDT can be
expressed as a commit graph. The reason it is useful for automerge is twofold

- It performs very little computation on the commit graph and so it makes for a
  very scalable sync server
- It is agnostic to the contents of the commit graph and so can sync end-to-end
  encrypted data

In the context of `automerge-repo` you primarily interact with subduction via
the `@automerge/automerge-repo-subduction` package and associated
`@automerge/automerge-repo-subduction-network-*` and `@automerge/automerge-repo-subduction-storage-*`
packages which implement storage and network adapters respectively.

## Quick Start

First off install dependencies

```bash
npm install @automerge/automerge-repo \
    @automerge/automerge-repo-subduction \
    @automerge/automerge-repo-subduction-network-websocket \
    @automerge/automerge-repo-subduction-storage-indexeddb
```

Now set up a repo.

```typescript
import { Repo } from "@automerge/automerge-repo"
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb"
import { WebSocketNetworkAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const repo = new Repo({
  backend: new SubductionBackend({
    network: [new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com")],
    storage: new IndexedDBStorageAdapter(),
  }),
})
```

For bundler setup or manual WASM initialization (`/slim` entrypoints), see [Library Initialization](/docs/reference/library-initialization/).

## Configuration

`new SubductionBackend(options)` accepts the following options:

| Option | Default | Notes |
| --- | --- | --- |
| `storage` | *required* | A [storage adapter](/docs/reference/subduction/storage/). |
| `network` | `[]` | Initial [network adapters](/docs/reference/subduction/networking/), owned by the backend. Adapters can also be added or removed later with `addNetworkAdapter()` and `removeNetworkAdapter()`. |
| `signer` | New in-memory Ed25519 identity | Signs records and peer handshakes (`backend.signer()`, `backend.peerId`). Pass a persistent signer if the peer's identity must survive restarts. |
| `syncTimeoutMilliseconds` | `30_000` (30 s) | Deadline for individual sync requests. |
| `mintDocumentId` | 16 random + 16 zero bytes | Custom 32-byte document ID generator for `repo.create()`. |
| `syncPolicy` | Everything syncs | Controls which documents sync with which peers. See [Sync Policy](/docs/reference/subduction/sync-policy/). |

## Lifecycle

### Startup & Peer Identity

A `SubductionBackend` has a `PeerId` which is an Ed25519 verifying (public)
key. By default the key is an ephemeral one generated from an in-memory signing
key, but if you pass a `Signer` to the constructor then it will use that
signer's key. This key is used to authenticate connections to remote instances
of subduction.

When a `SubductionBackend` starts up it calls `start()` on any network adapters
that were passed to the constructor.

### Shutdown

The repo will automatically gracefully shut down the subduction instance when
you call `await repo.shutdown()`, after which you should call
`await storage.close()`. A standalone backend can be independently shut down by
calling `await backend.close()` and then `await storage.close()`.
