---
title: React Integration
template: docs
---

### Repos in React: `RepoProvider`

We've set up a `Repo` which stores its data locally, and we have a mechanism for sharing documents via URL. Now we need to actually integrate this with our task list, which is a React application.

The [`@automerge/react` package](/docs/reference/repositories/framework-bindings/#react) provides some React-specific conveniences for working with Automerge repositories. The first thing we have to do is create hooks for our `Repo` and set up a `RepoProvider` to make the `Repo` available inside our React components. Then, we can use those hooks to load and modify documents from within the React app.

#### Add a `RepoProvider` to the React app

`createRepoHooks` gives you a `RepoProvider`, plus `useRepo` and `useDocument` hooks typed for your repo, which can be called in any client component.

Add them to `src/repo.ts`:

```ts title="src/repo.ts"
import "@automerge/subduction"; // initializes Subduction's WASM
// highlight-next-line
import { Repo, createRepoHooks } from "@automerge/react";
import { SubductionBackend } from "@automerge/automerge-repo-subduction";
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb";

const backend = new SubductionBackend({
  storage: new IndexedDBStorageAdapter(),
});

export const repo = new Repo({ backend });

// highlight-start
// Hooks typed for this repo. Import these rather than the ones from @automerge/react.
export const { RepoProvider, useRepo, useDocument } = createRepoHooks(repo);
// highlight-end
```

In `main.tsx`, import `RepoProvider` and wrap the `App` component with it, passing in your `repo` to the provider's `value` prop.

```tsx title="src/main.tsx"
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./components/App.tsx";
import "./index.css";

import { initTaskList, type TaskList } from "./components/TaskList.tsx";
import { type DocHandle, isValidAutomergeUrl } from "@automerge/react";
// highlight-next-line
import { repo, RepoProvider } from "./repo.ts";

// ...

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    // highlight-next-line
    <RepoProvider value={repo}>
      <App taskList={initTaskList()} />
    // highlight-next-line
    </RepoProvider>
  </React.StrictMode>,
);
```

## Working with Documents in React

Now that we have a `RepoProvider` set up we can use the `useDocument` hook to load the URL which we have extracted from the page's hash. This will give us access to the document we want to work with.

Similar to React's `useState`, `useDocument` returns a two-item array with a reactive `doc` value representing the document's current contents and a `changeDoc` function which can be used to update that value.

The `doc` object will look and feel just like a Plain Old Javascript Object, because it is one. Just like with `useState`, changes directly to the value won't behave the way you expect. Use the `changeDoc` callback to update the document, recording your changes, and both saving and replicating them.

There are two steps to updating the app to use this new functionality:

* Modify the `App` and `TaskList` components to accept an `AutomergeUrl` instead of a `TaskList`
* Modify the `App` component to use `useDocument` to load and modify the document

#### Pass an `AutomergeUrl` to the `App`

The `App` and `TaskList` components currently expect a `TaskList` object to be passed to them, but now we are moving to using Automerge we want to pass an `AutomergeUrl` and have the `TaskList` component load the document using `useDocument`. The first step then is to modify these components to accept an `AutomergeUrl` instead of a `TaskList` and modify `main.tsx` to pass the URL to `App`.

First modify the `TaskList` component:

```tsx title="src/components/TaskList.tsx"
// ..
// highlight-next-line
import { type AutomergeUrl } from "@automerge/react";

// ..

// highlight-next-line
export function TaskList({ docUrl }: { docUrl: AutomergeUrl }) {
  // ..
}
```

Next the `App` component. `TaskList` will now load its document, so we wrap it in a `Suspense`, to show a loading message while it loads, and an `ErrorBoundary`, to show a message if it fails. First install `react-error-boundary`:

```bash
# highlight-next-line
$ pnpm add react-error-boundary
```

Then update `App`:

```tsx title="src/components/App.tsx"
import automergeLogo from "/automerge.png";
import "@picocss/pico/css/pico.min.css";
// highlight-start
import { Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";
import { type AutomergeUrl } from "@automerge/react";
// highlight-end
import { TaskList } from "./TaskList";

// highlight-next-line
function App({ docUrl }: { docUrl: AutomergeUrl }) {
  return (
    <>
      <header>
        <h1>
          <img src={automergeLogo} alt="Automerge logo" id="automerge-logo" />
          Automerge Task List
        </h1>
      </header>

      // highlight-start
      {/* Only the documents are inside these boundaries, so the rest of the
          page still shows while they load or if they fail */}
      <ErrorBoundary
        fallback={
          <div>
            Couldn't load a document.{" "}
            <button onClick={() => window.location.reload()}>Reload</button>
          </div>
        }
      >
        <Suspense fallback={<div>Loading a document...</div>}>
          <main>
            <div className="task-list">
              <TaskList docUrl={docUrl} />
            </div>
          </main>
        </Suspense>
      </ErrorBoundary>
      // highlight-end

      <footer>
        <p className="footer-copy">
          Powered by Automerge + Vite + React + TypeScript
        </p>
      </footer>
    </>
  );
}

export default App;
```

Finally, update `main.tsx` to pass the `docUrl` to the `App` component:

```tsx title="src/main.tsx"
// ...

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <RepoProvider value={repo}>
      // highlight-next-line
      <App docUrl={window.handle.url} />
    </RepoProvider>
  </React.StrictMode>,
);
```

At this point, the `App` component is set up to accept an `AutomergeUrl`, and the `TaskList` component is ready to load the document using that URL. However, we still need to implement the logic to read and modify the document.

### Reading a document

Let's look at reading the contents of a document. First, let's update the `TaskList` component to use the `useDocument` hook to load the task list state.

```tsx title="src/components/TaskList.tsx"
// highlight-red-start
import { useState } from "react";
// highlight-red-end
import { type AutomergeUrl } from "@automerge/react";
// highlight-next-line
import { useDocument } from "../repo";

// ..

export function TaskList({ docUrl }: { docUrl: AutomergeUrl }) {
  // highlight-start
  const [doc, changeDoc] = useDocument<TaskList>(docUrl, {
    // This hooks the `useDocument` into React's Suspense infrastructure so the whole component
    // only renders once the document is loaded
    suspense: true,
  });

  return (
    <>
      <button type="button">
        <b>+</b> New task
      </button>

      <div id="task-list">
        {doc.tasks.map(({ id, title, done }) => (
          <div className="task" key={id}>
            <input type="checkbox" checked={done} />

            <input
              type="text"
              placeholder="What needs doing?"
              value={title}
              style={done ? { textDecoration: "line-through" } : {}}
            />
          </div>
        ))}
      </div>
    </>
  );
  // highlight-end
}
```

#### Checking it works

At this point we haven't hooked up any way of modifying the document. But we can check that the state of the document is reflected in the UI using `window.handle`.

First, create a new list item. Open the console and type:

```js
window.handle.change(d => d.tasks.push({id: crypto.randomUUID(), title: "Milk", done: false}))
```

You should see a new task titled "Milk" appear in the UI.

Now let's mark it as done. Open the console again and type:

```js
window.handle.change(d => d.tasks[d.tasks.length - 1].done = true)
```

You should see the checkbox for the final task in the list become ticked in the UI.

### Editing a document

The Automerge equivalent of `setState(state => state + 1)` is `changeDoc(doc => doc.state += 1)`. `changeDoc` is the only way to update a document and will record any mutations you make in your callback to the `doc` object. Like `handle.change`, it's async, but we don't need to wait for it here.

There's one important difference between your usual JS style and working with an Automerge document: you will generally want to avoid immutable style.

It's idiomatic in JS to use syntax like spread operators to update a document, but if you do this, you'll make merging with other users ineffective. That's because Automerge doesn't second-guess your intention: if you replace the whole array, we'll trust that's what you meant to do! Instead, you'll want to only update the data you actually want to change.

We've got three places we edit the document: creating a new item, toggling completion, and editing the item's text.

#### Creating a new Item

```tsx title="src/components/TaskList.tsx"
// ...

export function TaskList({ docUrl }: { docUrl: AutomergeUrl }) {
  const [doc, changeDoc] = useDocument<TaskList>(docUrl, {
    // This hooks the `useDocument` into React's Suspense infrastructure so the whole component
    // only renders once the document is loaded
    suspense: true,
  });

  return (
    <>
      <button
        type="button"
        // highlight-start
        onClick={() => {
          changeDoc((d) =>
            d.tasks.unshift({
              id: crypto.randomUUID(),
              title: "",
              done: false,
            }),
          );
        }}
        // highlight-end
      >
        <b>+</b> New task
      </button>

      <div id="task-list">
        {doc.tasks.map(({ id, title, done }) => (
          <div className="task" key={id}>
            <input type="checkbox" checked={done} />

            <input
              type="text"
              placeholder="What needs doing?"
              value={title}
              style={done ? { textDecoration: "line-through" } : {}}
            />
          </div>
        ))}
      </div>
    </>
  );
}
```

Here, we replace the React `setState` style array spread syntax with an "unshift" call. Remember, Automerge does what you ask, so if you replace the complete array, your changes won't merge well with other users'.

### Updating the `done` state

Updating the task's state is similar, but we find the task by its `id`, as other changes, such as someone else adding a task, may have moved it.

```tsx title="src/components/TaskList.tsx"
// ..

export function TaskList({ docUrl }: { docUrl: AutomergeUrl }) {
  const [doc, changeDoc] = useDocument<TaskList>(docUrl, {
    // This hooks the `useDocument` into React's Suspense infrastructure so the whole component
    // only renders once the document is loaded
    suspense: true,
  });

  return (
    <>
      <button
        type="button"
        onClick={() => {
          changeDoc((d) =>
            d.tasks.unshift({
              id: crypto.randomUUID(),
              title: "",
              done: false,
            }),
          );
        }}
      >
        <b>+</b> New task
      </button>

      <div id="task-list">
        {doc.tasks.map(({ id, title, done }) => (
          <div className="task" key={id}>
            <input
              type="checkbox"
              checked={done}
              // highlight-start
              onChange={() =>
                changeDoc((d) => {
                  // Find the task by id, as other changes may have moved it
                  const task = d.tasks.find((t) => t.id === id);
                  if (task) task.done = !task.done;
                })
              }
              // highlight-end
            />

            <input
              type="text"
              placeholder="What needs doing?"
              value={title}
              style={done ? { textDecoration: "line-through" } : {}}
            />
          </div>
        ))}
      </div>
    </>
  );
}
```

### Updating text

Finally, we're going to handle text a little differently in this example. Following the same principle we discuss above, if you reassign a text field in an Automerge document, we will replace the whole string. This might be what you want in some cases, but often, you'll want to support collaborative editing. This can be particularly important on large documents.

There are two approaches you can use here. The simplest approach is to use the utility function `updateText`. It compares the before-and-after values of a string and applies a minimum edit script to combine the two. Typically for a more advanced integration with a text editor, you would use the `Automerge.splice()` function as part of an event handler, or -- ideally -- you'd just use an existing text-editor plugin like `@automerge/automerge-codemirror`.

First, we'll add `updateText` to our imports from the library.

```tsx
import { type AutomergeUrl, updateText } from "@automerge/react";
```

Next, we replace the text updating function with one that uses it instead of just replacing the value completely. `updateText` needs the task's index, so we look it up by `id` inside `changeDoc`.

```tsx title="src/components/TaskList.tsx"
// ...

export function TaskList({ docUrl }: { docUrl: AutomergeUrl }) {
  const [doc, changeDoc] = useDocument<TaskList>(docUrl, {
    // This hooks the `useDocument` into React's Suspense infrastructure so the whole component
    // only renders once the document is loaded
    suspense: true,
  });

  return (
    <>
      <button
        type="button"
        onClick={() => {
          changeDoc((d) =>
            d.tasks.unshift({
              id: crypto.randomUUID(),
              title: "",
              done: false,
            }),
          );
        }}
      >
        <b>+</b> New task
      </button>

      <div id="task-list">
        {doc.tasks.map(({ id, title, done }) => (
          <div className="task" key={id}>
            <input
              type="checkbox"
              checked={done}
              onChange={() =>
                changeDoc((d) => {
                  // Find the task by id, as other changes may have moved it
                  const task = d.tasks.find((t) => t.id === id);
                  if (task) task.done = !task.done;
                })
              }
            />

            <input
              type="text"
              placeholder="What needs doing?"
              value={title}
              // highlight-start
              onChange={(e) =>
                changeDoc((d) => {
                  const index = d.tasks.findIndex((t) => t.id === id);
                  updateText(d, ["tasks", index, "title"], e.target.value);
                })
              }
              // highlight-end
              style={done ? { textDecoration: "line-through" } : {}}
            />
          </div>
        ))}
      </div>
    </>
  );
}
```

## Checking your work

We've finished wiring up the UI, and we've got link sharing via the URL hash and local storage. You should be able to create new tasks, toggle their done state, and update the description, then reload the page, or open the URL in a new tab, and see your changes.

Next, to sync over the network.

*See the [code for this step](https://github.com/automerge/automerge-repo-quickstart/compare/tutorial/02-load-by-url...tutorial/03-react).*
