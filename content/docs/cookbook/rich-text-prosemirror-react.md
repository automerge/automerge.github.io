---
title: Prosemirror + React + Automerge
template: docs
---

Automerge supports rich text editing on top of [ProseMirror](https://prosemirror.net/). This guide will show you how to set up a simple collaborative rich text editor in React using Automerge and ProseMirror.

All the code here can be found in the runnable example at https://github.com/automerge/automerge-prosemirror/tree/main/examples/react

This guide assumes you already have a React app configured with Automerge Repo — exporting `repo`, `RepoProvider`, and `useDocHandle` from `src/repo.ts` via `createRepoHooks(repo)`. See [Framework Bindings](/docs/reference/repositories/framework-bindings/#react) and [Library Initialization](/docs/reference/library-initialization/) if you haven't set that up yet.

First, install the ProseMirror dependencies:

```bash
npm install @automerge/prosemirror prosemirror-example-setup prosemirror-model prosemirror-state prosemirror-view
```

Next, make sure the document you open or create has a `text` string field to hold the rich text content. For example, in `src/main.tsx` you can load the document URL from the browser's hash fragment or create a new document:

```tsx title="src/main.tsx"
const rootDocUrl = document.location.hash.substring(1)
let handle
if (isValidAutomergeUrl(rootDocUrl)) {
  handle = await repo.find(rootDocUrl)
} else {
  handle = await repo.create({ text: "" })
}
const docUrl = handle.url
document.location.hash = docUrl
```

Pass `docUrl` to your `<App docUrl={docUrl} />` component wrapped in `<RepoProvider value={repo}>`.

Now we're going to create the ProseMirror editor in `src/App.tsx`. ProseMirror manages its own UI and state and just needs a DOM element to mount into. We'll use `useRef` for the mount element and `useDocHandle` from `./repo` to get the `DocHandle` (which is ready as soon as it's returned):

```tsx title="src/App.tsx"
import { type AutomergeUrl } from "@automerge/automerge-repo"
import { useDocHandle } from "./repo"
import { useEffect, useRef } from "react"
import { EditorState } from "prosemirror-state"
import { EditorView } from "prosemirror-view"
import { exampleSetup } from "prosemirror-example-setup"
import { init } from "@automerge/prosemirror"
import "prosemirror-example-setup/style/style.css"
import "prosemirror-menu/style/menu.css"
import "prosemirror-view/style/prosemirror.css"
import "./App.css"

function App({ docUrl }: { docUrl: AutomergeUrl }) {
  const editorRoot = useRef<HTMLDivElement>(null)
  const handle = useDocHandle<{ text: string }>(docUrl)

  useEffect(() => {
    let view: EditorView | undefined

    if (editorRoot.current != null && handle != null) {
      // This is the integration with Automerge
      const { pmDoc, schema, plugin } = init(handle, ["text"])
      view = new EditorView(editorRoot.current, {
        state: EditorState.create({
          schema,
          plugins: [...exampleSetup({ schema }), plugin],
          doc: pmDoc,
        }),
      })
    }
    return () => {
      if (view != null) {
        view.destroy()
      }
    }
  }, [editorRoot, handle])

  return <div id="editor" ref={editorRoot}></div>
}

export default App
```

At this point if you run the application you'll find that there's a working prosemirror editor but it looks rubbish. Add the following to `src/App.css` and things will look a lot better:

```css title="src/App.css"
#root {
  max-width: 1280px;
  margin: 0 auto;
  padding: 2rem;
  display:flex;
  flex-direction: column;
  width: 100%;
  height: 100vh;
}

/* center the editor inside the #root */
#editor {
  margin: 0 auto;
  width: 100%;
  max-width: 800px;
  flex: 1;
  background-color: #f8f9fa;
  color: #333;
}
```

Alright, now we're ready to collaborate, you can load up the app in a different tab, or a different browser (the URL will contain a document URL after the `#`), and you can see changes being merged from one side to the other.
