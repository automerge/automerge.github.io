---
title: The JavaScript packages
template: docs
---

The JavaScript ecosystem is split across a small set of modular packages so you
only install the backend, adapters, and framework bindings you need.

## Core packages

- [`@automerge/automerge`](https://www.npmjs.com/package/@automerge/automerge):
  the core CRDT data structures, binary storage format, and merge engine.
- [`@automerge/automerge-repo`](https://www.npmjs.com/package/@automerge/automerge-repo):
  `Repo`, `DocHandle`, `DocumentQuery`, `Presence`, and the pluggable
  `SedimentreeBackend` contract (includes an in-memory `MemoryBackend` for
  tests).

## Subduction backend and adapters

Most applications pair `automerge-repo` with the
[Subduction](/docs/reference/subduction/) backend and whichever storage and
network adapters match their runtime:

- `@automerge/automerge-repo-subduction`: `SubductionBackend`, `syncPolicy`
  helpers, and the ephemeral messaging extension.
- `@automerge/automerge-repo-subduction-storage-indexeddb`: browser persistence
  using IndexedDB.
- `@automerge/automerge-repo-subduction-storage-sqlite`: Node.js persistence
  using built-in `node:sqlite`.
- `@automerge/automerge-repo-subduction-network-websocket`: WebSocket client
  (`WebSocketNetworkAdapter`) and server (`WebSocketListenerAdapter`).
- `@automerge/automerge-repo-subduction-network-messagechannel`: browser
  page/worker/iframe sync over `MessageChannel`.

*(For end-to-end encryption and access control, `@automerge/automerge-repo-keyhive`
is also in development as an alpha package.)*

## Framework bindings

- [`@automerge/react`](https://www.npmjs.com/package/@automerge/react):
  convenience package combining `@automerge/automerge-repo` and the React hooks
  (`createRepoHooks`). Note that it does not bundle a backend or adapters —
  install the Subduction backend and adapters alongside it.
- `@automerge/automerge-repo-react-hooks`: React hooks alone (`createRepoHooks`,
  `useDocument`, `useDocHandle`, `usePresence`, etc.).
- `@automerge/automerge-repo-solid-primitives`: SolidJS fine-grained projections
  and signals (`createRepoPrimitives`, `useDocument`, `useDocSignal`,
  `usePresence`).
- `@automerge/automerge-repo-svelte-store`: Svelte 3/4/5 reactive stores
  (`createAutomergeStore`, `setContextRepo`, `document`).

See [Framework Bindings](/docs/reference/repositories/framework-bindings/) for
usage examples.

## Editor bindings

- [`@automerge/prosemirror`](https://www.npmjs.com/package/@automerge/prosemirror):
  collaborative rich text editing with ProseMirror (see the
  [React](/docs/cookbook/rich-text-prosemirror-react/) and
  [VanillaJS](/docs/cookbook/rich-text-prosemirror-vanilla/) cookbook guides).
- [`@automerge/automerge-codemirror`](https://www.npmjs.com/package/@automerge/automerge-codemirror):
  collaborative plain text editing with CodeMirror 6 (requires a root
  `DocHandle` rather than a sub-handle).

## Relationship between `@automerge/automerge` and `@automerge/automerge-repo`

`@automerge/automerge` implements the CRDT data model, history, and compact
binary format, but has no knowledge of storage engines, network transports, or
managing multiple documents at once. `@automerge/automerge-repo` — together with
a backend such as [Subduction](/docs/reference/subduction/) — provides all of
that plumbing and is the recommended way to build applications with Automerge.
