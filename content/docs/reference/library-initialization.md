---
title: Library Initialization
template: docs
---

Both Automerge and Subduction are implemented in Rust and compiled to
WebAssembly for use in JavaScript environments. The default entrypoints of
`@automerge/automerge`, `@automerge/automerge-repo`,
`@automerge/automerge-repo-subduction`, and `@automerge/react` initialize their
WebAssembly modules automatically.

Unfortunately the way WebAssembly modules are loaded still varies across
environments and bundlers. This page describes how to configure common
environments, as well as the `/slim` [escape hatch](#the-escape-hatch) for
initializing WebAssembly manually when automatic loading isn't supported.

## Common Environments

### Node.js

In Node.js, WebAssembly is supported natively — just import the packages as
normal and you're good to go.

### Webpack

If you're building with Webpack, enable `asyncWebAssembly` in your
`webpack.config.js`:

```javascript
{
  experiments: {
    asyncWebAssembly: true,
  },
}
```

### Vite

In Vite, install `vite-plugin-wasm`, exclude the Automerge/Subduction packages
from dependency pre-bundling, and alias `@automerge/subduction` to its web
initializer if you use `@automerge/automerge-repo-subduction`:

```bash
npm install -D vite-plugin-wasm
```

```typescript title="vite.config.ts"
import { fileURLToPath } from "node:url"
import { defineConfig } from "vite"
import wasm from "vite-plugin-wasm"

export default defineConfig({
  plugins: [wasm()],
  resolve: {
    alias: [
      {
        find: /^@automerge\/subduction$/,
        replacement: fileURLToPath(
          new URL("./web.js", import.meta.resolve("@automerge/subduction"))
        ),
      },
    ],
  },
  optimizeDeps: {
    exclude: [
      "@automerge/automerge",
      "@automerge/automerge-repo",
      "@automerge/automerge-repo-subduction",
      "@automerge/subduction",
    ],
  },
})
```

### Unbundled (Vanilla) JS

If you'd rather use Automerge outside of a build tool, import the `/slim`
entrypoints and initialize both Automerge and Subduction's WebAssembly modules
explicitly:

```javascript
import { Repo, initializeWasm as initAutomerge } from "https://esm.sh/@automerge/automerge-repo/slim?bundle-deps"
import {
  SubductionBackend,
  initializeWasm as initSubduction,
} from "https://esm.sh/@automerge/automerge-repo-subduction/slim?bundle-deps"
import { IndexedDBStorageAdapter } from "https://esm.sh/@automerge/automerge-repo-subduction-storage-indexeddb?bundle-deps"
import { WebSocketNetworkAdapter } from "https://esm.sh/@automerge/automerge-repo-subduction-network-websocket?bundle-deps"

await Promise.all([
  initAutomerge(fetch("https://esm.sh/@automerge/automerge/dist/automerge.wasm")),
  initSubduction(fetch("https://esm.sh/@automerge/subduction/dist/subduction.wasm")),
])

const repo = new Repo({
  backend: new SubductionBackend({
    storage: new IndexedDBStorageAdapter(),
    network: [
      new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com"),
    ],
  }),
})
```

Note that in environments without top-level `await`, wrap the initialization and
setup inside an `async` function.

### Cloudflare Workers

Here you should be good to go by importing `@automerge/automerge` as normal.

<div class="caution">

#### A Word of Warning
If you see obscure-looking Rust stack traces complaining about being unable to create random bytes while constructing a UUID, this is because you are trying to create a document (either a new one, or loading or forking one) outside of a handler. Running that code inside a request handler resolves it.

</div>

### Deno

If your Deno instance allows filesystem access (the default for local
development), you can import Automerge from an `npm:` specifier directly:

```typescript
import * as Automerge from "npm:@automerge/automerge"
```

If your Deno process doesn't have filesystem permission, initialize the
WebAssembly module manually from base64:

```typescript
import { automergeWasmBase64 } from "npm:@automerge/automerge/automerge.wasm.base64.js"
import * as Automerge from "npm:@automerge/automerge/slim"

await Automerge.initializeBase64Wasm(automergeWasmBase64)
```

### Val.town

Val.town is a cloud-based Deno execution platform. Here's a minimal "val" that
fetches a document by ID and returns its contents as JSON:

```typescript
import { automergeWasmBase64 } from "npm:@automerge/automerge/automerge.wasm.base64.js"
import {
  Repo,
  initializeBase64Wasm as initAutomerge,
  isValidAutomergeUrl,
} from "npm:@automerge/automerge-repo/slim"
import {
  SubductionBackend,
  initializeBase64Wasm as initSubduction,
} from "npm:@automerge/automerge-repo-subduction/slim"
import { DummySubductionStorageAdapter } from "npm:@automerge/automerge-repo-subduction/helpers/DummySubductionStorageAdapter.js"
import { WebSocketNetworkAdapter } from "npm:@automerge/automerge-repo-subduction-network-websocket"
import { wasmBase64 as subductionWasmBase64 } from "npm:@automerge/subduction/wasm-base64"

await Promise.all([
  initAutomerge(automergeWasmBase64),
  initSubduction(subductionWasmBase64),
])

export default async function (req: Request): Promise<Response> {
  const docId = new URL(req.url).pathname.substring(1)
  const url = `automerge:${docId}`

  if (!isValidAutomergeUrl(url)) {
    return Response.error()
  }

  const repo = new Repo({
    backend: new SubductionBackend({
      storage: new DummySubductionStorageAdapter(),
      network: [
        new WebSocketNetworkAdapter("wss://subduction.sync.inkandswitch.com"),
      ],
    }),
  })

  try {
    const handle = await repo.find(url)
    return Response.json(handle.fullDoc())
  } finally {
    await repo.shutdown()
  }
}
```

## The escape hatch

If your environment doesn't support automatic WebAssembly module loading, you
can initialize WASM manually:

1. Switch your imports to the `/slim` entrypoints:
   - `@automerge/automerge/slim`
   - `@automerge/automerge-repo/slim` (also re-exports `Automerge`, `initializeWasm`, and `initializeBase64Wasm`)
   - `@automerge/automerge-repo-subduction/slim` (exports `initializeWasm` and `initializeBase64Wasm` for Subduction)
   - `@automerge/react/slim` (re-exports `Automerge`, `initializeWasm`, and `initializeBase64Wasm`)
2. Obtain the `.wasm` bytes (or base64 module) and pass them to `initializeWasm`
   or `initializeBase64Wasm` before creating a `Repo` or `SubductionBackend`.

Both packages expose raw and base64 WASM exports:

- Automerge: `@automerge/automerge/automerge.wasm` and
  `@automerge/automerge/automerge.wasm.base64.js` (`automergeWasmBase64`).
- Subduction: `@automerge/subduction/wasm` and
  `@automerge/subduction/wasm-base64`.

<div class="note">

Automerge's npm modules use the [package exports](https://nodejs.org/api/packages.html#exports) feature, which your environment must support.

For example, React Native requires [configuring](https://reactnative.dev/blog/2023/06/21/package-exports-support) `metro.config.js` to enable package exports:

```js
const { getDefaultConfig } = require("expo/metro-config")
const config = getDefaultConfig(__dirname)
config.resolver && (config.resolver.unstable_enablePackageExports = true)
module.exports = config
```

</div>

### Using the raw WebAssembly

In a bundler like Vite, use `?url` to get an asset URL for each `.wasm` file:

```javascript
import automergeWasmUrl from "@automerge/automerge/automerge.wasm?url"
import subductionWasmUrl from "@automerge/subduction/wasm?url"
import { Repo, initializeWasm as initAutomerge } from "@automerge/automerge-repo/slim"
import {
  SubductionBackend,
  initializeWasm as initSubduction,
} from "@automerge/automerge-repo-subduction/slim"

await Promise.all([
  initAutomerge(automergeWasmUrl),
  initSubduction(subductionWasmUrl),
])

const repo = new Repo({
  backend: new SubductionBackend({ storage, network }),
})
```

### Using the base64-encoded WebAssembly

In environments where you can only load JavaScript files:

```javascript
import { automergeWasmBase64 } from "@automerge/automerge/automerge.wasm.base64.js"
import {
  Repo,
  initializeBase64Wasm as initAutomerge,
} from "@automerge/automerge-repo/slim"

await initAutomerge(automergeWasmBase64)

const repo = new Repo({ /* ... */ })
```
