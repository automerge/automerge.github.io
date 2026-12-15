---
title: Sync Policy
template: docs
---

By default, `SubductionBackend` syncs every document with every connected peer.
To restrict which documents sync with which peers — or to change permissions
dynamically at runtime — pass a `syncPolicy` function to `SubductionBackend`.
The `syncPolicy` function returns a signal-shaped thing, which means it can
update dynamically in response to the application (e.g. when permission is
granted by some interaction with the UI):

```typescript
import { SubductionBackend, syncRule, syncAll } from "@automerge/automerge-repo-subduction"

const backend = new SubductionBackend({
  storage,
  network: [adapter],
  syncPolicy: (documentId, peerId) => {
    // Return a SyncRuleSignal (or Promise<SyncRuleSignal>)
    return syncRule(syncAll)
  },
})
```

`syncPolicy(documentId, peerId)` receives:

- `documentId`: the document's 32-byte lowercase hex sedimentree ID.
- `peerId`: the remote peer's lowercase hex verifying key (the same format as
  `backend.peerId`).

It returns a `SyncRuleSignal` (or a `Promise<SyncRuleSignal>`). Subduction keeps
and subscribes to the returned signal while the document is open; checks for
unopened documents may call `syncPolicy` again.

## Rules: `access` and `announce`

Each signal holds a `SyncRule`:

```typescript
export interface SyncRule {
  readonly access: boolean
  readonly announce?: boolean
}
```

- **`access`**: whether this peer may read, write, and exchange ephemeral
  messages for the document. When `access` is `false`, nothing about the
  document moves in either direction.
- **`announce`** *(optional)*: overrides whether this backend initiates sync
  rounds with the peer for this document (requires `access: true`):
  - **Omitted (`undefined`)**: uses connection direction — peers you dialed
    outbound are treated as upstream (we initiate sync with them), while inbound
    peers are not announced to unless they ask.
  - **`true`**: proactively initiate sync rounds with this peer (even if they
    connected inbound).
  - **`false`**: do not initiate sync rounds with this peer, but still answer
    its requests and push updates once it has asked for the document.

`syncAll` is exported as a convenience constant for `{ access: true, announce: true }`.

Announce is primarily useful when you are forwarding requests on behalf of 
some other peer. Subduction will automatically forward requests to "upstream"
peers who have access to a document. For example, if you have a shared worker
which is running subduction and the shared worker is in turn connected to a
sync server then when the shared worker receives requests for a docuemnt those
requests are automatically forwarded to the sync server. If you set "announce"
to `false` for the sync server then this will not happen.

## Reactive Updates with `syncRule`

`syncRule(initial)` creates a simple settable `SyncRuleSignal` whose `.set(rule)`
method notifies Subduction immediately when permissions change — for example,
holding off on syncing until a user signs in or is granted access:

```typescript
import {
  SubductionBackend,
  syncRule,
  syncAll,
} from "@automerge/automerge-repo-subduction"

const rule = syncRule({ access: false, announce: false })

const backend = new SubductionBackend({
  storage,
  network: [adapter],
  syncPolicy: () => rule,
})

// Later, once the user signs in or access is granted:
rule.set(syncAll)
```

For per-document or per-peer rules, return a signal keyed by `(documentId, peerId)`
and call `.set(...)` on it whenever your application's access state changes.

Any object implementing `SyncRuleSignal` works, so you can also wrap your own
reactive state or external signal library directly:

```typescript
export interface SyncRuleSignal {
  readonly value: SyncRule
  subscribe(callback: (rule: SyncRule) => void): () => void
}
```
