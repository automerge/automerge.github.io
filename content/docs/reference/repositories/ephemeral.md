---
title: Ephemeral Data & Presence
template: docs
---

Automerge encourages you to persist most of your application state. Sometimes
however there is state which it doesn't make any sense to persist — for example,
state that changes extremely fast or is only meaningful during a live session,
such as cursor positions or online indicators. We refer to this kind of data as
"ephemeral data".

Ephemeral data is associated with a particular document, so you send and receive
it through a `DocHandle`. (If you need ephemeral messaging with no associated
document, you can create a blank document and use that.)

In V3, ephemeral messaging is provided as a backend handle extension — it is
included on every handle from [`SubductionBackend`](/docs/reference/subduction/)
and absent on `MemoryBackend`.

## Sending

```typescript
const handle = await repo.find("<some url>")
handle.broadcast({
  cursor: 42,
})
```

The value passed to `broadcast()` is CBOR-encoded, so you can send any
CBOR-encodable JavaScript data. Keep in mind:

- Messages are **best-effort and not persisted**; send failures are logged rather
  than thrown.
- Encoded messages are limited to **64 KiB**, and `broadcast()` throws if the
  value cannot be CBOR-encoded (such as a function or circular object).
- Broadcasts are **scoped to the whole document** (broadcasting on a
  [sub-handle](/docs/reference/repositories/sub-handles/) reaches every handle
  of that document) and become a no-op after `repo.shutdown()`.

## Receiving

Listen to the `"ephemeral-message"` event on the `DocHandle`:

```typescript
const handle = await repo.find("<some url>")
handle.on("ephemeral-message", ({ handle, senderId, originId, message }) => {
  console.log(
    "from",
    senderId,
    "repo",
    originId,
    "on",
    handle.url,
    "got ephemeral message:",
    message
  )
})
```

The received message is decoded from CBOR before being passed to your listener.
A `Repo` never receives its own broadcasts.

Each payload carries two identifiers:

- `senderId`: the authenticated `PeerId` of the backend that signed the message
  (even if relayed). Multiple `Repo`s — such as browser tabs sharing a signer —
  may share one `senderId`.
- `originId`: the sending `Repo`'s `repo.id` (claimed by the sender, not
  authenticated), used to tell those `Repo`s apart.

## Presence

For higher-level session state (online peers, cursors, heartbeats, and automatic
timeout pruning), use `Presence`:

```typescript
import {
  Presence,
  peerStateKey,
  originIdentity,
  senderIdentity,
} from "@automerge/automerge-repo"

const presence = new Presence<{ cursor: number }>({ handle })
presence.start({ initialState: { cursor: 0 } })

// Broadcast updates to a single channel
presence.broadcast("cursor", 42)

// Listen for peer updates and expirations
presence.on("update", ({ senderId, originId, channel, value }) => {
  console.log(senderId, originId, channel, value)
})

presence.on("pruning", ({ pruned }) => {
  for (const { senderId, originId } of pruned) {
    console.log("peer timed out:", senderId, originId)
  }
})

// Inspect current peer states (returns a PeerStateView)
const peerStates = presence.getPeerStates()
const single = peerStates.value[peerStateKey({ senderId, originId })]

// Group per Repo/tab (default) or per authenticated peer
const byRepo = peerStates.getStates({ groupingFn: originIdentity })
const byPeer = peerStates.getStates({ groupingFn: senderIdentity })

// Announce departure and clean up timers/listeners
presence.stop()
```

`Presence` keeps one entry per publishing `Repo`, keyed by its authenticated
`senderId` together with its claimed `originId` (built with `peerStateKey`), so
one peer cannot overwrite or remove another peer's state.

In React and SolidJS apps, use the `usePresence` hook — see
[Framework Bindings](/docs/reference/repositories/framework-bindings/).
