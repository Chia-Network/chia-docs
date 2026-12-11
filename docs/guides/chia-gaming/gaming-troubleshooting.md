---
slug: /guides/gaming-troubleshooting
title: Troubleshooting
---

<!-- Legacy anchors preserved for external links -->

<span id="developer-troubleshooting"></span>
<span id="build-and-deployment-issues"></span>
<span id="docker-build-fails"></span>
<span id="containers-wont-start"></span>
<span id="code-changes-not-reflecting"></span>
<span id="configuration-issues"></span>
<span id="walletconnect-connection-fails"></span>
<span id="network-configuration-issues"></span>
<span id="port-configuration-issues"></span>
<span id="development-environment-issues"></span>
<span id="simulator-not-working"></span>
<span id="logs-not-appearing"></span>
<span id="user-troubleshooting"></span>
<span id="connection-issues"></span>
<span id="gameplay-issues"></span>
<span id="session-management-issues"></span>
<span id="getting-additional-help"></span>

## Developer Troubleshooting

## Build Issues

### Rust / WASM

**`wasm-pack` not found or wrong version:**

```bash
cargo install wasm-pack --version 0.15.0 --locked
```

**WASM build fails with clang errors or undefined `blst_*` symbols (macOS):**

```bash
brew install llvm   # or: tools/check-build-deps.sh --install
# The build scripts source tools/wasm-toolchain.sh, which finds Homebrew LLVM (keg-only is fine)
(cd wasm && cargo clean --release --target wasm32-unknown-unknown -p blst)   # once, if a build already failed
```

The `clang` used for the wasm32 build must list `wasm32` in `clang --print-targets`, and the archiver must be `llvm-ar`. `tools/check-build-deps.sh` reports both when they are missing.

**`wasm32-unknown-unknown` target not installed:**

`rust-toolchain.toml` pins the toolchain and this target, so rustup installs both the first time you build inside the clone. If a build still reports the target missing:

```bash
rustup target add wasm32-unknown-unknown
```

### Node.js / pnpm

**`pnpm` not found or wrong version:**

```bash
corepack enable
corepack prepare pnpm@10.33.0 --activate
```

**`ERR_PNPM_IGNORED_BUILDS` warnings:**

This is harmless. The approvals live in `allowBuilds` in the root `pnpm-workspace.yaml`, which already approves `@parcel/watcher`, `esbuild`, and `electron`, so a current checkout should not warn. If it does, run this from the repository root and commit the updated `pnpm-workspace.yaml`:

```bash
pnpm approve-builds
```

**Node version too old:**

