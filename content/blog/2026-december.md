---
title: "This Month in Automerge: December '26"
description: Automerge Repo 3.0 is out, Automerge 3.6 brings signed history and view points, Keyhive gets published keys and a post-quantum plan, and our Q1 community call is on the calendar.
date: 2026-12-21
template: blog
---

## ✨ Highlights

Another big month for releases: Automerge Repo 3.0 is out! We're putting together a dedicated post about it, but for now, just know that it's there and we'll have more to say about it in the new year!

- [Automerge Repo 3.0][repo 3.0.0] is out, rebuilt on [Subduction], with optional end-to-end encryption through [Keyhive].
- [Automerge 3.6][am 3.6.0] can sign the history of a document, and adds _view points_ for reading under a mask.
- Keyhive swapped out a global key for scoped published keys, sped up Keyline, plus [a lab note][quantum of solace] on our plan for post-quantum Keyhive.

As always, the community hangs out in [the Automerge Discord][AM Discord]. Come say hi, and let us know if you'd like something included in the next edition!

## 📺 Community Call

Our first community call of 2027 is on **January 15 at 16:00 UTC**. [RSVP on Luma][Q1 call], or follow [the Automerge calendar][AM luma] to hear about future calls.

## 📦 Automerge Repo 3.0

After a lot of hard work from [Alex Good], [Fintan Halpenny], [Alex Currie-Clark], [Orion Henry], [John Mumm], and [Brooklyn Zelenka], [`@automerge/automerge-repo` v3.0.0][repo 3.0.0] went out this month 🎉 Thank you also to [Darcy Parker], whose steady stream of fixes runs all through this release, to [Maciek Sakrejda] for keeping v2 document IDs looking the way they did ([#788][repo-788]), and to everyone who contributed code, and those that tried the pre-releases.

Repo 3.0 is the biggest change to Automerge Repo to date. It gives a lot more freedom in the networking and storage backends, and has support for doc types beyond Automerge. It uses [Sedimentree] as the basic unit of sync, and ships with [Subduction] as the default sync implementation. This enables things like end-to-end encryption, syncing heterogeneous doc types, and more efficient sync servers.

Here's a short example of what setting up a repo looks like under repo 3.0:

```ts
import { Repo } from "@automerge/automerge-repo"
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { IndexedDBStorageAdapter } from "@automerge/automerge-repo-subduction-storage-indexeddb"
import { WebSocketNetworkAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const backend = new SubductionBackend({
  storage: new IndexedDBStorageAdapter(),
  network: [new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com")],
})
const repo = new Repo({ backend })

const handle = await repo.create({ count: 0 })
await handle.change(doc => {
  doc.count++
})
```

You can find the full list of updates in [the changelog][repo 3.0.0], and the [migration guide][repo migration] walks through what changes in your code. The docs on this site are now updated for v3, including [the tutorial][tutorial], the [Subduction reference][subduction docs], and the editor bindings.

### Keyhive Support

The Keyhive integration now lives in the automerge-repo repository, as `@automerge/automerge-repo-keyhive` (`0.9.0-alpha.3`, on the `next` npm tag). Please note that **the old standalone [automerge-repo-keyhive repository][old ARK] is now deprecated**. `KeyhiveBackend` wraps a Subduction backend, and adds encryption and access control. Each handle gets a `keyhive()` method for managing its members:

```ts
import { Repo } from "@automerge/automerge-repo"
import { initKeyhiveWasm, KeyhiveBackend } from "@automerge/automerge-repo-keyhive"
import { Power } from "@keyhive/keyhive/slim"

initKeyhiveWasm()

const backend = await KeyhiveBackend.load({ storage, network })
const repo = new Repo({ backend })

const handle = await repo.create({ text: "for your eyes only" })

await handle.keyhive().addMemberFromContactCard(aliceCard, Power.read())
await handle.keyhive().revokeMember(aliceId)
```

[John Mumm] did most of the work on the integration ([#789][repo-789]), along with a lot of smaller fixes to make it feel snappy. The Keyhive integration is still an alpha: the API may change, and we still have a red team audit coming next year. Being very cautious with security is always a good idea, so use at your own risk at this stage.

### Editor Bindings

[Alex Good] updated the text editor bindings for Repo 3.0: [`@automerge/automerge-codemirror` v0.4.0][codemirror] and [`@automerge/prosemirror` v0.3.0][prosemirror]. CodeMirror now declares `@codemirror/state` and `@codemirror/view` as peer dependencies, so you no longer end up with two copies of CodeMirror's state. The [quickstart] has moved to the v3 release candidates as well, thanks to [Alex Currie-Clark][acurrieclark].

## {{include:logo-icon}} Automerge

[Automerge 3.6.0][am 3.6.0] for JavaScript and `automerge` 0.13.0 for Rust are out. They also include [author masking][November post], which we covered last month.

### Optional Signed History

[Fintan Halpenny][fintan] and [Alex Good] added _attestation_: an attested document signs its history with Ed25519, so anyone who receives it can check who wrote each change ([#1742][am-1742], [#1751][am-1751]). If your app supplies a signing key, changes will be signed on a rolling basis.

```js
let doc = Automerge.init({ attested: true, author })
doc = Automerge.change(doc, d => {
  d.title = "Signed, sealed, delivered"
})

const requests = Automerge.signingRequests(doc)
const signatures = await Promise.all(
  requests.map(async ({ message }) => ({ message, signature: await sign(message) })),
)

const { doc: signed, outcome } = Automerge.insertSignatures(doc, signatures)
outcome.status // "completed"
```

Signing each keystroke would be a lot of extra data, so we only retain the last signature per author session and the rest are covered by the parent hashes. There's research happening to extend cryptographic proofs, so stay tuned for more!

### View Points

[Fintan Halpenny][fintan] also added `ViewPoint`, which pairs a document's heads with a _write frontier_ (the masking boundary from [last time][November post]) ([#1767][am-1767], [#1807][am-1807], [#1811][am-1811]). `view`, `diff`, and the other read functions accept a view point as well as bare heads. A view now keeps showing the same document even if you later mask or reveal an author, and `diff` between two view points tells you what a mask hides or reveals.

### First Time Contributors

Many thanks to some first-time contributors:

- [bxff] tracked down why `clone` followed by `changeAt` could show duplicated text, and wrote the regression tests that shipped with the fix ([#1295][am-1295], [#1510][am-1510]).
- [Felix Uhl][iFreilicht] fixed `0.9999999999999999` turning into `0` when written from JS ([#1617][am-1617]).
- [Henrik Eneroth][eneroth] fixed `updateSpans` keeping the wrong items when it shortens a block's parents ([#1810][am-1810]).
- [Vasilii Demidenok][define-null] fixed the legacy `Op` serde serialization, which wrote the wrong field count for deletes and marks and broke CBOR ([#1752][am-1752]).

## 🗝️🐝 Keyhive

[Keyhive] is our access control and encryption layer for Automerge and other CRDTs. The changes below ship in [`@keyhive/keyhive` v0.11.0][keyhive npm] and [`keyhive_core` v0.15.0][keyhive crate]. There is now a new top level [`keyhive`][keyhive facade] crate which is where we plan to put quality of life APIs built out of the constrained (easier to verify) core.

### Published Keys

[Last time][November post] we showed how to make a document public to an app by hand, and promised an API for it. That API is now available.

You make a group (called _Anyone_ in [the design doc][published keys]), _publish_ it, and share documents with it. It's scoped to just those documents, so there is no longer a single worldwide key for public docs. Publishing gives you a key that works like the long random string at the end of an unlisted Google Docs or Excalidraw link: whoever has it can read every document shared with the group, including ones shared later, and you can withdraw it with `unpublish`.

```js
import { MemberedId, Power } from "@keyhive/keyhive"

const anyone = await keyhive.generateGroup([])
const key = await keyhive.publish(MemberedId.group(anyone))
const link = key.toBytes()

await keyhive.addMember(anyone.toIdentifier(), MemberedId.document(docId), Power.read())
```

Readers pass the key to `importPublishedKey`, and `canRead` tells your app whether to show a document. The Rust API has the same methods. Each shared document costs a single group key leaf, however many people hold the key, and an encoded key is now 801 bytes. Anyone holding the key can share their own documents with Anyone, not only whoever published it. The same pattern works for public invite links and quarantines.

This also sets up the pattern for doing invite links with broader permissions.

### Hardening

We're always hardening the system. This month's changes include:

- **Padding.** Content now uses [Padmé] padding, which is the same as what's used in iMessage and others. It costs about 12% overhead on average, and makes compression oracles more difficult to exploit ([#339][kh-339]).
- **Zeroization.** We did an audit and found a few places that secrets were left in memory; they're now overwritten with zeroes when they're no longer needed ([#312][kh-312]).

### Faster Keyline

[Brooke Zelenka] wrote a more aggressive in-memory Keyline (membership evaluator), and moved the prior one to be a simpler reference implementation ([#404][kh-404]). The first query after an insert went from 24.6 ms to 73 µs, and ingesting certificates one at a time went from 25 s to 5.8 ms. There's a lot of low hanging fruit, and we expect to continue to speed up Keyline over time.

### Post-Quantum

On December 9, we published [_Quantum of Solace_][quantum of solace], a lab note sharing our current thinking on what a post-quantum Keyhive would look like. It's not a formal announcement, and the details could still change. Keyhive's secrets are long-lived, and some of its signatures can never be rotated, so "harvest now, decrypt later" is a real concern for our use case. 

### Rain Diagrams

We also published [_Rain Diagrams_][rain diagrams], which build on the [_Certflow Diagrams_][certflow diagrams] from the previous note. Certflow diagrams show who can do what at a single point in time. Rain diagrams merge them with sequence diagrams, so you can watch authority drip down the page as delegations and revocations happen. Both can be written in plain text, and the toolkit for drawing them is on GitHub at [inkandswitch/rain][rain].

## 🌱 Around the Ecosystem

### Ink & Switch Dispatch

The [latest Ink & Switch Dispatch][dispatch 021] looks back at 2026, including Automerge, Keyhive, Subduction, and Patchwork.

# 📬 Get in Touch

Are you building something with Automerge? We'd love to hear about it! Drop us a line in [the Discord][AM Discord]. Knowing how Automerge is used in the wild is how we decide what to build next.

If Automerge is important to your product or organization, consider sponsoring its development: reach out to the team at [hello@inkandswitch.com][I&S email].

---

Happy holidays, and see you in 2027 👋

— The Automerge Core Team

<!-- External Links -->

[acurrieclark]: https://github.com/acurrieclark
[Alex Currie-Clark]: https://github.com/acurrieclark
[Alex Good]: https://github.com/alexjg
[am 3.6.0]: https://github.com/automerge/automerge/releases/tag/js%2Fautomerge-3.6.0
[AM Discord]: https://discord.gg/zKGe4DCfgR
[AM luma]: https://luma.com/automerge
[am-1011]: https://github.com/automerge/automerge/issues/1011
[am-1295]: https://github.com/automerge/automerge/pull/1295
[am-1510]: https://github.com/automerge/automerge/pull/1510
[am-1545]: https://github.com/automerge/automerge/pull/1545
[am-1582]: https://github.com/automerge/automerge/pull/1582
[am-1604]: https://github.com/automerge/automerge/pull/1604
[am-1614]: https://github.com/automerge/automerge/pull/1614
[am-1617]: https://github.com/automerge/automerge/pull/1617
[am-1721]: https://github.com/automerge/automerge/pull/1721
[am-1722]: https://github.com/automerge/automerge/pull/1722
[am-1723]: https://github.com/automerge/automerge/pull/1723
[am-1742]: https://github.com/automerge/automerge/pull/1742
[am-1751]: https://github.com/automerge/automerge/pull/1751
[am-1752]: https://github.com/automerge/automerge/pull/1752
[am-1764]: https://github.com/automerge/automerge/pull/1764
[am-1767]: https://github.com/automerge/automerge/pull/1767
[am-1800]: https://github.com/automerge/automerge/pull/1800
[am-1801]: https://github.com/automerge/automerge/pull/1801
[am-1807]: https://github.com/automerge/automerge/pull/1807
[am-1810]: https://github.com/automerge/automerge/pull/1810
[am-1811]: https://github.com/automerge/automerge/pull/1811
[am-1823]: https://github.com/automerge/automerge/pull/1823
[am-1825]: https://github.com/automerge/automerge/pull/1825
[am-1828]: https://github.com/automerge/automerge/pull/1828
[Brooke Zelenka]: https://github.com/expede
[Brooklyn Zelenka]: https://github.com/expede
[bxff]: https://github.com/bxff
[certflow diagrams]: https://www.inkandswitch.com/keyhive/notebook/07/
[codemirror]: https://github.com/automerge/automerge-codemirror/releases/tag/v0.4.0
[Darcy Parker]: https://github.com/darcyparker
[define-null]: https://github.com/define-null
[dispatch 021]: https://www.inkandswitch.com/newsletter/dispatch-021/
[eneroth]: https://github.com/eneroth
[ept]: https://github.com/ept
[fintan]: https://github.com/FintanH
[Fintan Halpenny]: https://github.com/FintanH
[Hexane]: https://crates.io/crates/hexane
[I&S email]: mailto:hello@inkandswitch.com
[iFreilicht]: https://github.com/iFreilicht
[John Mumm]: https://github.com/jtfmumm
[Keyhive]: https://github.com/inkandswitch/keyhive
[keyhive crate]: https://crates.io/crates/keyhive_core
[keyhive facade]: https://crates.io/crates/keyhive
[keyhive npm]: https://www.npmjs.com/package/@keyhive/keyhive
[kh-312]: https://github.com/inkandswitch/keyhive/pull/312
[kh-329]: https://github.com/inkandswitch/keyhive/pull/329
[kh-330]: https://github.com/inkandswitch/keyhive/pull/330
[kh-331]: https://github.com/inkandswitch/keyhive/pull/331
[kh-332]: https://github.com/inkandswitch/keyhive/pull/332
[kh-336]: https://github.com/inkandswitch/keyhive/pull/336
[kh-338]: https://github.com/inkandswitch/keyhive/pull/338
[kh-339]: https://github.com/inkandswitch/keyhive/pull/339
[kh-345]: https://github.com/inkandswitch/keyhive/pull/345
[kh-346]: https://github.com/inkandswitch/keyhive/pull/346
[kh-365]: https://github.com/inkandswitch/keyhive/pull/365
[kh-385]: https://github.com/inkandswitch/keyhive/pull/385
[kh-394]: https://github.com/inkandswitch/keyhive/pull/394
[kh-396]: https://github.com/inkandswitch/keyhive/pull/396
[kh-401]: https://github.com/inkandswitch/keyhive/pull/401
[kh-402]: https://github.com/inkandswitch/keyhive/pull/402
[kh-404]: https://github.com/inkandswitch/keyhive/pull/404
[kh-409]: https://github.com/inkandswitch/keyhive/pull/409
[kh-415]: https://github.com/inkandswitch/keyhive/pull/415
[kh-418]: https://github.com/inkandswitch/keyhive/pull/418
[Maciek Sakrejda]: https://github.com/msakrejda
[minimized tree store]: https://github.com/inkandswitch/subduction/blob/main/design/minimized_tree_store.md
[November post]: /blog/2026-november/
[old ARK]: https://github.com/automerge/automerge-repo-keyhive
[Orion Henry]: https://github.com/orionz
[Padmé]: https://arxiv.org/abs/1806.03160
[pq branch]: https://github.com/inkandswitch/keyhive/tree/pq
[prosemirror]: https://github.com/automerge/automerge-prosemirror/releases/tag/v0.3.0
[published keys]: https://github.com/inkandswitch/keyhive/blob/main/design/patterns/published-keys.md
[Pushwork]: https://github.com/inkandswitch/pushwork
[pushwork-59]: https://github.com/inkandswitch/pushwork/pull/59
[pvh]: https://github.com/pvh
[Q1 call]: https://luma.com/tn32f6eb
[quantum of solace]: https://www.inkandswitch.com/keyhive/notebook/09/
[quickstart]: https://github.com/automerge/automerge-repo-quickstart
[rain]: https://github.com/inkandswitch/rain
[rain diagrams]: https://www.inkandswitch.com/keyhive/notebook/08/
[repo 3.0.0]: https://github.com/automerge/automerge-repo/releases/tag/v3.0.0
[repo migration]: /docs/guides/migrating-from-automerge-repo-2-to-automerge-repo-3/
[repo-788]: https://github.com/automerge/automerge-repo/pull/788
[repo-789]: https://github.com/automerge/automerge-repo/pull/789
[repo-800]: https://github.com/automerge/automerge-repo/pull/800
[repo-805]: https://github.com/automerge/automerge-repo/pull/805
[repo-806]: https://github.com/automerge/automerge-repo/pull/806
[repo-819]: https://github.com/automerge/automerge-repo/pull/819
[repo-824]: https://github.com/automerge/automerge-repo/pull/824
[repo-825]: https://github.com/automerge/automerge-repo/pull/825
[repo-827]: https://github.com/automerge/automerge-repo/pull/827
[repo-828]: https://github.com/automerge/automerge-repo/pull/828
[repo-837]: https://github.com/automerge/automerge-repo/pull/837
[repo-838]: https://github.com/automerge/automerge-repo/pull/838
[sd-299]: https://github.com/inkandswitch/subduction/pull/299
[sd-342]: https://github.com/inkandswitch/subduction/pull/342
[sd-368]: https://github.com/inkandswitch/subduction/pull/368
[sd-397]: https://github.com/inkandswitch/subduction/pull/397
[sd-400]: https://github.com/inkandswitch/subduction/pull/400
[sd-401]: https://github.com/inkandswitch/subduction/pull/401
[sd-402]: https://github.com/inkandswitch/subduction/pull/402
[sd-403]: https://github.com/inkandswitch/subduction/pull/403
[sd-425]: https://github.com/inkandswitch/subduction/pull/425
[sd-440]: https://github.com/inkandswitch/subduction/pull/440
[sd-445]: https://github.com/inkandswitch/subduction/pull/445
[sd-457]: https://github.com/inkandswitch/subduction/pull/457
[sd-459]: https://github.com/inkandswitch/subduction/pull/459
[sd-465]: https://github.com/inkandswitch/subduction/pull/465
[Sedimentree]: https://github.com/inkandswitch/subduction/blob/main/design/sedimentree.md
[Subduction]: https://github.com/inkandswitch/subduction
[subduction docs]: /docs/reference/subduction/
[subduction npm]: https://www.npmjs.com/package/@automerge/subduction
[tutorial]: /docs/tutorial/
