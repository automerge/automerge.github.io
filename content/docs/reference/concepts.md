---
title: Concepts
template: docs
---

<div class="note">

This documentation is mostly focused on the JavaScript implementation of Automerge. Some things will translate to other languages but some things — in particular the "repository" concept and `automerge-repo` library — will not.

</div>

## Core concepts

Using Automerge means storing your data in Automerge [documents](#documents). Documents have [URLs](#document-urls) which you can use to share or request documents with/from other peers using a [repository](#repositories). Repositories give you [`DocHandle`s](#dochandles) which you use to make changes to a document and listen for changes from other peers.

Automerge as used in JavaScript applications is built from three cooperating layers:

- [`@automerge/automerge`](https://www.npmjs.com/package/@automerge/automerge) provides the CRDT data structures, change history, and compact binary [storage format](#storage-format).
- [`@automerge/automerge-repo`](https://www.npmjs.com/package/@automerge/automerge-repo) manages live documents (`DocHandle`s), loading queries, and framework bindings on top of a pluggable backend.
- A backend — typically [Subduction](/docs/reference/subduction/) (`@automerge/automerge-repo-subduction`) — provides local persistence and authenticated peer-to-peer / client-server [synchronization](#sync-protocol).

### Documents

A document is the "unit of change" in Automerge. It's like a combination of a JSON object and a Git repository.

Like a JSON object, an Automerge document is a map from strings to values, where the values can be maps, arrays, or simple types like strings or numbers. See the [data model](/docs/reference/documents/) section for more details.

Like a Git repository, an Automerge document has a history made up of commits. Every time you make a change to a document you add to its history. The combination of this history and deterministic conflict resolution rules means that any two Automerge documents can always be merged. See [merging](/docs/reference/under-the-hood/merge-rules/) for the details.

### Repositories

A [repository](/docs/reference/repositories/) manages a collection of live documents backed by a pluggable `SedimentreeBackend` (most commonly [`SubductionBackend`](/docs/reference/subduction/)). Typically you create a repository at application startup and pass it to the parts of your application that need it (for example via [Framework Bindings](/docs/reference/repositories/framework-bindings/)). The repository gives out `DocHandle`s so your app can read and update documents without worrying about how changes are stored or synced.

### DocHandles

A [`DocHandle`](/docs/reference/repositories/dochandles/) is returned by a repository when you create (`repo.create()`) or load (`repo.query()` / `repo.find()`) a document. Handles returned by a `Repo` are always ready to use: you can read the current document synchronously with `handle.doc()`, make asynchronous durable edits with `await handle.change(...)`, and subscribe to `"change"` events. Backends can also attach extra methods and events to handles (such as [ephemeral messaging](/docs/reference/repositories/ephemeral/) on `SubductionBackend`), and `Repo` can sync custom document types beyond Automerge via `defineDocType`.

### Sub-handles

A [sub-handle](/docs/reference/repositories/sub-handles/) (`handle.sub(...)`) is a `DocHandle` scoped to a specific path or text range inside a parent document. Sub-handles have their own shareable URLs and support reading, updating, removing, and subscribing to changes for just that subsection.

### Document URLs

Documents in a repository have a URL. An Automerge URL looks like this:

```
automerge:2akvofn6L1o4RMUEMQi7qzwRjKWZ
```

That is, a string of the form `<scheme>:<base58>` (with `automerge:` as the default scheme; custom document types can define their own schemes). In Repo V3, newly minted document IDs are 32 bytes, while existing 16-byte V2 IDs and URLs remain accepted and keep their URLs. Pass a URL to `repo.query()` or `repo.find()` to load the document from local storage or connected peers.

### Sync Protocol

Core `@automerge/automerge` includes a transport-agnostic per-document sync protocol for direct use. In `automerge-repo` V3, repositories instead synchronize documents as **sedimentrees** over [Subduction](/docs/reference/subduction/). Because sedimentrees split a document's commit graph into compact, content-opaque chunks, sync servers can relay and reconcile documents with very little CPU/memory overhead — and without needing to read or decrypt document contents.

### Storage Format

`@automerge/automerge` provides a compact binary encoding for document changes and history. On top of that, `automerge-repo` and Subduction store documents as sedimentree commits and compacted fragments in a pluggable key/value [`StorageAdapter`](/docs/reference/subduction/storage/) (such as IndexedDB in the browser or SQLite in Node.js) with compare-and-swap coordination for safe concurrent access. See [Under the hood: Storage](/docs/reference/under-the-hood/storage/) for how this works.
