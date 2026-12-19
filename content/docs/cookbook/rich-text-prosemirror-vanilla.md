---
title: Prosemirror + VanillaJS + Automerge
template: docs
---

Automerge supports rich text using [ProseMirror](https://prosemirror.net/). This guide will show you how to set up a simple collaborative rich text editor in a vanilla JS app, where "vanilla" means plain JavaScript without any UI frameworks.

A complete runnable example can be found at https://github.com/automerge/automerge-prosemirror/tree/main/examples/vanilla

This guide assumes you already have a project configured with Automerge Repo exporting a `repo` instance from `repo.js`. See [Library Initialization](/docs/reference/library-initialization/) and [Repositories](/docs/reference/repositories/) if you haven't set that up yet.

First, install the ProseMirror dependencies:

```bash
npm install @automerge/prosemirror prosemirror-example-setup prosemirror-model prosemirror-state prosemirror-view
```

We'll assume you have `index.html` and `main.js`.

Put the following in `index.html`:

```html title="index.html"
<!doctype html>
<html lang="en">
  <head>
    <title>Prosemirror + Automerge</title>
  </head>
  <body>
    <div id="editor"></div>
    <script type="module" src="/main.js"></script>
  </body>
</html>
```

In `main.js`, we'll store the Automerge URL for the document we are editing in the browser's URL hash so we can share it with others to collaborate:

```js title="main.js"
import { isValidAutomergeUrl } from "@automerge/automerge-repo"
import { init } from "@automerge/prosemirror"
import { EditorState } from "prosemirror-state"
import { EditorView } from "prosemirror-view"
import { exampleSetup } from "prosemirror-example-setup"
import "prosemirror-example-setup/style/style.css"
import "prosemirror-menu/style/menu.css"
import "prosemirror-view/style/prosemirror.css"
import { repo } from "./repo"

// Get the document ID from the URL fragment if it's there. Otherwise, create
// a new document and update the URL fragment to match.
let handle
const docUrl = window.location.hash.slice(1)
if (docUrl && isValidAutomergeUrl(docUrl)) {
  handle = await repo.find(docUrl)
} else {
  handle = await repo.create({ text: "" })
  window.location.hash = handle.url
}
```

At this point we have a document handle with a fully loaded Automerge document, now we need to wire up a ProseMirror editor.

```js title="main.js"
// This is the integration with Automerge.
const { schema, pmDoc, plugin } = init(handle, ["text"])

// This is the ProseMirror editor.
const view = new EditorView(document.querySelector("#editor"), {
  state: EditorState.create({
    schema,
    doc: pmDoc, // Note that we initialize using the mirror
    plugins: [...exampleSetup({ schema }), plugin],
  }),
})
```

Now, you can open `index.html` in your browser and start editing the document. If you open the same URL in another browser window, you should see the changes you make in one window reflected in the other.
