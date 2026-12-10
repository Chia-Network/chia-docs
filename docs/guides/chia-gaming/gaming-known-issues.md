---
slug: /guides/gaming-known-issues
title: Known Issues
---

:::warning Early beta

This is an **early beta**. Expect issues and breaking changes. Compatibility is best-effort. The following known issues are being tracked and worked on.

:::

:::tip Troubleshooting

For steps to resolve common problems, see the [Troubleshooting Guide](/guides/gaming-troubleshooting).

:::

<!-- Legacy anchors preserved for external links -->

<span id="developer-issues"></span>
<span id="common-setup-issues"></span>
<span id="easy-developer-configuration-not-available"></span>
<span id="user-facing-issues"></span>
<span id="uiux-issues"></span>
<span id="gameplay-issues"></span>
<span id="performance-issues"></span>

## Game Availability

**California Poker (CalPoker)**, **Space Poker**, and **Krunk** are available as beta reference games. On-chain rules and UI are still undergoing changes.

<span id="cloud-wallet-not-ready"></span>

### Cloud Wallet

**Status:** Supported. **Continue with Cloud Wallet** is the first option on the Choose Connection screen in the hosted player app and the desktop app, alongside **Link Wallet** (WalletConnect) and **Sage Wallet**. Earlier guides said the integration was incomplete; that no longer applies. See [Connecting a wallet](/guides/gaming-users-guide#connecting-a-wallet) in the Users Guide and the Cloud Wallet entries under [User-Facing Issues](#user-facing-issues) below.

### Simulator only in development builds

**Problem**: **Continue with Simulator** (under **Advanced options**) appears only in development builds: the local demo (`./run-local-demo.sh`) and desktop builds made with `--dev`. The hosted release and the desktop installers do not show it.

**Workaround**: Build from source for simulator testing. For live play, connect Cloud Wallet, a Chia wallet via **Link Wallet**, or **Sage Wallet**.

### Desktop installers may be unsigned {#unsigned-desktop-installers-040-beta1}

**Problem**: Release CI signs the macOS and Windows installers only when its signing credentials are configured. When they are not, the release ships unsigned installers and its release notes say so; macOS Gatekeeper and Windows SmartScreen warnings are then expected. The 0.4.0-beta.1 installers were unsigned.

**Workaround**: Verify the download against the SHA-256 checksum file on the same release (`SHA256SUMS-mac.txt`, `SHA256SUMS-win.txt`, or `SHA256SUMS-linux.txt`), for example on [0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3). Allow the app through the OS prompt only if the checksum matches.

## Developer Issues

### Easy Developer Configuration Not Available

The config-directory workflow described in older material is not available. Network, WalletConnect, and port settings are updated in the codebase. See the [Manual Configuration](/guides/gaming-developers-guide#manual-configuration) section in the Developers Guide.

### WASM Build Failures on macOS

**Problem**: The WASM build fails with clang errors, or the final link fails with undefined `blst_*` symbols. C dependencies such as `blst` must be compiled by a `clang` that targets `wasm32` and archived with `llvm-ar`; the macOS `ar` cannot index WebAssembly objects.

**Workaround**: Install LLVM (`brew install llvm`, or `tools/check-build-deps.sh --install`). Homebrew's LLVM can stay keg-only: the build scripts source `tools/wasm-toolchain.sh`, which finds it. If a build already failed with undefined `blst_*` symbols, clear the cached library once with `(cd wasm && cargo clean --release --target wasm32-unknown-unknown -p blst)`. See the [Developers Guide](/guides/gaming-developers-guide#developer-dependencies) prerequisites.

### `ERR_PNPM_IGNORED_BUILDS` Warning

**Problem**: During `pnpm install` you may see warnings about ignored build scripts for `@parcel/watcher` and `esbuild`.

**Impact**: This is harmless. Those packages ship pre-built native binaries as fallbacks, so the build completes without running those scripts.

**Resolution**: The approvals live in `allowBuilds` in the root `pnpm-workspace.yaml`, which already approves `@parcel/watcher`, `esbuild`, and `electron`, so a current checkout should not warn. If it does, run `pnpm approve-builds` from the repository root and commit the updated `pnpm-workspace.yaml`.

## User-Facing Issues

### "Generate Room" button contrast (fixed in Alpha 2)

**Status:** Fixed. Matchmaking no longer uses a Generate Room control; players connect to a hub and challenge from the player list.

### Handshake progress feedback (fixed in Alpha 2)

**Status:** Fixed. The UI shows progress during the handshake and channel-confirmation phases, and a [2048 challenge](/guides/gaming-users-guide#the-2048-challenge) to pass the time until the channel is **Active**.

### Funds left on-chain after shutdown (fixed in Alpha 2)

**Status:** Fixed. Current builds return channel funds on cooperative shutdown. Both players should keep the app open until shutdown finishes.

### Handshake Timing

**Problem**: Opening a channel requires one on-chain spend bundle to confirm; both wallets must see the channel reach **Active**, which takes several minutes on mainnet (~1 minute per peak). During the handshake, each wallet must also approve **several** requests, not a single tap: over WalletConnect these are `chia_selectCoins`, `chia_createOfferForIds` (including an optional fee offer), and `chia_pushTransactions`; with Cloud Wallet they are signature requests approved in the Cloud Wallet approval window.

**Impact**: The challenged player may wait a long time before the channel is playable. This is expected for on-chain handshakes. If progress stalls, check both wallets for pending approvals.

### Pending WalletConnect Requests

**Problem**: The Chia wallet may have pending WalletConnect requests that are not immediately visible, so the handshake or gameplay can appear stuck.

**Workaround**: Check the Chia wallet application for pending approval requests. The Chia Wallet may not come to the foreground for WalletConnect; switch to the wallet app manually when approval is needed.

### Cloud Wallet sign-in and approvals need a pop-up or the system browser

**Problem**: In the browser, Cloud Wallet sign-in, signature approvals, and **Buy XCH** open in a pop-up window. If the browser blocks it, sign-in does not complete and the player app shows a notice that the approval window was blocked (or closed before it finished). In the desktop app, sign-in and approvals open in the **system browser** instead, because the desktop shell has no passkey support; nothing Cloud Wallet renders inside the app.

**Workaround**: Allow pop-ups for the player app's site, then use the notice's **Open approval** button. On desktop, finish the step in the browser tab that opened; the app window returns to the front when sign-in completes. **Cancel** in the Wallet tab ends a pending sign-in, which otherwise gives up after five minutes.

### Buy XCH is unavailable on testnet

**Problem**: With Cloud Wallet connected on **Testnet**, the Wallet tab and the challenge dialog show **Deposit** but not **Buy XCH**. The public testnet Cloud Wallet sells no XCH.

**Workaround**: Fund the vault with a transfer: open **Deposit**, then scan the QR code or use **Copy address**. On mainnet, **Buy XCH** opens the Cloud Wallet purchase page; a bank microdeposit takes 1-2 business days and must be confirmed in Cloud Wallet before the funds arrive.

### Cannot switch vaults during a session

**Problem**: When a Cloud Wallet sign-in grants more than one vault, the **Play with** selector in the Wallet tab is disabled while a session is open, with the note **Finish the session to switch wallets.**

**Workaround**: Finish or shut down the session, then pick another vault. A session is bound to the wallet that funded it.

### Cloud Wallet refused to cancel an offer

**Problem**: When the protocol withdraws a funding offer but Cloud Wallet refuses the cancellation, the player app shows a notice: "Cloud Wallet would not cancel offer `<id>`, so its coins stay reserved. Cloud Wallet said: `<reason>`." The coins stay reserved in the vault until the offer is cancelled.

**Workaround**: Cancel that offer in Cloud Wallet to release the coins, then **Dismiss** the notice.

### Expired pairing QR code

**Problem**: A **Link Wallet** or **Sage Wallet** pairing proposal that is not scanned in time expires. The Wallet tab then shows **QR code expired**: "This connection request timed out. Generate a new QR code to connect your wallet."

**Workaround**: Choose **Generate new QR code** and scan the new code promptly, or **Cancel** to return to Choose Connection. A page refresh is not needed.

### Wallet account mismatch on reconnect

**Problem**: A live session is bound to the wallet account that funded it. If you reconnect a different account, the app treats that as a mismatch and does not apply funding or cleanup to the new account.

**Workaround**: Reconnect the same wallet (same account) that opened the channel. If you cannot recover that account, follow on-chain timeout and shutdown rules for the channel coins.

### Session Persistence

**Problem**: Durable session state lives in IndexedDB (plus small preferences in localStorage). Clearing site data, using another profile, wiping Electron app data, or erasing the app's local data yourself (**Full reset** on the Wallet tab, or **Erase local data** and **Start over** on a recovery screen) drops the local session.

**Impact**: Channel coins remain on-chain until timeout or shutdown. Funds are not necessarily lost permanently, but they can stay locked until the protocol resolves.

**Workaround**: Do not clear site data during an active session. A normal page reload restores the session automatically (0.4.0-beta.2 and later; 0.4.0-beta.1 shows a **Previously saved state** dialog, where you choose **Resume Session** unless you intend to abandon the local copy). If the **Saved session unavailable** screen appears instead, try **Reload** before **Erase local data** (both 0.4.0-beta.3 and later). **Full reset** asks for confirmation from 0.4.0-beta.2, **Erase local data** and **Start over** from 0.4.0-beta.3; **Retry Hard Reset**, offered after a confirmed erase was blocked, runs without one. See the [Troubleshooting Guide](/guides/gaming-troubleshooting) for each screen.

### Busy players cannot be challenged

**Problem**: A player who is in a session, restoring or starting one, or whose wallet or blockchain connection is not ready shows **Busy** in the hub player list and has no **Challenge** button. Other players are not told the reason; only the busy player sees it on their own entry (for example **Wallet disconnected**).

**Impact**: This is expected. Wait for the player to become available, or ask them to finish their session or reconnect their wallet.

<span id="tracker-websocket-relay"></span>

### Hub WebSocket Relay

**Problem**: Game messages are relayed through the hub WebSocket. If that connection drops for an extended time, play stalls. Peer traffic requires the hub.

**Impact**: Brief outages may recover via hub auto-reconnect and show a yellow “Peer pings look stuck” state. That does **not** automatically move the session on-chain; the player can wait for reconnect or choose **Go On Chain** (see `CONNECTIVITY.md` in the chia-gaming repository).

### Shutdown Interrupted

**Problem**: Closing the player app (browser tab or Electron window) during cooperative shutdown can interrupt the shutdown flow.

**Workaround**: Both players should keep the app open until cooperative shutdown finishes.
