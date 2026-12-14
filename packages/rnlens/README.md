# rnlens

[Lens](https://github.com/Reidevl/rn-lens) is an open-source React Native
DevTools: console, network, performance, TanStack Query, storage and your own
panels, in one window. This package runs it on your computer, in your browser:

```sh
npx rnlens
```

It opens `http://localhost:7430`. Start your app with Metro as usual: it appears
under **Targets**, and **Attach** connects Lens to it. Flags pass through: `npx rnlens --port 9000 --no-open`.

## Which package do I need?

Searching npm for `rnlens` shows several packages. You only ever choose
between the first two:

| Package                   | Where it goes                         | What it does                                                     | Do you need it?                               |
| ------------------------- | ------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------- |
| **`rnlens`** (this one)   | Your computer (`npx rnlens`)          | Runs Lens itself, the DevTools UI                                | Yes                                           |
| `@rnlens/sdk`             | Your React Native app (`npm install`) | Sends TanStack Query caches, storage and your own panels to Lens | Only for Queries, Mutations, Storage, Plugins |
| `@rnlens/cli-<os>-<arch>` | Installed for you                     | The native binary for one platform                               | No, never install it directly                 |

### `npx rnlens` alone

No changes to your app. Lens attaches through Metro, like React Native
DevTools, and gives you:

- Console: logs, errors, object trees, an eval REPL
- Network: requests, bodies, timing, cURL, HAR, JWT decoding (React Native 0.83+)
- Performance: screenshot, trace, CPU profile, heap snapshot, Fast Refresh
- App and device metadata, reload, and MCP for AI clients

### `npx rnlens` plus `@rnlens/sdk`

Add the SDK to your app when you also want what only the app itself knows:

- Queries and Mutations: the TanStack Query cache, live, with refetch,
  invalidate, set data and trigger loading or error
- Storage: AsyncStorage, MMKV and SecureStore, readable and editable
- Plugins: your own panels (feature flags, a store, a job queue) drawn by Lens

```sh
npm install @rnlens/sdk
```

```tsx
import { useLens } from "@rnlens/sdk";

useLens({ queryClient }); // once, next to your QueryClientProvider
```

The SDK is a no-op in production bundles, so the hook can stay in place. It
does not replace `npx rnlens`: Lens still has to run on your computer for the
app to have something to connect to. See the
[SDK README](https://www.npmjs.com/package/@rnlens/sdk).

### Pin it for your team

`rnlens` does not need to be in your `package.json`: `npx rnlens` fetches it
on demand, and `@rnlens/sdk` does not depend on it. To pin one version for your
team, add it as a dev dependency; `npx rnlens` then runs the local copy:

```sh
npm install -D rnlens
```

`@rnlens/sdk` is different: your app imports it, so it belongs in
`dependencies`, not `devDependencies`. It turns itself off in production.

### Other ways to run Lens

Homebrew, Scoop, release archives and a desktop app (its own window instead of
a browser tab) run the same Lens as `npx rnlens`. See the
[install guide](https://github.com/Reidevl/rn-lens/blob/main/docs/guides/install.md)
and [browser mode](https://github.com/Reidevl/rn-lens/blob/main/docs/guides/browser-mode.md).

## How it works

This package is a small launcher. npm installs one of the
`@rnlens/cli-<os>-<arch>` optional dependencies, the one that matches your
machine, and the launcher runs the binary inside it. That is why those
packages show up on npm: you never install or import them yourself. Set
`RNLENS_BINARY` to run another binary instead.

## For maintainers

The packages are generated from a GoReleaser build, never edited by hand:

```sh
goreleaser release --snapshot --clean      # or the release workflow's dist/
node packages/rnlens/scripts/build-npm.js --root . --out dist/npm --version v0.1.0
```

`dist/npm` then holds `rnlens` and every `cli-<os>-<arch>` package at the same
version. Publish the platform packages before the launcher.
