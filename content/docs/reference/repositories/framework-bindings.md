---
title: Framework Bindings
template: docs
---

Automerge Repo provides first-party bindings for React, SolidJS, and Svelte.

The provided bindings all operate over `DocHandle`s. This introduces a bit of 
setup work, we can't just import a hook from the `@automerge/automerge-repo-*`
packages.

## Setup

In `automerge-repo` V3 the type of the `DocHandle` depends on the construction
of the `Repo` (for example, the keyhive backend adds a `.keyhive()` attribute
to every `DocHandle`). This means that the types of the hooks which integrate
with various UI frameworks are dependent on the repo too. 

Practically speaking what this means is that you will typically create your 
application wide instance of `Repo`, then call a factory function provided by
the framework integration package to obtain hooks to use in the rest of your
application.

## React

Use [`@automerge/react`](https://www.npmjs.com/package/@automerge/react) (which
re-exports both `@automerge/automerge-repo` and the React hooks in one package)
or install `@automerge/automerge-repo-react-hooks` directly. Note that
`@automerge/react` does not bundle a backend — install and pass your own
(typically [`SubductionBackend`](/docs/reference/subduction/)).

```bash
npm install @automerge/react @automerge/automerge-repo-subduction \
  @automerge/automerge-repo-subduction-storage-indexeddb \
  @automerge/automerge-repo-subduction-network-websocket
```

### Setup with `createRepoHooks`

Create your provider and hooks once alongside your `Repo`, and import them from
there throughout your app:

```tsx title="src/repo.ts"
import { Repo, createRepoHooks } from "@automerge/react"
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb"
import { WebSocketNetworkAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const backend = new SubductionBackend({
  storage: new IndexedDBStorageAdapter(),
  network: [
    new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com"),
  ],
})

export const repo = new Repo({ backend })

export const {
  RepoProvider,
  useRepo,
  useDocument,
  useDocuments,
  useDocHandle,
  useDocHandles,
  usePresence,
} = createRepoHooks(repo)
// If the Repo is created later, pass its type instead:
// createRepoHooks<Repo<SubductionExtensions>>()
```

```tsx title="src/App.tsx"
import { Suspense } from "react"
import type { AutomergeUrl } from "@automerge/react"
import { RepoProvider, repo, useDocument } from "./repo"

type CounterDoc = { count: number }

function Counter({ url }: { url: AutomergeUrl }) {
  const [doc, change] = useDocument<CounterDoc>(url, { suspense: true })
  return (
    <button
      onClick={() => {
        void change(d => {
          d.count++
        }).catch(console.error)
      }}
    >
      {doc.count}
    </button>
  )
}

const handle = await repo.create<CounterDoc>({ count: 0 })

export function App() {
  return (
    <RepoProvider value={repo}>
      <Suspense fallback="Loading...">
        <Counter url={handle.url} />
      </Suspense>
    </RepoProvider>
  )
}
```

Key details:

- The `change` function returned by `useDocument` applies edits immediately and
  returns `Promise<void>`, resolving once persisted locally.
- Always `await repo.create()` or `await repo.import()` before passing the
  resulting URL to a hook.
- Handles from `useDocHandle` carry your backend's extensions (so
  `handle.broadcast(...)` and `usePresence({ handle, initialState })` type-check
  out of the box).
- Hooks accept `{ docType }` when working with custom document types.
- For manual WASM initialization, use `@automerge/react/slim` (see
  [Library Initialization](/docs/reference/library-initialization/)).

### Using hooks without the factory

The hooks are also exported directly from `@automerge/react` and
`@automerge/automerge-repo-react-hooks` for shared component libraries and
existing apps. They read from `RepoContext` (which the factory's `RepoProvider`
also populates) and return plain handles without backend extension types:

```tsx
import { RepoContext, useDocument } from "@automerge/react"

<RepoContext.Provider value={repo}>
  <Counter url={url} />
</RepoContext.Provider>
```

If you want to prevent accidentally auto-importing the untyped hooks from the
package, you can add an ESLint rule:

```js
"no-restricted-imports": ["error", {
  "paths": [{
    "name": "@automerge/react",
    "importNames": ["useRepo", "useDocument", "useDocuments", "useDocHandle", "useDocHandles", "usePresence"]
  }]
}]
```

## SolidJS

Install `@automerge/automerge-repo-solid-primitives` alongside
`@automerge/automerge-repo` and your backend:

