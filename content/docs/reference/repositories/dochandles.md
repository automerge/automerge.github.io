---
title: DocHandles
template: docs
---

Once you have a `Repo` configured with a backend, you work with documents
through `DocHandle`s.

It's useful to understand why we need a `DocHandle`. `@automerge/automerge`
documents are inert data structures: you can create a document, mutate it, and
exchange sync messages, but the document itself has no concept of storage or a
network. A `DocHandle` is the "live document" wrapper managed by a `Repo`:

- Whenever you edit the document with `handle.change()` or `handle.changeAt()`,
  the change is persisted and synced through the repo's backend.
- Whenever a local edit or remote peer change is applied, the `DocHandle` emits
  a `"change"` event.
- Backends can extend handles with additional capabilities (for example,
  `SubductionBackend` adds `handle.broadcast()` and `"ephemeral-message"` for
  [ephemeral data](/docs/reference/repositories/ephemeral/)).
- Every `DocHandle` has a `url` that uniquely identifies the document across
  peers.

In V3, any `DocHandle` handed to you by `Repo` is already loaded and ready to
use.

## Creating a `DocHandle`

Call `await repo.create(initialValue?)` to create a new document. The returned
promise resolves with the `DocHandle` once the initial document has been stored
locally:

```typescript
const handle = await repo.create({ count: 0 })
console.log(handle.url) // "automerge:..."
```

## Loading an Existing Document

Typically you are not creating a new document, but opening an existing one from
a URL (from `localStorage`, the browser URL hash, or a link from another user).
`Repo` offers two ways to load a document: `repo.query()` and `repo.find()`.

### Observing with `repo.query()` (recommended for apps)

`repo.query(id)` returns a `DocumentQuery` synchronously and begins loading the
document from local storage or connected peers:

```typescript
const query = repo.query<{ count: number }>(url)

const unsubscribe = query.subscribe(state => {
  switch (state.status) {
    case "loading":
      showSpinner()
      break
    case "ready":
      render(state.handle.doc())
      break
    case "unavailable":
      showNotFound()
      break
    case "failed":
      console.error(state.error)
      break
  }
})
```

Unlike `repo.find()`, a `DocumentQuery` keeps observing if the document is
initially `unavailable` (for example, while offline) and transitions to `ready`
if a peer later connects with the document.

`query.subscribe(fn)` invokes `fn` immediately with the current `QueryState`,
and again on every status transition, returning an unsubscribe function. You can
also read the current state synchronously with `query.state()`.

| Status | Meaning |
| --- | --- |
| `loading` | Still checking storage and connected peers. |
| `ready` | `state.handle` is loaded and usable. Subscribe to handle events for subsequent document updates. |
| `unavailable` | Not found in storage or on connected peers. May still transition to `ready` if a peer connects later. |
| `deleted` | Deleted locally. Final. |
| `unloaded` | Reserved for explicitly unloading a document. |
| `failed` | Backend error or shutdown (`state.error`). Final for this query; a later `query()` / `find()` starts fresh. |

### One-shot lookup with `repo.find()`

For scripts or one-shot code that cannot proceed if the document is missing, use
`repo.find(id, { signal }?)`. It resolves on `ready` and rejects on any other
state (or if aborted via `AbortSignal`):

```typescript
const controller = new AbortController()
const handle = await repo.find<{ count: number }>(url, {
  signal: controller.signal,
})
```

## Reading and Editing

- **`handle.doc()`**: synchronously returns the current document value. It is
  typed as `Doc<T> | undefined` because a handle may be a
  [sub-handle](/docs/reference/repositories/sub-handles/) pointing to a subtree
  that doesn't exist yet. On a root handle, `handle.fullDoc()` always returns
  the root `Doc<T>`.
- **`await handle.change(fn, options?)`**: applies `fn` immediately (updating
  `handle.doc()` and emitting `"change"` synchronously) and returns a `Promise`
  that resolves once the edit is stored locally.
  - If persisting a change fails, `change()` rejects and does not retry. The
    document then rejects further local edits (incoming changes from peers still
    apply), and `repo.flush()` also rejects.
- **`await handle.changeAt(heads, fn, options?)`**: edits the document as if it
  were at `heads`, resolving with the new heads once stored.
- **History, views, and merging:** `heads()`, `hasHeads(heads)`, `history()`,
  `diff()`, `view(heads)`, `merge(otherHandle)`, and `getSyncInfo(peerId)`.
- **Sub-handles:** `handle.sub(...path)` returns a `DocHandle` scoped to a path
  or text range inside the document (see
  [Sub-handles](/docs/reference/repositories/sub-handles/)).

## Events

```typescript
const onChange = ({ doc, patches, patchInfo }) => {
  console.log("changed via", patchInfo.source, doc)
}
handle.on("change", onChange)
handle.off("change", onChange)
```

- `change` `{ handle, doc, patches, patchInfo, scopeReplaced }`: fired on local
  and remote edits. `patchInfo.source` identifies the operation (`"change"`,
  `"changeAt"`, `"merge"`, or `"loadIncremental"`). On a sub-handle, `doc` and
  `patches` are scoped to its path and `scopeReplaced` is `true` if the entire
  subtree was replaced or removed.
- `heads-changed` `{ handle, doc }`: fired whenever the document's heads change.
- `delete` `{ handle }`: fired when the document is deleted locally.
- `remote-heads` `{ peerId, heads, timestamp }`: fired when a peer reports its
  heads for this document.

## Handle Extensions & Custom Document Types

Backends can add their own methods and events to every `DocHandle` created by a
`Repo` (for example, `SubductionBackend` adds `handle.broadcast()` and
`"ephemeral-message"`). Handles returned by `repo.create()`, `repo.query()`, and
`repo.find()` are typed automatically; when you need to name the handle type
explicitly in TypeScript, use `HandleOf`:

```typescript
import type { HandleOf } from "@automerge/automerge-repo"

type AppHandle<T> = HandleOf<typeof repo, T>
```

By default, `Repo` creates and opens Automerge documents, but you can also sync
custom CRDTs or data structures that implement the `DocType` contract
(`defineDocType`) by passing `{ docType }` to `repo.create()`, `repo.query()`,
and `repo.find()`, and narrowing handles in `"document"` listeners with
`isHandleOf(handle, myDocType)`.
