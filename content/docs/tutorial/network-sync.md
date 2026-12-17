---
title: Network Sync
template: docs
---

## Collaborating over the internet

Thus far, our documents have only been stored locally, and our tabs can't see each other's changes. Automerge treats all network adapters similarly: they are just peers you may choose to synchronize documents with.

One straightforward way of getting data to other people is to send it to the cloud; then they can come along and fetch the data at their leisure.

When you configure automerge to run on an internet server, listen for connections, and store data on disk, then we call that a "sync server". There's nothing really special about a sync server: it runs the exact same version of Automerge as you run locally. With a little configuration work, you could even connect to multiple sync servers and choose what data you want to send.

The Automerge team provides a public community sync server at `wss://subduction.sync.inkandswitch.com`. For production software, you should run your own server, but for prototyping and development you are welcome to use ours on an "as-is" basis.

### Exercise

#### Connect to a sync server via a websocket

This is as simple as adding a `WebSocketNetworkAdapter` to your backend's `network` list. We'll do this at creation time, but remember you can add and remove adapters later, too.

#### Solution

```ts title="src/repo.ts"
import "@automerge/subduction"; // initializes Subduction's WASM
import { Repo, createRepoHooks } from "@automerge/react";
import { SubductionBackend } from "@automerge/automerge-repo-subduction";
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb";
// highlight-next-line
import { WebSocketNetworkAdapter } from "@automerge/automerge-repo-subduction-network-websocket";

const backend = new SubductionBackend({
  storage: new IndexedDBStorageAdapter(),
  // highlight-start
  network: [
    new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com"),
  ],
  // highlight-end
});

export const repo = new Repo({ backend });

// Hooks typed for this repo. Import these rather than the ones from @automerge/react.
export const { RepoProvider, useRepo, useDocument } = createRepoHooks(repo);
```

Now, when the Repo sees any changes it will sync them over a websocket connection to the sync server, and any other process can connect to that server and use the URL to get the changes we've made.

<div class="caution">

#### Caution
 `subduction.sync.inkandswitch.com` is provided by the Automerge project as a public sync server for you to experiment with. This is not a private instance, and as an experimental service has no reliability or data safety guarantees. Feel free to use it for demos and prototyping, but run your own sync server for production apps.

</div>

To see this in action, open the same URL (including the document ID) in another tab, a different browser, or on a different device. Unlike the local-only version, you'll now see the data updates synced across _all_ open clients.

{{ figure ![Screen capture of two browser windows side-by-side showing the same app titled "Automerge Task List". As the user clicks buttons, enters text or checks boxes in one window, their changes show up immediately in the other window.](/docs/tutorial/task-list-sync.webm) Collaboration via the sync server }}

## Network Not Required

Now that the Repo is syncing changes remotely, what happens when the websocket connection is unavailable?

Since the repo stores documents locally with the `IndexedDBStorageAdapter`, methods like `Repo.find` will consult local storage to retrieve/modify documents, so clients can create new documents while disconnected, and any clients who've already loaded a given document will still be able to make changes to it while offline.

Once connectivity has been re-established, the Repo will sync any local changes with those from remote peers, so everyone ultimately sees the same data.

Go ahead and experiment with this by opening your site in two browsers, turning off wifi, making some changes, and turning it back on.

*See the [code for this step](https://github.com/automerge/automerge-repo-quickstart/compare/tutorial/03-react...tutorial/04-network-sync).*
