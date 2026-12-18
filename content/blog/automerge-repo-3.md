---
title: Automerge Repo 3.0 Beta
description: Announcing the Automerge Repo 3.0 beta
date: 2026-12-07
template: blog
publish: draft
---

We're excited to announce the beta of Automerge Repo 3.0, the biggest update to Automerge Repo since we first released it 🎉

Automerge Repo wraps the Automerge CRDT to make it pleasant to use in an app. It manages your live documents: storing them, syncing with your peers, and so on. In 3.0, we improved almost every aspect under the hood, and build on our experience running automerge-repo v2.

* Sync servers no longer have to load documents into memory, so they do much less work per document
* Your data can now be end-to-end encrypted, so even the sync server cannot read it
* Automerge Repo is no longer only for Automerge(!)

The beta is [out now on npm](https://www.npmjs.com/package/@automerge/automerge-repo/v/3.0.0-beta.1), and we'd love for you to try it.

There are also many smaller API improvements: better error handling, an observable `repo.query()`, typed framework bindings, and [more][changelog].

<div class="note">

This release does not change the Automerge CRDT: documents merge the same way, and files from `Automerge.save()` are unchanged. Repo 3.0 builds on [Automerge 3.5][Automerge 3], which has the experimental fragment and bundle APIs for sedimentrees. The rest of the changes are in the layers around it: sync, storage, and the Repo APIs.

</div>

## Trying the Beta

Create a Repo with the Subduction backend, and make a document:

```ts
import "@automerge/subduction" // initializes Subduction's Wasm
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

const handle = await repo.create({ count: 0 })
await handle.change(doc => {
  doc.count++
})

// Anyone with handle.url can open the same document from their own Repo
const same = await repo.find<{ count: number }>(handle.url)
```

For a complete app, look at the [`react-todo` example][react-todo]. It syncs through a hosted Subduction demo server. The data on that server can get deleted at any time so don't depend on it for production.

## Why a New Sync and Storage Layer?

In Automerge Repo 2, sync used Automerge's own sync protocol. This protocol works well enough, but both replicas had to load the document's full commit graph to find what the other side was missing. This causes two problems:

1. Large documents used a lot of CPU and memory to load. This was the case for all replicas, but it really adds up for high traffic nodes like sync servers.
2. Sync servers had to read the commit graph. This meant that they could not sync encrypted content.

Repo 3.0 addresses these by moving to [Sedimentree] as a common format. A sedimentree divides a document's commit graph into "fragments", which clients make from the content they can read. Servers only move the fragments around without inspecting their content. They only use a metadata header on each one. As such, sync servers do very little work, and never need to read the document content directly. With [end-to-end encryption](#end-to-end-encryption) (E2EE) enabled, clients encrypt each fragment before it leaves the device, while still benefiting from compression. Even without E2EE, fragments are stored and synced as plain text but not loaded into memory.

Any backend that can store and sync sedimentrees works with Repo 3.0. The one Automerge Repo ships with is [Subduction].

![Your app works with DocHandles, which it gets from the Repo. The Repo talks to one backend through the SedimentreeBackend interface: the recommended SubductionBackend, or the optional KeyhiveBackend, which runs on Subduction.](architecture.svg)

## One Backend Interface To Rule Them All

In v2, you configured network adapters, storage adapters, a share policy and a deny list on the `Repo` directly. In v3, you pass a `backend`, which owns its configuration (see [Trying the Beta](#trying-the-beta) for a full example):

```ts
// v2
const repo = new Repo({ network, storage, sharePolicy })

// v3
const backend = new SubductionBackend({ network, storage, syncPolicy })
const repo = new Repo({ backend })
```

The backend interface (`SedimentreeBackend`) for automerge-repo is small: a backend only has to store and sync sedimentrees. We expect Subduction to be the backend that most people use, but you can replace it. This also gives us a likely migration path: a backend that syncs sedimentrees over the v2 protocol and storage format.

## Beyond Automerge Documents

Until now, every `DocHandle` contained an Automerge document. In v3, a handle can contain any kind of document that you can represent as a sedimentree. We call each kind a _doc type_.

Automerge is not the only good data model for local-first software, and many are representable as DAGs. For example, [Coln] is a data-oriented proof assistant that's built on the same principles. With doc types, a project like Coln can use the Repo directly. It gets the same handles, storage, sync and React, Svelte and Solid bindings that Automerge documents get, without a fork. You're not limited by the ones we ship: you can write bindings for any CRDT.

The backend does not know about doc types; it only sees sedimentree fragments. So one Repo can manage many document types side-by-side (Automerge is still the default). See the [doc types guide][doctypes guide] for the full grow-only counter example, and for how to add your own handle methods and URL formats.

## Handle Extensions

A backend can now add its own methods and events to every `DocHandle`. Each Repo builds its own handle class with the backend's methods added as a mixin, and refuses any extension that would replace an existing method. The new members are also added to the handle's type, so TypeScript knows about them:

```ts
const repo = new Repo({ backend }) // Repo<SubductionExtensions>
const handle = await repo.find(url)

handle.broadcast({ cursor: 3 }) // added by the Subduction backend
handle.on("ephemeral-message", ({ senderId, originId, message }) => {})
```

This is how Keyhive (access control), ephemeral messaging, and various other features work now: it moved from the core `DocHandle` into an extension that the Subduction backend provides. Repo's `Presence` (and the `usePresence` hook) works with any handle that has ephemeral messaging.

If you write your own backend, you can define your own extensions with `defineExtension` and `provides(...)`. See the [handle extensions guide][extensions guide].

## End-to-End Encryption

We designed the new architecture so that it can support access control. We provide an integration for [Keyhive], our local-first access control and encryption system. Keyhive is optional, and it plugs in as a backend: `KeyhiveBackend` _wraps_ a Subduction backend. It encrypts records before they go to storage or the network, and it decrypts records on the way in. The Repo itself does not know that Keyhive is there; it's handled at a different layer.

The Keyhive integration is out now as an alpha, in [`@automerge/automerge-repo-keyhive`][keyhive package]. Each `DocHandle` gets a `keyhive()` method that you use to manage the document's members:

```ts
import "@automerge/subduction" // initializes Subduction's Wasm
import { Repo } from "@automerge/automerge-repo"
import { initKeyhiveWasm, KeyhiveBackend } from "@automerge/automerge-repo-keyhive"
import { Power } from "@keyhive/keyhive/slim"

initKeyhiveWasm()

const backend = await KeyhiveBackend.load({ storage, network })
const repo = new Repo({ backend })

const handle = await repo.create({ text: "for your eyes only" })

// Give a collaborator read access, using their contact card
await handle.keyhive().addMemberFromContactCard(aliceCard, Power.read())

// ...and remove the access later
await handle.keyhive().revokeMember(aliceId)
```

Document contents reach storage and sync servers only as ciphertext. Servers can still see some metadata: which documents exist, the shape of each commit graph, the sizes of the fragments, and who is a member. Keyhive keeps this device's keys in local storage, so protect that storage like any other secret.

Sync servers that you list in the `relays` option get the "Relay" permission on every document that this device can reach. This lets them store and forward the encrypted fragments, but they cannot read them. The list is not saved, so pass it each time the app starts.

## API Improvements

### Error Handling

`handle.change()` and the other write methods are now async, and their promises reject if a save fails. In v2, a failed save was only logged.

### Live Document State

`repo.find()` rejects if it cannot find a document. This is correct for a script, but in an app the document may have many other states that you're interested in. A common example is arriving after a delay when a peer connects. `repo.query()` returns a `DocumentQuery` that you can subscribe to:

```ts
const query = repo.query<{ count: number }>(url)
const unsubscribe = query.subscribe(state => {
  if (state.status === "ready") render(state.handle.doc())
  if (state.status === "unavailable") showNotFoundYet()
})
```

The states are `loading`, `ready`, `unavailable`, `deleted` and `failed`. `unavailable` is not final: a document can still become `ready` after it. `query()` replaces `findWithProgress()`, which is now deprecated.

## Framework Bindings

The React hooks, Svelte stores and Solid primitives are all updated for v3. In React (and Solid), the recommended way to use them is a factory. The factory creates the hooks for one specific `Repo`, so the handles that they return include the backend's extensions in their types:

```tsx
import { Repo, createRepoHooks } from "@automerge/react"

export const repo = new Repo({ backend })
export const { RepoProvider, useDocument, useDocHandle, usePresence } =
  createRepoHooks(repo)
```

```tsx
const handle = useDocHandle<CounterDoc>(url, { suspense: true })
handle.broadcast("hello") // typed, because the backend provides it
```

Each call to the factory creates its own provider, so one app can use more than one Repo. The change function of `useDocument` now returns a `Promise<void>`, as does Svelte's `store.change()`. `useLocalAwareness` and `useRemoteAwareness` are removed; use `usePresence`.

## Migrating from v2

The beta does not migrate v2 data automatically, and v2 and v3 peers cannot sync with each other. To move a document by hand, export it from v2 with `Automerge.save()` and load it into v3 with `repo.import(bytes, { docId })`. We plan to add a proper migration path. The most likely approach is a backend that syncs sedimentrees over the v2 protocol and storage format.

When you update your code, these are probably the most important changes:

- Networking and storage are now managed by Subduction.
- `repo.create()` is now asynchronous.
- We recommend using `repo.query()` instead of `repo.find()`. See [`repo.query()`](#repo-query) for more details.
- If you're using TypeScript, you'll notice that the `DocHandle` has a few extra generics. This is because the backend supports [extensions](#handle-extensions).

### FYIs

Smaller changes worth being aware of. Each is minor, but some change how existing APIs behave.

- Handles from `find()` and `create()` are always ready, so `handle.whenReady()` and `handle.inState()` are gone.
- The v2 `peerId` is split in two: `repo.id` identifies a `Repo` instance, and `backend.peerId` is an authenticated peer identity from the backend's signer. Several Repos can share one peer ID, for example browser tabs that share a signer. Ephemeral messages carry both, as `senderId` (the peer) and `originId` (the Repo), and `Presence` now tracks peers by `originId`, so those tabs still show up separately. `Presence` also takes one type parameter instead of two.
- `change` events say which Automerge operation caused them in `patchInfo.source`: `"change"`, `"changeAt"`, `"merge"` or `"loadIncremental"`. In v2 it was always `"change"`, so check any code that compares against it.
- `handle.changeAt()` now returns a promise of the new heads, instead of the heads themselves.

For everything else, the Automerge Repo README has a [table of v2 to v3 changes][changes from v2], and the [changelog] lists every breaking change.

## Huge Thanks

Please try it and tell us what breaks! Open issues on [the automerge-repo repository][automerge-repo], or come and talk to us in [the Automerge Discord][AM Discord].

It takes a lot of people and late nights to make something like this happen. Thank you to everyone who worked on this release, especially [Alex Good], [Alex Currie-Clark][acurrieclark], [John Mumm], [Orion Henry], [Fintan Halpenny][fintan], [Maciek Sakrejda][msakrejda] and [Darcy Parker][darcyparker], and to everyone who tested the experimental and alpha releases.

[acurrieclark]: https://github.com/acurrieclark
[Alex Good]: https://github.com/alexjg
[darcyparker]: https://github.com/darcyparker
[AM Discord]: https://discord.gg/zKGe4DCfgR
[automerge-repo]: https://github.com/automerge/automerge-repo
[Coln]: https://github.com/coln-project/Coln
[Automerge 3]: /blog/automerge-3/
[changelog]: https://github.com/automerge/automerge-repo/blob/v3.0.0-beta.1/CHANGELOG.md
[changes from v2]: https://github.com/automerge/automerge-repo/blob/v3.0.0-beta.1/packages/automerge-repo/README.md#changes-from-v2
[doctypes guide]: https://github.com/automerge/automerge-repo/blob/v3.0.0-beta.1/packages/automerge-repo/src/DOCTYPES.md
[extensions guide]: https://github.com/automerge/automerge-repo/blob/v3.0.0-beta.1/packages/automerge-repo/src/sedimentree/EXTENSIONS.md
[Hexane]: https://crates.io/crates/hexane
[fintan]: https://github.com/FintanH
[John Mumm]: https://github.com/jtfmumm
[Keyhive]: https://github.com/inkandswitch/keyhive
[keyhive package]: https://github.com/automerge/automerge-repo/releases/tag/keyhive-v0.9.0-alpha.0
[react-todo]: https://github.com/automerge/automerge-repo/tree/v3.0.0-beta.1/examples/react-todo
[msakrejda]: https://github.com/msakrejda
[Orion Henry]: https://github.com/orionz
[Sedimentree]: https://github.com/inkandswitch/subduction/blob/main/design/sedimentree.md
[Subduction]: https://github.com/inkandswitch/subduction
