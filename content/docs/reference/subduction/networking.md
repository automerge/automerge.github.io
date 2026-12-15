---
title: Networking
template: docs
---

Subduction comes with built-in network adapters for websockets and
`MessageChannel`. The interface is pretty simple though so you can implement
your own.

## WebSocket Client

```typescript
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { WebSocketNetworkAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const server = new WebSocketNetworkAdapter(
  "wss://subduction.sync.inkandswitch.com",
  {
    retry: { initialMs: 500, maxMs: 30_000 },
    connectTimeoutMilliseconds: 10_000,
    settleAfterMilliseconds: 10_000,
  }
)
const backend = new SubductionBackend({ storage, network: [server] })
await server.connected()
```

## WebSocket Server

```typescript
import { WebSocketServer } from "ws"
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { WebSocketListenerAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const wss = new WebSocketServer({ port: 8080 })
const listener = new WebSocketListenerAdapter(wss, {
  audience: { serviceName: "localhost:8080" },
  handshakeTimeoutMilliseconds: 10_000, // default
})
const backend = new SubductionBackend({ storage, network: [listener] })
```

### Usage with `express`

```typescript
import express from "express"
import { WebSocketServer } from "ws"
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { WebSocketListenerAdapter } from "@automerge/automerge-repo-subduction-network-websocket"

const wss = new WebSocketServer({ noServer: true })
const listener = new WebSocketListenerAdapter(wss, {
  audience: { serviceName: "localhost:8080" },
})
const backend = new SubductionBackend({ storage, network: [listener] })

const app = express()
const server = app.listen(8080)
server.on("upgrade", (request, socket, head) => {
  wss.handleUpgrade(request, socket, head, ws => {
    wss.emit("connection", ws, request)
  })
})
```

## MessageChannel

Use `@automerge/automerge-repo-subduction-network-messagechannel` to connect two
browser `Repo`s (such as a page and a Web Worker or iframe) over a pair of
`MessagePort`s. Both ends initiate the handshake, so the setup is symmetric:

```typescript
import { SubductionBackend } from "@automerge/automerge-repo-subduction"
import { MessageChannelNetworkAdapter } from "@automerge/automerge-repo-subduction-network-messagechannel"

const { port1, port2 } = new MessageChannel()
const adapter = new MessageChannelNetworkAdapter(port1)
backend.addNetworkAdapter(adapter)

// Transfer `port2` to the worker/iframe, which passes it to its own
// `new MessageChannelNetworkAdapter(port2)` and `backend.addNetworkAdapter(...)`.
worker.postMessage("connect", [port2])
await adapter.connected()
```

By default, peers discover each other using the service name
`automerge-repo-messagechannel`; pass `{ expectedPeerId }` as the second
argument to pin a known peer identity. Removing the adapter (or shutting down
the repo) closes its port.

## Custom Network Adapters

The core responsibility of a `NetworkAdapter` is to provide `Transport`s to 
the backend. The `Transport` interface looks like this:

```typescript
export interface Transport {
  sendBytes(bytes: Uint8Array): Promise<void>
  recvBytes(): Promise<Uint8Array>
  disconnect(): Promise<void>
  onDisconnect(callback: () => void): void
}
```

The `NetworkAdapter` interface itself looks like this:

```typescript
export interface NetworkAdapter {
  start(host: NetworkAdapterHost): void
  stop(): Promise<void>
}
```

The `start()` method is called by the `SubductionBackend` when it boots up. To
provide a `Transport` to the backend then you need to call methods on the 
`host`. 

There are two ways to provide `Transport`s: accepting incoming connections, and
providing a dialer.

### Dialers

Inside `start(host)` you can call `host.dial(..)` synchronously to register a
"dialer" which knows how to make outbound connections somewhere. For example:

```typescript
class MyAdapter implements NetworkAdapter {
  start(host: NetworkAdapterHost) {
    // Outbound: Subduction handles authentication, retries, and teardown
    const dialHandle = host.dial(
      { connect: async signal => openMyTransport(signal) },
      { audience: { serviceName: "example.com" } } // or { expectedPeerId }
    )
  }

  async stop() {}
}
```

Here `openMyTransport(signal: AbortSignal)` returns a `Promise<Transport>`.

The responsibility of a dialer is to make outbound connections in `connect`.
Subduction will drive those outbound connections. Subduction will also handle
reconnect logic (which can be configured). This means that subduction is aware
of when there are outbound connection attempts and can thus inform
`automerge-repo` of this fact so that documents don't appear as unavailable
whilst ongoing outbound connections are occurring. (Register startup dialers
synchronously inside `start()` rather than after an `await`, so Subduction knows
about them before document lookups settle.)

`host.dial(dialer, options)` takes two arguments and returns a `DialHandle`
(`status`, `subscribe()`, `retryNow()`, `close()`):

- `dialer`: `{ connect(signal: AbortSignal): Promise<Transport> }` — opens a
  fresh `Transport` for a single attempt, without authenticating or retrying.
- `options`:
  - `audience` *(required)*: `{ serviceName: string }` (peer discovery) or
    `{ expectedPeerId: PeerId }` (require a specific peer identity).
  - `retry` *(optional)*: `{ initialDelayMilliseconds?, maxDelayMilliseconds?, healthyAfterMilliseconds? }` — omit to disable automatic retries.
  - `attemptTimeoutMilliseconds` *(optional)*: timeout for opening and
    authenticating a single attempt.
  - `settleAfterMilliseconds` *(optional)*: maximum time this dialer holds
    document lookups open while connecting or recovering; omit to never block
    lookups.
  - `rediscoverOnReconnect` *(optional, default `false`)*: allow discovery to
    accept a different peer ID when reconnecting.

### Listeners

Listening is somewhat simpler: attach your connection listener in `start()`,
hand each incoming connection to `host.accept(transport, audience)`, and detach
your listener in `stop()`:

```typescript
class MyAdapter implements NetworkAdapter {
  #onConnection?: (wire: MyWire) => void

  constructor(private server: MyServer) {}

  start(host: NetworkAdapterHost) {
    this.#onConnection = wire => {
      void host
        .accept(wrapAsTransport(wire), { serviceName: "example.com" })
        .catch(err => console.error("handshake failed", err))
    }
    this.server.on("connection", this.#onConnection)
  }

  async stop() {
    // Detach adapter-local listeners; Subduction closes active wires
    if (this.#onConnection) {
      this.server.off("connection", this.#onConnection)
    }
  }
}
```
