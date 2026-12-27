---
slug: /guides/gaming-developers-guide
title: Developers Guide
---

:::warning Early beta

This is an **early beta** of the Chia Gaming system. It works, but bugs are still likely. Compatibility is best-effort: wire formats, persistence, and APIs can still change. Use this system for development and testing.

:::

<!-- Legacy anchors preserved for external links -->

<span id="setup-and-build"></span> <span id="running-individual-services"></span> <span id="ports-and-domain-updates"></span>

## Intro

This guide covers development, testing, and deployment for the Chia Gaming system.

The **player app** is one React + WASM bundle (`front-end/`). It contains the wallet connection, game engine, and all game UIs. No server-side logic, no cookies, no server-side sessions. That same bundle ships two ways:

|                     | **Hosted player app**                                                                | **Electron desktop**                                                                                                                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What it is          | Static HTML/JS/CSS/WASM on any web server                                            | Native installer wrapping that same bundle in a hardened Electron shell (`desktop/`)                                                                                                                               |
| How players open it | Browser URL (local demo: `http://localhost:3002`) | Installed app (`chiagaming://app`)                                                                                                                                                                                 |
| Wallets             | Cloud Wallet, Link Wallet (WalletConnect), Sage Wallet            | Same three; Cloud Wallet sign-in and approvals open in the system browser                                                                                                                                                             |
| Simulator           | Development (`--dev`) builds only, under Advanced options         | `--dev` desktop builds only; production installers omit it                                                                                                                                                                            |
| Hub                 | Still required (iframe + WebSocket on a **different origin**)     | Same hub; the shell allowlists hub origins                                                                                                                                                                                            |
| Build               | `./run-local-demo.sh` or `./tools/build-deploy.sh`                                   | `./tools/build-electron.sh --platform=mac` (or `win` / `linux`), or download [0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3) |