The project requires Node.js 24 (the version in the repo's `.nvmrc`). Check your version with `node --version`.

**Pre-commit hook blocks a commit:**

`pnpm install` sets up a husky pre-commit hook that formats and lints the staged files. A lint error that cannot be auto-fixed, or a `rue-cli` that does not match the version pinned in `Rue.toml`, blocks the commit; the hook prints the `cargo install rue-cli` command to run. Use `git commit --no-verify` to bypass it when you must (CI runs the same checks). See [Formatting, Linting, and Git Hooks](/guides/gaming-developers-guide#formatting-linting-and-git-hooks).

### Rue puzzles / compiled CLVM {#chialisp--hex-files}

**Missing compiled CLVM artifacts:**

```bash
./tools/build-rue.sh
```

The puzzles are a Rue project (`Rue.toml`, sources under `puzzles/`, programs listed in `RUE_PROGRAMS` in `build.rs`). The script runs `cargo build --locked --features sim-server` with `RUE_COMPILE` set, so `build.rs` compiles them and writes `.hex`, `.clvm.bin`, and `.debug.clvm.bin` files under `clsp/` and `games/<key>/clsp/`, plus a `factory_prepared.clvm.bin` per game. Ordinary Cargo commands do not compile the puzzles. The script skips the build when `.build-rue.state` matches the current inputs and outputs; `run-local-demo.sh` and `tools/build-deploy.sh` run it for you.

## Runtime Issues

### Simulator

**No "Continue with Simulator" option:**

The simulator button lives under **Advanced options** on the Choose Connection screen, and only in development builds (the local demo's `--dev` player bundle, or a desktop build made with `--dev`). The hosted release and the desktop installers never show it. Run `./run-local-demo.sh` and open `http://localhost:3002`, or build the desktop app with `tools/build-electron.sh --dev`.

**Simulator not responding on port 5800:**

```bash
# Build and run the simulator
cargo build --features sim-server --bin chia-gaming-sim
./target/debug/chia-gaming-sim
```

The simulator uses a **single** port: 5800 for HTTP (`GET|POST /health`) and WebSocket (`/ws`). Ensure nothing else is using this port.

**Port conflicts with hub:**

The hub defaults to port 5801 if `PORT` is not set. Always set `PORT` explicitly:

From a **source checkout** (local demo; this is the command `run-local-demo.sh` runs):

```bash
PORT=3003 node hub/hub-service/dist/index-rollup.cjs --self 'http://localhost:3003' --dir ./hub/hub-frontend/serve --redirect-html-to 'http://localhost:3002'
```

From a **release zip** (`service.js` at the archive root):

```bash
PORT=3003 node service.js --self 'http://localhost:3003' --dir /path/to/extracted-hub-archive --redirect-html-to 'http://localhost:3002'
```

`--redirect-html-to` is optional: it sends anyone who opens the hub URL in a browser tab to the player app (here `http://localhost:3002`). To host the hub under a directory, put that directory in `--self` (for example `--self 'http://localhost:3003/hubs/beta/'`); the hub then serves everything, including both WebSocket endpoints, under that prefix, and players enter the full URL in the hub picker. Both options need a hub from 0.4.0-beta.2 or later, or a build from `main`. See the [Developers Guide](/guides/gaming-developers-guide) for details.

### Player App

**Blank page or JS errors:**

- Verify WASM files exist in `front-end/dist/` (`chia_gaming_wasm.js`, `chia_gaming_wasm_bg.wasm`)
- Verify the compiled puzzle artifacts exist (run `./tools/build-rue.sh`)
- Check browser console for 404 errors on assets

**`build-meta.json` errors:**

The player app reads `build-meta.json` from the server root to determine the asset base path. If this file is missing or malformed, assets will fail to load. The `run-local-demo.sh` script generates this automatically.

<span id="tracker"></span>

### Hub

**Opening the hub URL in a browser shows the player app instead of the hub:**

- This is expected when the hub was started with `--redirect-html-to`: a top-level visit to `/` or any `.html` page on the hub (a request whose `Sec-Fetch-Dest` header is `document`) gets a `302` to the player app. The local demo does this, so `http://localhost:3003` in a browser lands on `http://localhost:3002`.
- The hub UI is only meant to be shown inside the player app. Enter the hub URL in the player app's hub picker instead of opening it directly.
- The hub itself is still serving: `curl http://localhost:3003` returns the hub HTML because `curl` sends no `Sec-Fetch-Dest` header, and the iframe and WebSocket connections from the player app are not redirected.
- On a hostname that starts with `hub.`, the redirect goes to `player.` on the same domain (for example `hub.example.com` to `//player.example.com/`), keeping the path of the `--redirect-html-to` URL. If that player host does not exist, change the hub's hostname or leave the flag off.

**Hub picker shows the wrong hub, or "Enter a valid URL":**

- The field is prefilled with the public hub `https://hub.nokitlan.com`, or with the last hub you connected to; open the suggestions with the arrow at the right of the field
- Type the full hub URL (`http://` or `https://`; a bare host gets `https://` added), then press **Enter** or **Connect**
- A hub mounted under a path needs that path in the URL, exactly as in the hub's `--self` flag
- A warning that the hub uses plain `http` means the connection is not encrypted; loopback hubs are exempt

**Hub iframe not loading:**

- Verify the hub is running on a **different origin** from the player app
- Check the browser console for CSP (Content Security Policy) errors
- Verify the `--self` flag matches the public URL of the hub, including any directory it is hosted under (for example `/hubs/beta/` on the hub's domain); the hub mounts its HTML, assets and WebSocket endpoints under that path
- If the hub is hosted under a directory, enter the full URL including the directory in the hub picker. A request for the directory without its trailing slash gets a `308` redirect to the slash form
- **Electron:** the hub origin must be on the desktop allowlist (`hubOrigins` in the app `config.json`, or typed into the in-app picker). A newly trusted hub reloads the window once. See [`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md).

**WebSocket connection failures:**

- Verify the hub's `--self` URL is accessible from both players' browsers or desktop apps
- Check for firewall or proxy rules blocking WebSocket upgrades
- If a reverse proxy sits in front of a directory-hosted hub, it must forward the directory prefix unchanged, including WebSocket upgrades for `<prefix>/ws/hub` and `<prefix>/ws/game`; stripping or rewriting the prefix breaks both endpoints
- Ensure the hub process is still running

**A player shows as Busy and cannot be challenged:**

- The hub marks a player **Busy** while they are in a session, restoring or starting one, or while their wallet or blockchain connection is not ready; the reason is shown only to that player on their own entry
- Wait for them to become available, or ask them to finish their session or reconnect their wallet
- If **you** cannot challenge anyone, check your own entry: **Wallet disconnected** or **Blockchain not ready** means your wallet connection needs attention first

## Wallet Issues {#walletconnect-issues}

### Connection

**WalletConnect or Sage pairing fails:**

- For **Link Wallet**, ensure the Chia wallet is **2.7.1 or later** (minimum) and that its WalletConnect feature is enabled
- Confirm the network under **Advanced options** matches the wallet (mainnet or testnet11)
- **Preparing connection…** means the pairing proposal is still being created; **Setting up connection.** means the wallet has paired and may be asking you to approve operations
- If the Wallet tab shows **QR code expired**, the proposal timed out: choose **Generate new QR code** and scan the new code promptly, or **Cancel**. No page refresh is needed

**"No matching key" or namespace errors:**

The gaming system requires specific WalletConnect methods. Ensure your wallet supports the `chia` namespace with the required methods. See `front-end/src/constants/wallet-connect.ts` in the repository for the full list (the reference wallet and Sage use different method sets).

**Cloud Wallet sign-in does not complete:**

- **Browser:** sign-in opens a Cloud Wallet pop-up. If the browser blocked it, allow pop-ups for the player app's site and try again
- **Desktop app:** sign-in opens in your **system browser**. Finish signing in there; the app window comes back to the front when it completes. Nothing Cloud Wallet renders inside the app
- **Cancel** in the Wallet tab ends a pending sign-in. Starting another sign-in also cancels the previous one, and an unanswered sign-in gives up after five minutes
- Check the network under **Advanced options**: the player app talks to the mainnet Cloud Wallet (`vault.chia.net`) or the testnet one (`vault.chiatest.net`) depending on that setting

### During Gameplay

**Handshake hangs:**

1. Check your wallet for pending approval requests (a WalletConnect prompt in the Chia or Sage wallet, or a Cloud Wallet signature request in its approval window or your system browser)
2. Confirm each wallet is connected, synced, and has no pending approvals
3. If you rejected or cancelled a funding request in the wallet, look for the refusal notice in the player app and choose **Retry** (see below)
4. Check the browser console for WebSocket errors
5. Ensure both players are connected to the same hub and the same network

**Wallet did not fund the channel:**

- If the wallet refuses a channel funding request (for example you reject the `chia_createOfferForIds` prompt, so the wallet reports `Operation cancelled by user`), the player app shows **The wallet did not fund the channel: _reason_. Retry to ask the wallet again, or dismiss to cancel this session.** with **Retry** and **Dismiss** buttons
- **Retry** (or **Enter**) sends the same funding request to the wallet again; approve it there to continue the handshake
- **Dismiss** (or **Escape**) gives up the request and cancels this session
- The refusal is saved with the session, so a reload shows the same notice until you choose
- This needs the 0.4.0-beta.3 player app or later; earlier builds failed the session as soon as the wallet refused

**"Setting up channel…" with a 2048 board:**

This is normal. The game pane shows a small 2048 challenge while the funding transaction confirms; it has no effect on the channel and disappears when the channel becomes **Active** or setup fails. Channel setup takes several minutes on mainnet. See [The 2048 challenge](/guides/gaming-users-guide#the-2048-challenge).

**Cloud Wallet approval window blocked or closed:**

- The player app shows a notice that the browser blocked the Cloud Wallet approval window, or that it was closed before it finished. Allow pop-ups for the site, then use **Open approval**
- If the notice says the window is still blocked, check the browser's pop-up settings for the player app's site and try **Open approval** again
- On desktop, approvals open in the system browser; finish them there

**Accept is disabled or says "Checking funds…":**

- **Checking funds…** means the app is asking the wallet whether it can cover the buy-in plus the transaction fee; wait for it to finish
- If the challenge dialog says you need more XCH to play, **Accept** stays disabled until the balance covers the buy-in. The dialog updates automatically when the funds arrive. With Cloud Wallet, use **Buy XCH** (mainnet only) or **Deposit** right in the dialog; with other wallets, send funds to the connected wallet
- **Wallet cannot fund this session** means the wallet's check came back short; the dialog stays open, so top up and choose **Accept** again

**Transaction not confirming:**

- Each transaction block takes approximately 1 minute
- Channel opening uses one on-chain spend bundle; confirmation can take several minutes (about 1 minute per peak)
- For live WalletConnect play, check the **Transaction fee** in the player app Wallet tab. The default is 100,000,000 mojos (0.0001 XCH), an initial preference rather than a network minimum; any amount, including 0, is accepted. Admission depends on the fee rate (fee divided by the transaction's cost) and on congestion: `INVALID_FEE_TOO_CLOSE_TO_ZERO` means a full mempool rejected a rate below 5 mojos per cost unit (a zero fee does not bypass this), and `INVALID_FEE_LOW_FEE` means the rate did not beat competing transactions. The app rewrites both into an explanation; use a higher fee for a new attempt or wait for congestion to ease
- If the UI warns that the configured fee was not applied, the protocol spend was still submitted **without** a fee (the wallet could not sign the fee offer)
- If a transaction is stuck, check the mempool via your wallet

**Wallet disconnects mid-game:**

- Reconnect the **same** wallet account via WalletConnect; stalled operations resume when that wallet is back (`CONNECTIVITY.md`)
- If a different account is connected, the app shows a mismatch and will not apply funding or cleanup to it
- Session data remains in IndexedDB across a page reload; do not clear site data during an active session
- If the session is abandoned, channel coins follow on-chain timeout rules (see [Known Issues](/guides/gaming-known-issues))

**"Finish the session to switch wallets.":**

- The **Play with** vault selector (Cloud Wallet sign-ins that grant more than one vault) is disabled while a session is open. Finish or shut down the session, then switch
- **Switching wallets…** means a switch is in progress; **Could not switch wallets** reports why one failed

**"Cloud Wallet would not cancel offer …":**

- The protocol tried to withdraw a funding offer and Cloud Wallet refused, so the offer's coins stay reserved in the vault
- Cancel that offer in Cloud Wallet to release the coins, then **Dismiss** the notice

**Desktop installer blocked by the OS:**

- Release CI signs installers only when its signing credentials are configured; when a release ships unsigned installers, its release notes say so, and Gatekeeper and SmartScreen warnings are expected (the 0.4.0-beta.1 installers were unsigned)
- Verify the file against `SHA256SUMS-mac.txt`, `SHA256SUMS-win.txt`, or `SHA256SUMS-linux.txt` on the release, for example [0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3), before allowing it

## User Troubleshooting

For documented limitations and workarounds, see [Known Issues](/guides/gaming-known-issues).

### Connection Issues

**Shutdown hangs or incomplete:**

- Both players should keep the app open until shutdown completes
- Check each wallet for pending approvals (WalletConnect requests, or Cloud Wallet signature requests)
- Follow the **Channel** status in the Game tab dashboard. A cooperative close shows **Shutting Down**, then **Finalizing clean shutdown** while the close confirms, and **Clean shutdown successful** once the session is finished. A session that went on chain shows **Going On Chain**, **Unrolling**, then **Unrolled to chain** while hands are still being resolved on chain, and **All games complete** once every hand has resolved. If the chain resolved from a stale channel state, the detail next to **Unrolled to chain** reads **Stale channel state**
- The dashboard action shows **Done** once the channel has resolved; nothing more is needed from you

### Session Management Issues

The player app keeps the session in IndexedDB and restores it when the page or Electron window reloads. The controls below erase that local copy; none of them can be undone, and channel coins stay on-chain until timeout or shutdown if you abandon a live session (see [Known Issues](/guides/gaming-known-issues)).

**Session after a reload:**

- A normal reload restores the session from IndexedDB. From 0.4.0-beta.2 this is automatic: the app shows **Restoring your session…** with no prompt
- Restoring a session that is still in progress switches to the Game tab. Restoring a session that already finished with a clean shutdown keeps the tab you were on; the dashboard shows **Clean shutdown successful**
- 0.4.0-beta.1 shows a **Previously saved state** dialog instead; choose **Resume Session** unless you intend to abandon the local copy
- Do not clear site data (or wipe Electron app data) during an active session

**Saved session unavailable after a reload:**

This screen means the saved session is unsupported or could not be loaded (for example, a save written by an older, incompatible build).

- Try **Reload** first (0.4.0-beta.3 and later). It leaves the saved data untouched
- **Erase local data** deletes everything the app saved in this browser or Electron profile (the session, the WalletConnect pairing, and preferences such as the hub URL), disconnects the wallet, and reloads. A confirmation (**Erase local data?**) appears first; **Cancel** keeps the data. If a session was in progress you lose the ability to resolve it from this client and may lose the funds in it
- **Retry Hard Reset** appears only after an erase you already confirmed was blocked, with the message `Close other app tabs and wallet connections, then retry`. Close every other tab or window of the player app and any wallet connection, then click it; it runs without a second confirmation
- 0.4.0-beta.1 and 0.4.0-beta.2 show only **Retry Hard Reset** on this screen, and it erases immediately

**Restore failed on the Game tab:**

- The saved session loaded but could not be restored into the game engine. The Game tab shows **Restore failed** with the error and a **Start over** button
- **Start over** erases local data the same way as **Erase local data** above. From 0.4.0-beta.3 it asks for confirmation first (the same **Erase local data?** dialog); 0.4.0-beta.1 and 0.4.0-beta.2 erase immediately

**Full reset from the Wallet tab (0.4.0-beta.2 and later):**

- The **Full reset** button at the top right of the Wallet tab erases all local app data the same way, after a **Reset everything?** confirmation. The button reads **Resetting…** while it runs, then the app reloads
- Use it only when no live session is open, or when you accept losing the ability to resolve one from this client

### Firewall / Proxy

**WebSocket connections blocked:**

- Ensure your network allows WebSocket connections (HTTP Upgrade)
- If behind a corporate proxy, WebSocket traffic may be blocked
- The hub uses standard HTTP ports; configure your proxy to allow WebSocket upgrades on the hub's port
- If the hub lives under a directory (its URL has a path, such as `/hubs/beta/`), the proxy must pass that path through unchanged for the WebSocket upgrades too

## Getting Additional Help

If you continue to experience issues after trying these troubleshooting steps:

1. **Check Known Issues**: Review the [Known Issues](/guides/gaming-known-issues) document for documented problems and workarounds.

2. **Review Documentation**:
   - [Developers Guide](/guides/gaming-developers-guide)
   - [Users Guide](/guides/gaming-users-guide)
   - [Architecture](/guides/gaming-architecture)

3. **Check Repository**: Review the [chia-gaming repository](https://github.com/Chia-Network/chia-gaming) for additional information and issue reports.

4. **Support**: For additional support, visit the [Gaming channel](https://discord.com/channels/1034523881404370984/1275119503273103381) in the official Chia Discord server.
