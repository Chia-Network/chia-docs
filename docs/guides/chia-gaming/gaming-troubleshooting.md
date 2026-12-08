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
cargo install wasm-pack --version 0.15.0
```

**WASM build fails with clang errors (macOS):**

```bash
brew install llvm
# Build scripts auto-detect Homebrew LLVM paths
```

**`wasm32-unknown-unknown` target not installed:**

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

This is harmless. Silence with:

```bash
cd front-end && pnpm approve-builds
cd hub && pnpm approve-builds
```

**Node version too old:**

The project requires Node.js 22+. Check your version with `node --version`.

### Chialisp / Hex Files

**Missing compiled CLVM artifacts:**

```bash
./tools/build-chialisp.sh
```

This recompiles all `.clsp` sources (same script used by `run-local-demo.sh` and `tools/build-deploy.sh`). The compiler emits `.hex` and then `.clvm.bin` runtime artifacts.

## Runtime Issues

### Simulator

**Simulator not responding on port 5800:**

```bash
# Build and run the simulator
cargo build --features sim-server --bin chia-gaming-sim
./target/debug/chia-gaming-sim
```

The simulator uses a **single** port: 5800 for HTTP (`GET|POST /health`) and WebSocket (`/ws`). Ensure nothing else is using this port.

**Port conflicts with hub:**

The hub defaults to port 5801 if `PORT` is not set. Always set `PORT` explicitly:

From a **source checkout** (local demo):

```bash
PORT=3003 node hub/hub-service/dist/index-rollup.cjs --self 'http://localhost:3003' --dir ./hub/hub-frontend/serve
```

From a **release zip** (`service.js` at the archive root):

```bash
PORT=3003 node service.js --self 'http://localhost:3003' --dir /path/to/extracted-hub-archive
```

### Player App

**Blank page or JS errors:**

- Verify WASM files exist in `front-end/dist/` (`chia_gaming_wasm.js`, `chia_gaming_wasm_bg.wasm`)
- Verify Chialisp build artifacts exist (run `./tools/build-chialisp.sh`)
- Check browser console for 404 errors on assets

**`build-meta.json` errors:**

The player app reads `build-meta.json` from the server root to determine the asset base path. If this file is missing or malformed, assets will fail to load. The `run-local-demo.sh` script generates this automatically.

<span id="tracker"></span>

### Hub

**Hub iframe not loading:**

- Verify the hub is running on a **different origin** from the player app
- Check the browser console for CSP (Content Security Policy) errors
- Verify the `--self` flag matches the public URL of the hub
- **Electron:** the hub origin must be on the desktop allowlist (`hubOrigins` in the app `config.json`, or typed into the in-app picker). A newly trusted hub reloads the window once. See [`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md).

**WebSocket connection failures:**

- Verify the hub's `--self` URL is accessible from both players' browsers or desktop apps
- Check for firewall or proxy rules blocking WebSocket upgrades
- Ensure the hub process is still running

## WalletConnect Issues

### Connection

**WalletConnect pairing fails:**

- Ensure the Chia wallet is **2.7.1 or later** (minimum)
- Check that the wallet's WalletConnect feature is enabled
- Confirm the player-app network setting matches the wallet (mainnet or testnet11)
- Try regenerating the pairing URI by refreshing the player app

**"No matching key" or namespace errors:**

The gaming system requires specific WalletConnect methods. Ensure your wallet supports the `chia` namespace with the required methods. See `front-end/src/constants/wallet-connect.ts` in the repository for the full list.

### During Gameplay

**Handshake hangs:**

1. Check your Chia wallet for pending approval requests
2. Confirm each wallet is connected, synced, and has no pending WalletConnect approvals
3. If you rejected or cancelled a funding request in the wallet, look for the refusal notice in the player app and choose **Retry** (see below)
4. Check the browser console for WebSocket errors
5. Ensure both players are connected to the same hub and the same network

**Wallet did not fund the channel:**

- If the wallet refuses a channel funding request (for example you reject the `chia_createOfferForIds` prompt, so the wallet reports `Operation cancelled by user`), the player app shows **The wallet did not fund the channel: _reason_. Retry to ask the wallet again, or dismiss to cancel this session.** with **Retry** and **Dismiss** buttons
- **Retry** (or **Enter**) sends the same funding request to the wallet again; approve it there to continue the handshake
- **Dismiss** (or **Escape**) gives up the request and cancels this session
- The refusal is saved with the session, so a reload shows the same notice until you choose
- This needs the 0.4.0-beta.3 player app or later; earlier builds failed the session as soon as the wallet refused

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

**Cloud Wallet button unavailable or incomplete:**

- Cloud Wallet is disabled in the UI (`Cloud Wallet is temporarily unavailable`)
- Use **Link Wallet** (WalletConnect) for live play

**Desktop installer blocked by the OS:**

- 0.4.0-beta.1 macOS and Windows installers are unsigned; Gatekeeper and SmartScreen warnings are expected
- Verify the file against `SHA256SUMS-mac.txt` or `SHA256SUMS-win.txt` on [0.4.0-beta.1](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.1) before allowing it

## User Troubleshooting

For documented limitations and workarounds, see [Known Issues](/guides/gaming-known-issues).

### Connection Issues

**Shutdown hangs or incomplete:**

- Both players should keep the app open until shutdown completes
- Check each wallet for pending WalletConnect approvals
- Follow the **Channel** status in the Game tab dashboard. A cooperative close shows **Shutting Down**, then **Finalizing clean shutdown** while the close confirms, and **Clean shutdown successful** once the session is finished. A session that went on chain shows **Going On Chain**, **Unrolling**, then **Unrolled to chain** while hands are still being resolved on chain, and **All games complete** once every hand has resolved. If the chain resolved from a stale channel state, the detail next to **Unrolled to chain** reads **Stale channel state**
- The dashboard action shows **Done** once the channel has resolved; nothing more is needed from you

### Session Management Issues

**Resume Session / Start over after reload:**

- A normal reload should restore the session from IndexedDB
- If the previously-saved-state dialog appears, choose **Resume Session** unless you intend to abandon the local copy
- Resuming a session that is still in progress switches to the Game tab. Resuming a session that already finished with a clean shutdown keeps the tab you were on; the dashboard shows **Clean shutdown successful**
- Clearing site data cannot be undone from the server; channel coins may remain on-chain until timeout if you abandon mid-game

### Firewall / Proxy

**WebSocket connections blocked:**

- Ensure your network allows WebSocket connections (HTTP Upgrade)
- If behind a corporate proxy, WebSocket traffic may be blocked
- The hub uses standard HTTP ports; configure your proxy to allow WebSocket upgrades on the hub's port

## Getting Additional Help

If you continue to experience issues after trying these troubleshooting steps:

1. **Check Known Issues**: Review the [Known Issues](/guides/gaming-known-issues) document for documented problems and workarounds.

2. **Review Documentation**:
   - [Developers Guide](/guides/gaming-developers-guide)
   - [Users Guide](/guides/gaming-users-guide)
   - [Architecture](/guides/gaming-architecture)

3. **Check Repository**: Review the [chia-gaming repository](https://github.com/Chia-Network/chia-gaming) for additional information and issue reports.

4. **Support**: For additional support, visit the [Gaming channel](https://discord.com/channels/1034523881404370984/1275119503273103381) in the official Chia Discord server.