```bash
npm install solid-js @automerge/automerge-repo @automerge/automerge-repo-solid-primitives
```

### Setup with `createRepoPrimitives`

Create your provider and primitives once next to your `Repo`:

```tsx title="src/repo.ts"
import { Repo } from "@automerge/automerge-repo"
import { createRepoPrimitives } from "@automerge/automerge-repo-solid-primitives"

export const repo = new Repo({ backend })

export const {
  RepoProvider,
  useRepo,
  useDocument,
  useDocSignal,
  useDocHandle,
  createDocumentProjection,
  makeDocumentProjection,
  createDocSignal,
  makeDocSignal,
  autoproduce,
} = createRepoPrimitives(repo)
// Or, if the Repo is created later:
// createRepoPrimitives<Repo<SubductionExtensions>>()
```

Wrap your app in `<RepoProvider value={repo}>` and import primitives from
`./repo`:

```tsx title="src/Counter.tsx"
import type { AutomergeUrl } from "@automerge/automerge-repo"
import { useDocument } from "./repo"

type CounterDoc = { count: number }

export function Counter(props: { url: AutomergeUrl }) {
  const [doc, handle] = useDocument<CounterDoc>(() => props.url)

  const inc = () => {
    void handle()?.change(d => {
      d.count++
    })
  }

  return <button onClick={inc}>{doc()?.count}</button>
}
```

### Fine-grained projections vs. signals

- **Fine-grained projections** (`useDocument`, `createDocumentProjection`,
  `makeDocumentProjection`): translate incoming Automerge patches into granular
  Solid store updates so components only re-run for fields they read.
  (Automerge documents only; custom doc types fall back to coarse-grained
  updates.)
- **Coarse-grained signals** (`useDocSignal`, `createDocSignal`,
  `makeDocSignal`): lightweight signals that notify whenever the document
  changes.
- **Presence**: import `usePresence` from
  `@automerge/automerge-repo-solid-primitives` and pass a handle from your
  typed `useDocHandle`:

```tsx
import { usePresence } from "@automerge/automerge-repo-solid-primitives"

const { peerStates, localState, update, start, stop } = usePresence({
  handle,
  initialState: { cursor: null },
})
```

### Without the factory

All primitives are also exported directly from
`@automerge/automerge-repo-solid-primitives` and accept either `RepoContext` or
an explicit `{ repo }` option, returning plain handles without backend extension
types.

## Svelte

`@automerge/automerge-repo-svelte-store` provides Svelte stores compatible with
Svelte 3, 4, and 5:

```bash
npm install @automerge/automerge-repo @automerge/automerge-repo-svelte-store
```

### Using `createAutomergeStore`

`createAutomergeStore(repo)` creates a typed store factory whose document stores
preserve your backend's handle extensions on `store.handle`:

```typescript
import { Repo } from "@automerge/automerge-repo"
import { createAutomergeStore } from "@automerge/automerge-repo-svelte-store"

const repo = new Repo({ backend })
export const automergeStore = createAutomergeStore(repo)
```

Each document store returned by `automergeStore.find(url)` or
`automergeStore.create(initialValue)` implements Svelte's writable store
contract (`$docStore`) plus:

- `change(fn)`: applies edits immediately and returns `Promise<void>` for
  persistence.
- `url`: the document's URL.
- `documentId`: the document's ID.
- `handle`: the underlying `DocHandle` (typed with backend extensions when
  created via `createAutomergeStore(repo)`).

### Using with Svelte Context and Runes (Svelte 5)

You can also store the `Repo` in Svelte context with `setContextRepo(repo)` and
load documents from child components with `document(docUrl)` (which returns a
`Promise` resolving to a document store with a plain handle):

```html
<!-- App.svelte -->
<script lang="ts">
  import { setContextRepo } from "@automerge/automerge-repo-svelte-store"
  import { repo } from "./repo"

  setContextRepo(repo)
</script>
```

```html
<!-- Counter.svelte -->
<script lang="ts">
  import { document } from "@automerge/automerge-repo-svelte-store"

  let { docUrl } = $props()
  let docStore = $state(null)

  $effect(() => {
    void document<{ count: number }>(docUrl).then(store => {
      docStore = store
    })
  })

  function increment() {
    void docStore?.change(doc => {
      doc.count = (doc.count || 0) + 1
    })
  }
</script>

{#if docStore}
  <button onclick={increment}>Count: {$docStore?.count ?? 0}</button>
{:else}
  <p>Loading...</p>
{/if}
```
