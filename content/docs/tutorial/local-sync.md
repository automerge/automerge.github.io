---
title: Local Storage
template: docs
---

## Storage Adapters

Currently, the task list app doesn't persist any changes, even locally.

To fix that, you'll initialize a local-first Repo which saves Docs client-side in the browser's [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), using the `IndexedDBStorageAdapter` from `@automerge/automerge-repo-subduction-storage-indexeddb`.

### Exercise

#### Create a Repo to hold your documents

Start by adding `@automerge/react` and the Subduction packages to your project. We'll use the websocket package later.

```bash
# highlight-start
$ pnpm add @automerge/react@3.0.0-rc.2 \
    @automerge/automerge-repo-subduction@3.0.0-rc.2 \
    @automerge/automerge-repo-subduction-storage-indexeddb@3.0.0-rc.2 \
    @automerge/automerge-repo-subduction-network-websocket@3.0.0-rc.2 \
    @automerge/subduction@0.29.0-automerge-repo-niceties.1
# highlight-end
```

Create `src/repo.ts` with a Repo that uses a Subduction backend, storing its data in IndexedDB so we don't lose it when we refresh the browser.

```ts title="src/repo.ts"
import "@automerge/subduction"; // initializes Subduction's WASM
import { Repo } from "@automerge/react";
import { SubductionBackend } from "@automerge/automerge-repo-subduction";
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb";

const backend = new SubductionBackend({
  storage: new IndexedDBStorageAdapter(),
});

export const repo = new Repo({ backend });
```

Then import the repo in `src/main.tsx`:

```tsx title="src/main.tsx"
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./components/App.tsx";
import "./index.css";

import { initTaskList } from "./components/TaskList.tsx";
// highlight-start
import { repo } from "./repo.ts";

// Add the repo to the global window object so it can be accessed in the browser console
// This is useful for debugging and testing purposes.
declare global {
  interface Window {
    repo: typeof repo;
  }
}
window.repo = repo;
// highlight-end

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <App taskList={initTaskList()} />
  </React.StrictMode>,
);
```

### Testing Storage

Now that we have the Repo set up with local storage, we can create documents and check that they're saved by:

1. Creating a document
2. Making a change
3. Reloading the page and finding the document again

Let's do that:

We've added the `Repo` to the global `window` object so you can access it in the browser console - this is not something you would do in production code but we can use it now to check everything is working.

Open the app, then open the browser console and type:

```js
const handle = await window.repo.create({foo: "bar"})
console.log(handle.url)
```

`repo.create` creates a new document, saving it in the `StorageAdapter`; and returns a `DocHandle` which allows us to access the document and URL which can be used to find it later.

Now let's make a change:

```js
await handle.change(doc => doc.foo = "baz")
```

`handle.change` is async; it resolves once the change has been saved.

**Copy the document URL from the console**, then reload the page and type:

```js
const handle = await window.repo.find("<paste the URL from before here>")
console.log(handle.doc().foo)
```

You should see `baz`, loaded back from IndexedDB.

`Repo.find` looks up a document by its URL, checking local storage and asking any connected peers for the document. In this case it finds the document locally.

We'll get changes syncing live between tabs when we connect to a sync server.

*See the [code for this step](https://github.com/automerge/automerge-repo-quickstart/compare/tutorial/00-start...tutorial/01-local-storage).*
