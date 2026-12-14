# Lens

**Lens** is an open-source React Native DevTools written in Go.

It attaches to any React Native app the same way React Native DevTools does and
adds what TanStack Query Devtools gives you on the web: live queries and
mutations, storage inspection, and an online/offline switch, in one fast desktop
window.

> Status: early release (v0.1). Try it with `npx rnlens`, and please
> [report issues](https://github.com/Reidevl/rn-lens/issues) you find.

## What Lens does

| Panel                                                                                                                     | Source                             | Needs app code? |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- | --------------- |
| Console (logs, errors, object trees, eval REPL) — [guide](docs/guides/console.md)                                         | Chrome DevTools Protocol via Metro | No              |
| Network (requests, bodies, timing, cURL, HAR, JWT decoding) — [guide](docs/guides/network.md)                             | CDP (React Native 0.83+)           | No              |
| App and device metadata, reload — [guide](docs/guides/connect.md)                                                         | CDP                                | No              |
| Queries and Mutations (TanStack Query)                                                                                    | `@rnlens/sdk`                      | One hook        |
| Storage (AsyncStorage, MMKV, SecureStore, JWT decoding) — [guide](docs/guides/storage.md)                                 | `@rnlens/sdk`                      | One hook        |
| Plugins: your own panels, drawn by Lens — [guide](docs/guides/plugins.md)                                                 | `@rnlens/sdk`                      | One panel       |
| MCP: Claude and other AI clients read and manage the app — [guide](docs/guides/mcp.md)                                    | Lens                               | No              |
| Performance: screenshot, trace (Perfetto), CPU profile, heap snapshot, Fast Refresh — [guide](docs/guides/performance.md) | CDP                                | No              |

## Quick start

1. **Run Lens on your computer.** No install and no app changes:

   ```sh
   npx rnlens
   ```

   Start your app with Metro as usual. It appears under **Targets**; click
   **Attach** and Console, Network, Performance and the other CDP panels
   work. See [connect](docs/guides/connect.md).

2. **Optional: add the SDK to your app** for the Queries, Mutations, Storage
   and Plugins panels:

   ```sh
   npm install @rnlens/sdk
   ```

   ```tsx
   useLens({ queryClient }); // once, next to your QueryClientProvider
   ```

   It is a no-op in production bundles. See the
   [SDK README](packages/sdk/README.md).

## Which package do I need?

Searching npm for `rnlens` shows several packages. You only ever choose
between the first two:

| Package                   | Where it goes                         | What it does                                                                                                   | Do you need it?                               |
| ------------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `rnlens`                  | Your computer (`npx rnlens`)          | Runs Lens itself, the DevTools UI, in your browser                                                             | Yes                                           |
| `@rnlens/sdk`             | Your React Native app (`npm install`) | Sends TanStack Query caches, storage and your own panels to Lens                                               | Only for Queries, Mutations, Storage, Plugins |
| `@rnlens/cli-<os>-<arch>` | Installed for you                     | The native binary for one platform; `rnlens` pulls the one that matches your machine as an optional dependency | No, never install it directly                 |

`npx rnlens` and the SDK are not alternatives: `rnlens` is the tool you look
at, the SDK is an optional add-on inside your app that gives that tool more to
show. Without the SDK you still get every panel marked "No" under "Needs app
code?" above. Homebrew, Scoop and the desktop app replace `npx rnlens`, never
the SDK.

`rnlens` does not need to be in your `package.json`: `npx rnlens` fetches it
on demand, and `@rnlens/sdk` does not depend on it. To pin one version for your
team, add it as a dev dependency; `npx rnlens` then runs the local copy:

```sh
npm install -D rnlens
```

`@rnlens/sdk` is different: your app imports it, so it belongs in
`dependencies`, not `devDependencies`. It turns itself off in production.

## Install

```sh
npx rnlens                                # Node.js 18+, nothing installed globally
brew install --cask reidevl/tap/rnlens    # macOS, Linux
scoop bucket add reidevl https://github.com/Reidevl/scoop-bucket
scoop install rnlens                      # Windows
```

These run Lens in your browser. The desktop app for macOS, Windows and Linux
is on [GitHub Releases](https://github.com/Reidevl/rn-lens/releases); it is
not notarized by Apple yet, so on macOS run
`xattr -dr com.apple.quarantine /Applications/Lens.app` once after moving it
to Applications. Every release has checksums, a cosign signature and build
provenance. See [docs/guides/install.md](docs/guides/install.md).

## How it connects

Lens polls Metro for debuggable apps, attaches over the Chrome DevTools
Protocol as a first-class React Native DevTools client, and reconnects on its
own when Metro or the app restarts. The Targets panel shows what Metro
advertises, the app metadata React Native reports, and one-click reload or
hand-off to React Native DevTools. Details: [docs/guides/connect.md](docs/guides/connect.md).

Browser mode: the server build (`task build:server`) runs Lens in a browser
tab instead of a window, on every OS. Details:
[docs/guides/browser-mode.md](docs/guides/browser-mode.md).

Headless helpers:

```bash
rnlens targets                 # list targets as JSON (exit 2 when none)
rnlens record -out cap.jsonl   # record a target's CDP traffic for fixtures
```

## Development

Requirements: Go 1.26+, Node 22+, pnpm 10+, [Task](https://taskfile.dev), and
the Wails v3 CLI (`go install github.com/wailsapp/wails/v3/cmd/wails3@latest`).

```bash
task dev     # run Lens with hot reload
task check   # lint, typecheck and test everything
task docs    # the documentation site (Astro Starlight) at localhost:4321
```

The site in `docs/site` is built from `docs/guides`, the protocol README and
the SDK README, plus its own use cases; edit the guides, not the synced pages.

See [CONTRIBUTING.md](CONTRIBUTING.md) to contribute and [GOVERNANCE.md](GOVERNANCE.md) for how collaborators are chosen.

## License

[MIT](LICENSE)