The hosted player app is published at [chia-network.github.io/chia-gaming/player](https://chia-network.github.io/chia-gaming/player/); each release becomes the default player there.

A **hub** is a separate service: matchmaking UI (iframe inside the player app) and a WebSocket relay between peers. Hubs are third-party code; anyone can run one. The desktop app does **not** replace the hub — you still run or join one. The player app's hub picker is prefilled with the public hub `https://hub.nokitlan.com` (`KNOWN_HUBS` in `front-end/src/components/HubPicker.tsx`; the desktop default allowlist in `desktop/src/main/config.ts`) and remembers the last hub a player connected to.

Details of the desktop shell (CSP, network allowlist, `config.json`) are in [`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md). Release CI signs the macOS and Windows installers only when its signing credentials are configured; a release with unsigned installers says so in its notes, and macOS Gatekeeper and Windows SmartScreen warnings are then expected. Verify downloads against the SHA-256 checksum files on the same release.

The player app connects to **Cloud Wallet**, a Chia wallet over **Link Wallet** (WalletConnect), or **Sage Wallet**; see [Connecting a wallet](/guides/gaming-users-guide#connecting-a-wallet) in the Users Guide for what each shows. Cloud Wallet endpoints are fixed per network in `front-end/src/constants/env.ts` (`MAINNET_CLOUD_WALLET`, `TESTNET_CLOUD_WALLET`), with `CHIA_GAMING_CLOUD_WALLET_*` overrides for development.

To follow this guide, you will need:

- Linux, macOS, or Windows with Git Bash / WSL (the local demo scripts are bash)
- Rust via rustup (the repo's `rust-toolchain.toml` pins the Rust version and the `wasm32-unknown-unknown` target; rustup installs both)
- Node.js 24 and pnpm 10.33
- wasm-pack 0.15.0
- An LLVM toolchain for WebAssembly: a `clang` that can target `wasm32`, plus `llvm-ar` (Homebrew LLVM on macOS)
- Chia wallet **2.7.1 or later** (required minimum for live WalletConnect; earlier wallet versions are not supported)
- Access to the [chia-gaming repository](https://github.com/Chia-Network/chia-gaming)

:::note Reference games

**California Poker**, **Space Poker**, and **Krunk** are the beta reference games. On-chain Rue puzzles, rules, and UI may still change.

:::

For game rules and mechanics, see:

- [California Poker Rules](/guides/gaming-california-poker-rules)
- [Space Poker Rules](/guides/gaming-space-poker-rules)
- [Krunk Rules](/guides/gaming-krunk-rules)

To add a game, start from [`GAME_WRITING_GUIDE.md`](https://github.com/Chia-Network/chia-gaming/blob/main/GAME_WRITING_GUIDE.md) in the chia-gaming repository. A game's Rue puzzles live under `puzzles/games/<key>/`, its UI under `games/<key>/ui/` (optional `games/<key>/rust/` for tests), and it registers in `games/registry.json`.

For information about becoming a gaming partner, see the [Gaming Partner RFP](/guides/gaming-partner-rfp).

## Dependencies and Setup

### Developer Dependencies

From a clone, `tools/check-build-deps.sh` reports which build dependencies are missing. Its list is the authoritative one: besides the tools below it also checks for supporting command-line tools the build scripts call (git, curl, pkg-config, make, Python 3.9+, uv), which need no setup beyond being installed. Add `--install` to install anything missing with your package manager. The entries below explain the dependencies that need a specific version or manual setup.

- **Operating System**: Linux, macOS, or Windows with Git Bash / WSL for `./run-local-demo.sh` and the other bash build scripts
- **Rust** via [rustup](https://rustup.rs): the [chia-gaming `rust-toolchain.toml`](https://github.com/Chia-Network/chia-gaming/blob/main/rust-toolchain.toml) pins the Rust version (1.97.1 at the time of writing), the `wasm32-unknown-unknown` target, and the `rustfmt` and `clippy` components. rustup installs all of them the first time you run `cargo` or `rustc` inside the clone, so there is no separate `rustup target add` step. Run this inside the clone to trigger that install and confirm the pinned version:
  ```bash
  rustc --version
  ```
- **wasm-pack** 0.15.0:
  ```bash
  cargo install wasm-pack --version 0.15.0 --locked
  ```
- **Node.js 24** (the version in the repo's `.nvmrc`) and **pnpm 10.33**:
  ```bash
  corepack enable
  corepack prepare pnpm@10.33.0 --activate
  ```
- **LLVM toolchain for WebAssembly**: C dependencies such as `blst` are compiled with a `clang` that targets `wasm32` (`clang --print-targets` lists `wasm32`) and archived with `llvm-ar`. On Linux, install your distribution's `clang` package (`tools/check-build-deps.sh --install` does this). On macOS, the system `ar` cannot index WebAssembly objects, so install Homebrew LLVM:
  ```bash
  brew install llvm   # or: tools/check-build-deps.sh --install
  ```
  Homebrew's LLVM can stay keg-only. The build scripts source `tools/wasm-toolchain.sh`, which finds it and sets `AR_wasm32_unknown_unknown` (and `CC_wasm32_unknown_unknown` when the ambient `clang` cannot target `wasm32`). Values you set yourself are kept.
- **Rue CLI** (contributors only): the pre-commit hook formats `.rue` files with `rue fmt`, so committing puzzle changes needs the `rue-cli` version pinned in `Rue.toml` (see [Formatting, Linting, and Git Hooks](#formatting-linting-and-git-hooks)). The build itself compiles Rue through Cargo and does not need it.
- **Chia Wallet**: Chia **2.7.1 or later** (only needed for live WalletConnect testing, not required for simulator testing)
- **Codebase**: Access to the [chia-gaming repository](https://github.com/Chia-Network/chia-gaming) or the release artifacts

### User Dependencies

- **Chia wallet**: **2.7.1 or later** (light wallet is sufficient; a local full node is not required for players)
- **WalletConnect (live play)**: Each player connects their wallet via **Link Wallet**. The player app uses wallet RPC methods (for example `chia_getCoinRecordsByNames`, `chia_createOfferForIds`, `chia_cancelOffer`, `chia_pushTransactions`) through that connection (`front-end/src/lib/wallet/RealBlockchainInterface.ts`; the method list is `ChiaMethod` in `front-end/src/constants/wallet-connect.ts`). Set a **transaction fee** in the Wallet tab for live spends; the default is **100,000,000 mojos** (0.0001 XCH). The field accepts any nonnegative amount, including **0**; `DEFAULT_TRANSACTION_FEE_MOJOS` in `front-end/src/constants/fees.ts` is an initial preference, not a network minimum. Starting with version 2.7.6, farmers by default don't include transactions paying less than 4 mojos per cost in the blocks they create, so a zero-fee spend can stay in the mempool and never confirm (see [Minimum Fee for Block Inclusion](/chia-blockchain/architecture/mempool/fees/#minimum-block-fee)). Admission depends on the fee rate (fee divided by the transaction's cost) and on mempool congestion. Reconnect the same wallet account that funded the session; a different account is treated as a mismatch and is not used for funding or cleanup.
- **Sage Wallet**: Each player can instead pair a Sage wallet from the **Sage Wallet** button. Sage uses the same WalletConnect transport with its own method set (`SageMethod` in `front-end/src/constants/wallet-connect.ts`; `front-end/src/lib/wallet/SageBlockchainInterface.ts`).
- **Cloud Wallet**: **Continue with Cloud Wallet** signs the player in with OAuth against the Cloud Wallet for the selected network and funds the session from one of the vaults the sign-in granted (`front-end/src/lib/wallet/CloudBlockchainInterface.ts`). Spends are approved as Cloud Wallet signature requests in a pop-up (browser) or the system browser (desktop). The Wallet tab and the challenge dialog add **Buy XCH** (mainnet only; the public testnet Cloud Wallet sells no XCH) and **Deposit** (`front-end/src/components/WalletTopUp.tsx`), and a **Play with** vault selector when more than one vault was granted.
- **Simulator (development)**: For testing without real XCH, use simulator mode and the `chia-gaming-sim` binary started by `run-local-demo.sh` (single port 5800: HTTP `/health` and WebSocket `/ws`; see `front-end/src/settings.ts`). The **Continue with Simulator** button is under **Advanced options** and is compiled in only for `--dev` player builds (`__DEV_BUILD__` in `front-end/src/components/Shell.tsx`).

:::tip Common Issues

For common setup issues and solutions, see the [Known Issues](/guides/gaming-known-issues) document.

:::

## Development Workflow

### Quick Start (Local Demo)

The fastest way to get started is `run-local-demo.sh`, which builds everything (including `tools/build-rue.sh` and a `--dev` WASM build for faster iteration), runs `pnpm install` (which also sets up the pre-commit hook described in [Formatting, Linting, and Git Hooks](#formatting-linting-and-git-hooks)), and starts three services:

```bash
git clone https://github.com/Chia-Network/chia-gaming.git
cd chia-gaming
./run-local-demo.sh
```

| Service    | Default URL                                                 | Override env var               |
| ---------- | ----------------------------------------------------------- | ------------------------------ |
| Player app | `http://localhost:3002`                                     | `GAME_PORT`                    |
| Hub        | `http://localhost:3003`                                     | `HUB_PORT`                     |
| Simulator  | `http://localhost:5800` (HTTP and `/ws`) | (hardcoded) |

Flags:

- `--skip-build`: skip all build steps, use existing artifacts
- `--force-build`: `cargo clean` before building

Press Ctrl-C to stop all services.

The hub URL is meant to be entered in the player app's hub picker, not opened on its own. `run-local-demo.sh` starts the hub with `--redirect-html-to http://localhost:3002` (the `GAME_PORT` value), so opening `http://localhost:3003` directly in a browser tab lands on the player app. The hub's iframe inside the player app and its WebSocket connections are unaffected (see [Deploy to Production](#deploy-to-production)).

You can play on the simulator or on live chain with the files hosted locally. Live WalletConnect play needs Chia Wallet **2.7.1 or later** with spendable funds (the repository documents a practical minimum of **1000 mojos** for mainnet smoke tests). To try the same player bundle as a desktop app instead of `:3002`, keep the hub (and simulator, if you need it) from this script and launch a development desktop build (`CHIA_GAMING_DESKTOP_DEV=1 pnpm --filter chia-gaming-desktop start`) from [`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md). Development desktop builds include the simulator and the local hub; production installers do not.

### Using Release Artifacts

**Local development:** `./run-local-demo.sh` builds everything, assembles the nonce-based staging trees (`build-meta.json`, assets under `app/<nonce>/`), and starts the player app, hub, and simulator.

**Release binaries:** The current cut is **[0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3)**. One GitHub tag owns every artifact; the release workflow builds them all and then deploys the player archive to GitHub Pages, so each published release becomes the default hosted player at [chia-network.github.io/chia-gaming/player](https://chia-network.github.io/chia-gaming/player/) (the workflow also copies the versioned `app/<nonce>/` assets of up to three previous releases into the Pages build, so a versioned URL keeps serving the same build). Hosted player and hub archives come from `tools/build-deploy.sh` (`.zip` and `.tgz` with the same contents):

- `chia-gaming-0.4.0-beta.3.zip` / `.tgz`: **hosted** player app (`index.html`, `build-meta.json`, `app/<nonce>/` with JS, CSS, WASM, and compiled CLVM)
- `chia-gaming-hub-0.4.0-beta.3.zip` / `.tgz`: hub (same staging layout, plus `service.js` at the archive root)

Those archives are what you extract onto a web server. They are **not** the Electron installers. Local builds that omit `--release-version` still use a date-and-hash stamp instead of the tag name.

Build the hosted archives with `./tools/build-deploy.sh` (see [DEVELOPMENT.md](https://github.com/Chia-Network/chia-gaming/blob/main/DEVELOPMENT.md)). Pass `--release-version=<tag>` when you want tag-named archives. The staged layout matches what `run-local-demo.sh` assembles locally (file copies under `front-end/serve` and `hub/hub-frontend/serve`).

**Electron desktop:** Installers are on the same release, or you can build them with `./tools/build-electron.sh --platform=mac` (or `win` / `linux`). That packages the same player bundle under `desktop/release/`. The hub is still a separate process.

0.4.0-beta.3 desktop files:

- macOS: `chia-gaming-0.4.0-beta.3-mac-universal.dmg` and `chia-gaming-0.4.0-beta.3-mac-universal.zip`
- Windows: `chia-gaming-0.4.0-beta.3-win-x64.exe`
- Linux: `chia-gaming-0.4.0-beta.3-linux-x86_64.AppImage` and `chia-gaming-0.4.0-beta.3-linux-amd64.deb`

Checksums and provenance on the same release:

- `SHA256SUMS-web.txt` (player and hub archives), `SHA256SUMS-mac.txt`, `SHA256SUMS-win.txt`, `SHA256SUMS-linux.txt`
- `RELEASE-SOURCE.txt` plus `SOURCE-web.txt`, `SOURCE-mac.txt`, `SOURCE-win.txt`, `SOURCE-linux.txt`: the application commit and the workflow commit each artifact was built from

Release CI signs and notarizes the macOS installers and signs the Windows installers only when its signing credentials are configured; when a release ships unsigned installers, its release notes say so and macOS Gatekeeper and Windows SmartScreen warnings are expected (the 0.4.0-beta.1 installers were unsigned). Verify downloads against the `SHA256SUMS-*.txt` files before allowing them. See [`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md).

To run the hub from a release zip:

```bash
PORT=3003 node service.js --self "https://$HUB_HOST/" --dir /path/to/extracted-hub-archive --redirect-html-to "https://$PLAYER_HOST/"
```

Here `HUB_HOST` and `PLAYER_HOST` stand for the public hostnames of the hub and the player app. `--self` is the hub's public URL and `--dir` is the extracted archive root. `--redirect-html-to` (optional) names the public URL of the player app; with it, a top-level browser visit to the hub (`/` or any `.html` page) is answered with a `302` to the player app instead of the bare hub page. Only navigations are redirected (requests whose `Sec-Fetch-Dest` header is `document`); the iframe the player app loads and the WebSocket connections keep working. When the hub's hostname starts with `hub.`, the redirect goes to `player.` on the same domain with the same scheme the browser used (for example `hub.example.com` sends players to `//player.example.com/`, keeping the path of the `--redirect-html-to` URL); any other hostname redirects to the `--redirect-html-to` URL as given.

To host the hub under a directory instead of at the domain root, include that directory in `--self`:

```bash
PORT=3003 node service.js --self "https://$HUB_HOST/hubs/beta/" --dir /path/to/extracted-hub-archive --redirect-html-to "https://$PLAYER_HOST/player/"
```

The hub then serves its HTML, `build-meta.json`, assets and both WebSocket endpoints (`/ws/hub` and `/ws/game`) under `/hubs/beta/`. Players enter that full URL, directory included, in the hub picker. A reverse proxy in front of the hub must forward the prefix unchanged, including WebSocket upgrades. When `--redirect-html-to` is combined with a directory-hosted player app, give the full player URL including its directory. Both options need the hub service from **0.4.0-beta.2** or later, or a build from `main`; the 0.4.0-beta.1 hub archive does not have them.

### Building Step by Step

For production packaging or partial rebuilds. Run commands from the repo root. The full sequence is documented in [DEVELOPMENT.md](https://github.com/Chia-Network/chia-gaming/blob/main/DEVELOPMENT.md) and mirrored in `tools/build-deploy.sh`.

**1. Rue puzzles:**

```bash
./tools/build-rue.sh
```

The puzzles are a Rue project (`Rue.toml`, sources under `puzzles/`, programs listed in `RUE_PROGRAMS` in `build.rs`). The script runs `cargo build --locked --features sim-server` with `RUE_COMPILE` set, so `build.rs` compiles them and writes `.hex`, `.clvm.bin`, and `.debug.clvm.bin` files under `clsp/` and `games/<key>/clsp/`, plus a `factory_prepared.clvm.bin` per game. Ordinary Cargo commands do not compile the puzzles. The script skips the build when `.build-rue.state` matches the current inputs and outputs.

**2. WASM (browser target):**

```bash
cd wasm && wasm-pack build --out-dir=../front-end/dist --release --target=web
```

For development, use `--dev` instead of `--release` (faster builds, larger output).

**3. Player app (frontend JS/CSS):**

```bash
pnpm install --frozen-lockfile
pnpm --filter chia-gaming-fe run build
```

**4. Hub frontend:**

```bash
pnpm --filter chia-gaming-hub-frontend run build
```

**5. Hub service:**

```bash
pnpm --filter chia-gaming-hub-service run build
```

If `pnpm install` warns about ignored build scripts, that is expected (see [Known Issues](/guides/gaming-known-issues)).

**6. Simulator (development only):**

```bash
cargo build --features sim-server --bin chia-gaming-sim
```

Listens on port **5800**, serving `GET|POST /health` over HTTP and the simulator API over WebSocket at `/ws`.

### Making Code Changes

1. **Edit Source Code**: Make your changes to the codebase.

2. **Rebuild**: After making changes, rebuild the affected components. For quick iteration, use `--skip-build` with `run-local-demo.sh` if you only changed frontend code, or rebuild individual steps as needed.

3. **Test Changes**: Use the simulator (recommended) or live WalletConnect to test your modifications.

4. **Commit**: The pre-commit hook formats and lints the staged files (see [Formatting, Linting, and Git Hooks](#formatting-linting-and-git-hooks)). Run `pnpm run check` before opening a PR to run the same checks CI runs.

### Formatting, Linting, and Git Hooks

`pnpm install` (which `run-local-demo.sh` and the build scripts run for you) also installs a husky pre-commit hook. It runs lint-staged on the staged files only (`.lintstagedrc.mjs` in the repo root):

- ESLint `--fix` and Prettier for JavaScript and TypeScript
- Prettier for JSON, CSS, HTML, and YAML
- `rustfmt` for Rust
- `rue fmt` for Rue puzzles
- ShellCheck for `*.sh` (skipped with a note if `shellcheck` is not installed; CI checks every script either way)

A lint error that cannot be auto-fixed blocks the commit. Markdown is excluded from formatting (`.prettierignore`).

**Rue CLI version:** The build compiles Rue through Cargo, but `rue fmt` uses the `rue` CLI, which must match the version pinned in `Rue.toml`. The hook compares the installed `rue-cli` with that pin and fails fast when they differ, printing the install command:

```bash
cargo install rue-cli --version '=<version>' --locked   # <version> is the one in Rue.toml
```

**Bypassing the hook:** Use `git commit --no-verify` when you must. CI runs the same checks, so fix the formatting before opening a PR.

Repo-wide commands:

```bash
pnpm run format       # Prettier over the repo (scope: .prettierignore)
pnpm run format:check # Prettier, check only
pnpm run lint         # ESLint, zero warnings allowed
pnpm run lint:sh      # ShellCheck on every tracked shell script
pnpm run typecheck    # tsc for every TS project (player app needs ./cb.sh first)
pnpm run check        # format:check, lint, lint:sh, and typecheck, as CI runs them
```

Typechecking is not in the hook because the player app depends on built game factories and WASM.

### Testing

:::note Simulator Recommended

For development, it is recommended to use the simulator for testing game logic without interacting with a real Chia wallet.

:::

**Using Simulator (Recommended for Development):**

1. Start the local demo with `./run-local-demo.sh`
2. Navigate to the player app URL (`http://localhost:3002`)
3. Open **Advanced options** on the Choose Connection screen and choose **Continue with Simulator**
4. Connect both browsers to the same hub (`http://localhost:3003` in the local demo; the hub picker also has a `dev: connect to local hub` shortcut in `--dev` builds)
5. Open a different web browser, user profile, or incognito/private window
6. Challenge the other player from the hub UI and accept the challenge. While the channel is set up, the game pane shows a 2048 challenge (`front-end/src/components/Setup2048.tsx`); it disappears once the channel is **Active**

**Using Live Wallets (Advanced Testing):**

:::important Two Separate Wallets Required

When testing on live chain (not simulator), you **must** use two different wallets: two Chia wallet installations, two Sage wallets, two Cloud Wallet accounts, or any mix. You cannot use the same wallet or installation for both players. The easiest approach is to deploy the gaming system to a URL accessible by both computers (or use the published player app) and use two different systems with separate wallets.

:::

1. Deploy the gaming system to a URL accessible by both computers (does not need to be publicly accessible; local network, VPN, or other private network setup is sufficient), or use the [published player app](https://chia-network.github.io/chia-gaming/player/)
2. Use two different computers or systems, each with its own wallet: a Chia wallet installation (2.7.1 or later), Sage, or a Cloud Wallet account
3. Each player connects their wallet (**Continue with Cloud Wallet**, **Link Wallet**, or **Sage Wallet**) after checking the **Network** toggle under **Advanced options**, and, for live chain, sets a **transaction fee** in the Wallet tab (default 100,000,000 mojos; see [Manual Configuration](#manual-configuration))
4. Both players connect to the **same hub**, then one player challenges the other. On **Accept** the app first asks the wallet whether it can fund the buy-in plus the fee (**Checking funds…**); a shortfall keeps the dialog open with **Wallet cannot fund this session**, and with Cloud Wallet the dialog offers **Buy XCH** (mainnet) and **Deposit**

### Viewing Logs

View service logs for debugging:

```bash
# Logs appear in the terminal where run-local-demo.sh is running
# For more control, run services separately (see Building Step by Step)
```

## Verification

After building and launching the system, verify it's working correctly:

1. **Check Services**: Ensure all three services are accessible:

   ```bash
   curl http://localhost:3002  # Player app
   curl http://localhost:3003  # Hub
   curl http://localhost:5800/health  # Simulator
   ```

   The hub check returns the hub HTML because `curl` sends no `Sec-Fetch-Dest` header. To see the redirect a browser gets for a top-level visit, send that header and expect a `302` with a `Location` of `http://localhost:3002`:

   ```bash
   curl -I -H 'Sec-Fetch-Dest: document' http://localhost:3003/
   ```

2. **Test with Simulator**:
   - Navigate to `http://localhost:3002`
   - Open **Advanced options** and choose **Continue with Simulator**
   - Connect to the local hub and challenge a second browser

3. **Test with a live wallet**:
   - Connect Cloud Wallet, a Chia wallet (2.7.1 or later) via **Link Wallet**, or **Sage Wallet**
   - Confirm the **Network** toggle under **Advanced options** matches the wallet (mainnet or testnet11)
   - Connect to a hub and test a challenge

4. **Check approvals (live play only)**: Confirm each test wallet is connected, synced, and approving pending requests: WalletConnect prompts in the Chia or Sage wallet, or signature requests in the Cloud Wallet approval window (the system browser for the desktop app).

## Deploy to Production

For detailed deployment instructions including asset layout, caching rules, and production configuration, see [DEVELOPMENT.md](https://github.com/Chia-Network/chia-gaming/blob/main/DEVELOPMENT.md) in the chia-gaming repository.

Key points:

- The **hosted** player app and hub must be served from **different origins** (the hub UI loads inside an iframe)
- The hub's `--self` URL must match its public URL, including any directory it is hosted under (for example `/hubs/beta/` on the hub's domain). Its HTML, assets and both WebSocket endpoints are mounted under that path, so a reverse proxy must forward the prefix unchanged, including WebSocket upgrades. Players enter the full URL in the hub picker.
- Start the hub with `--redirect-html-to <player app URL>` so that anyone who opens the hub URL in a browser tab is sent to the player app instead of the bare hub page. Iframe loads and WebSocket connections are not redirected. On a `hub.<domain>` hostname the hub redirects to `player.<domain>` with the same scheme; otherwise it redirects to the URL you gave. If the player app is hosted under a directory, give the full URL including it (see [Using Release Artifacts](#using-release-artifacts)).
- WASM files and compiled CLVM artifacts must be under the same `basePath` as `index.js`
- No simulator in a production **hosted** deploy or in the **Electron** installers (it is compiled in only for `--dev` builds): players connect Cloud Wallet, a Chia wallet via WalletConnect (`Link Wallet`), or Sage
- Cloud Wallet needs no server of yours: the player app talks to the fixed per-network endpoints in `front-end/src/constants/env.ts`. The Cloud Wallet OAuth client must allow your deployment's callback, `<player URL>/oauth/callback` (for the published player, the player URL above plus `oauth/callback`); the desktop app returns through a loopback callback on `127.0.0.1` at `/oauth/callback` instead. The player archive can be served from any directory URL ending in `/`; its assets and OAuth callback resolve within that installation
- Use `tools/build-deploy.sh` for hosted zip/tgz archives; use `tools/build-electron.sh` for desktop installers. Both wrap the same `front-end/` bundle. The hub is packaged only with `build-deploy.sh`. When a release ships unsigned installers its notes say so; verify downloads against the published SHA-256 checksums.

To try the production archives locally, including directory hosting, run `./tools/stage-production.sh` (builds and extracts both archives into `.stage-player/` and `.stage-hub/`) and then `./tools/run-production.sh`, which starts the player app's static server and the hub with `--redirect-html-to` pointing at the player app. Its environment variables:

- `GAME_PORT` (default `3002`): player app port
- `HUB_PORT` (default `3003`): hub port
- `HOST` (default `127.0.0.1`): address the servers listen on; use `0.0.0.0` for access from another machine
- `PUBLIC_HOST` (default: the `HOST` value): hostname or IP that other machines reach this one by; used in the printed URLs, the hub's `--self` and its `--redirect-html-to`
- `PLAYER_PATH` (default `/`): directory to serve the player app under (an absolute URL path with no `..` segments, query or fragment)
- `HUB_PATH` (default `/`): directory to serve the hub under (same rules)

For example:

```bash
./tools/stage-production.sh
HOST=0.0.0.0 PUBLIC_HOST=192.168.1.50 PLAYER_PATH=/gaming/player/ HUB_PATH=/gaming/hub/ ./tools/run-production.sh
```

This serves the player app at `http://192.168.1.50:3002/gaming/player/` and the hub at `http://192.168.1.50:3003/gaming/hub/`. The separate ports keep the two on separate origins. Enter the printed hub URL in the player app. Mounts are chosen when the servers start and need no rebuild.

## Manual Configuration

<span id="network-mainnet-only"></span>

### Network

The player app has a **mainnet / testnet** preference: the **Network** toggle under **Advanced options** on the Choose Connection screen (locked while a session is open). WalletConnect uses `chia:mainnet` or `chia:testnet` (testnet11 genesis challenge) from `front-end/src/constants/env.ts`; the same preference picks the mainnet or testnet Cloud Wallet (`MAINNET_CLOUD_WALLET`, `TESTNET_CLOUD_WALLET`), and the UI labels amounts `XCH` or `TXCH` accordingly. The local simulator always verifies spends against the hardcoded **mainnet** `AGG_SIG_ME` additional data, so simulator sessions use mainnet genesis even if the UI preference says otherwise.

Live play requires the connected wallet to be on the same network the player app selected. A cross-network match is rejected before consent. For development without real XCH, use the **simulator** in a `--dev` build.

Optional CI/testing overrides: `CHIA_GAMING_CHAIN_ID` and `CHIA_GAMING_GENESIS_CHALLENGE` (or the matching `window.__CHIA_GAMING_*__` values).

### Transaction fees

Live WalletConnect spends can include a fee from the player app **Wallet** tab (`defaultFee` in session preferences). The default is **100,000,000 mojos** (0.0001 XCH). That default is an initial preference (`DEFAULT_TRANSACTION_FEE_MOJOS` in `front-end/src/constants/fees.ts`), not a network minimum; the editor accepts any nonnegative amount, including **0**. Starting with version 2.7.6, farmers by default don't include transactions paying less than 4 mojos per cost in the blocks they create, so a zero-fee spend can stay in the mempool and never confirm (see [Minimum Fee for Block Inclusion](/chia-blockchain/architecture/mempool/fees/#minimum-block-fee)). Whether a node admits the spend depends on its fee rate (fee divided by the complete bundle's cost) and on congestion. When its mempool is full, a node rejects anything below **5 mojos per cost unit** with `INVALID_FEE_TOO_CLOSE_TO_ZERO`; a zero fee does not bypass that check. `INVALID_FEE_LOW_FEE` means the rate does not beat competing transactions. The app rewrites both errors into that explanation and suggests a higher fee for a new attempt or waiting for congestion to ease. A nonzero fee is built as a validate-only `chia_createOfferForIds` offer, converted in WASM, and aggregated into the protocol bundle before `chia_pushTransactions`. If the wallet cannot sign that fee offer, the app still submits the protocol spend **without** a fee and warns. Simulator play does not use this path.

### Cloud Wallet endpoints

The player app uses fixed Cloud Wallet endpoints per network (`front-end/src/constants/env.ts`): the API at `api.vault.chia.net` and the UI at `vault.chia.net` on mainnet, `api.vault.chiatest.net` and `vault.chiatest.net` on testnet (all over https). For a development build you can point it at another Cloud Wallet with `CHIA_GAMING_CLOUD_WALLET_API_URL`, `CHIA_GAMING_CLOUD_WALLET_UI_URL`, and `CHIA_GAMING_CLOUD_WALLET_CLIENT_ID` (or the matching `window.__CLOUD_WALLET_*__` values). The desktop shell additionally allowlists those origins in `cloudWalletOrigins` in its `config.json`; it opens only https pages on those origins in the system browser and relays token requests only to their `/token` endpoints ([`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md)).

### WalletConnect Project Info Updates

To configure WalletConnect settings, you'll need to obtain a WalletConnect Project ID. For registration and troubleshooting, refer to the [WalletConnect documentation](https://walletconnect.com) and your WalletConnect account dashboard.

The repository ships a default WalletConnect **Project ID** in `front-end/src/constants/env.ts` for development. **Production or partner deployments should register their own project** at [WalletConnect Cloud](https://cloud.walletconnect.com) and replace that value before building the player app.

Once you have your Project ID, update:

1. **Project ID**: `front-end/src/constants/env.ts`: update `PROJECT_ID` (and `RELAY_URL` if needed)
2. **Chain and methods**: `front-end/src/constants/wallet-connect.ts`: update `REQUIRED_NAMESPACES` / `ChiaMethod` if the wallet API changes (must match what the player app calls in `front-end/src/lib/wallet/RealBlockchainInterface.ts`)

### Port Configuration

Default ports for `run-local-demo.sh`:

- **Port 3002**: Player app (frontend web interface)
- **Port 3003**: Hub (matchmaking UI + relay service)
- **Port 5800**: Simulator (HTTP `/health` and WebSocket `/ws`)

Override with environment variables:

```bash
GAME_PORT=4000 HUB_PORT=4001 ./run-local-demo.sh
```

The hub process itself still defaults to port **5801** if `PORT` is not set. Always set `PORT` (or `HUB_PORT` via the demo script) so it does not collide with other local services.

For production deployments, see [DEVELOPMENT.md](https://github.com/Chia-Network/chia-gaming/blob/main/DEVELOPMENT.md) in the repository for port and domain configuration. To serve the production archives on other ports, hosts or directories from a checkout, use the `GAME_PORT`, `HUB_PORT`, `HOST`, `PUBLIC_HOST`, `PLAYER_PATH` and `HUB_PATH` variables of `tools/run-production.sh` (see [Deploy to Production](#deploy-to-production)).
