---
slug: /guides/gaming-users-guide
title: Users Guide
---

:::important For Developers

This user guide is intended to help developers test their gaming implementations. **Chia Network Inc will not host a version of this for users to play.** Get the current cut from **[0.4.0-beta.1](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.1)** (hosted player/hub archives or a desktop installer), or build from the [Developers Guide](/guides/gaming-developers-guide). You still need a hub.

:::

:::note Session persistence

Game sessions are persisted in the player app (IndexedDB, with a few small preferences in localStorage). Reloading should restore an in-progress session. Clearing site data, wiping Electron app data, using a different browser profile, or choosing **Start over** still abandons the local copy of that session. Channel coins on-chain are independent of the client: if you abandon a live session, funds follow on-chain timeout and shutdown rules.

:::

## Intro

This guide walks through testing a Chia Gaming implementation with two players (Alice and Bob). You can run the **hosted** player app in a browser or the **Electron** desktop app — both use the same game bundle. Download those from **[0.4.0-beta.1](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.1)**, or host a local demo from the [Developers Guide](/guides/gaming-developers-guide). For live testing, each player connects a Chia wallet (**2.7.1 or later**) via **Link Wallet** (WalletConnect). A **hub** service still provides matchmaking and relays game messages; the desktop app does not include a hub.

The hosted/web build can use **Simulator** for development without real XCH. The Electron app hides the simulator; use **Link Wallet** for live play. A Cloud Wallet option may appear in the UI, but that integration is not complete yet. Both players must use the same network (simulator, mainnet, or testnet11) and the **same hub**.

:::note Network

Live WalletConnect play uses the network selected in the player app (**mainnet** or **testnet11**). Both players and both wallets must be on the same network.

:::

:::important Two players, two wallets

Live WalletConnect testing requires **two separate wallet installations** (for example two computers, or two user profiles each with its own wallet). You cannot run both players from the same wallet on one machine. See the [Developers Guide](/guides/gaming-developers-guide) testing section for details.

:::

:::note Handshaking Timing

Each peak (block) on mainnet takes approximately 1 minute. Opening a channel still lands as **one** on-chain funding transaction. During the A–D handshake each player signs their own funding half; each side then locally combines the C and D halves and submits the assembled spend (see `OVERVIEW.md` in the chia-gaming repository). Each wallet must still approve **several** WalletConnect requests (coin selection, funding offers, and pushing the transaction), not just one prompt. Each wallet must see that transaction confirm and the channel reach **Active** before play begins, so expect several minutes of waiting. The UI shows handshake progress during this period. If you reject a funding request in the wallet, the player app (0.4.0-beta.3 or later) reports that the wallet did not fund the channel and offers **Retry** to ask the wallet again or **Dismiss** to cancel the session.

:::

## Player 1: Alice

1. **Open the player app**: Hosted URL (e.g. `http://localhost:3002`) or the Electron desktop app. See the [Developers Guide](/guides/gaming-developers-guide) for how those two packagings differ.

2. **Connect a chain backend**: **Link Wallet** (WalletConnect, 2.7.1 or later) for live testing. In the hosted/web build you can instead choose **Continue with Simulator**. Electron does not show the simulator. Do not use Cloud Wallet for testing yet.

3. **Check Your Light Wallet** (live play): You should see a `chia_getWalletBalance` request in your Chia Light Wallet. Choose "remember this decision" and confirm the request. Later reconnects should use the **same** wallet account that funded the channel.

4. **Set a transaction fee** (live play): In the player app Wallet tab, set **Transaction fee** (mojos or XCH). The default is **100,000,000 mojos** (0.0001 XCH). The field accepts any amount, including **0**. The default is a starting point, not a network minimum: the network admits a spend by its fee rate (fee divided by the transaction's cost) and by how full the mempool is, so a low or zero fee can be rejected when the mempool is busy. Starting with version 2.7.6, farmers by default don't include transactions paying less than 4 mojos per cost, even when the mempool isn't busy, so a zero fee may never confirm (see [Minimum Fee for Block Inclusion](/chia-blockchain/architecture/mempool/fees/#minimum-block-fee)). Simulator play does not need a fee.

5. **Connect to a hub**: Enter the hub URL (e.g. `http://localhost:3003` for local development) and connect. The hub UI loads in an iframe. It finds opponents and relays messages; it cannot take funds or change game outcomes. In Electron, a new hub origin is allowlisted and the window reloads once so the CSP can include it.

6. **Appear as available**: Once connected, Alice is listed for matchmaking on that hub.

## Player 2: Bob

1. **Open a separate client**: Use a second computer, a private/incognito window, or a second Electron install that does not share Alice’s session storage.

2. **Connect a chain backend**: Simulator (hosted/web only), or a **separate** Chia wallet (2.7.1 or later) via WalletConnect. Both players must use the same network (simulator, mainnet, or testnet11). For live play, set a **transaction fee** the same way as Alice.

3. **Connect to the same hub**: Enter the same hub URL Alice used.

4. **Challenge or accept**: One player challenges the other from the hub player list. Challenges include each player’s channel buy-in and channel/unroll timeouts (defaults are equal buy-ins and 15-block timeouts; timeouts must be in the 3–30 block range). The other player accepts or declines.

5. **Consent and handshake**: The player app shows a consent step, then the on-chain handshake. Wait until the channel is **Active**.

:::warning Handshaking Time

Handshaking on-chain takes a long time. Before the game starts, the channel-creation transaction must confirm and both wallets must see the channel become **Active**. Each peak takes approximately 1 minute, so expect several minutes of waiting.

:::

:::warning Pending WalletConnect Requests

If the handshake seems to hang, check your Chia wallet for any pending WalletConnect requests. The wallet may have a request waiting for approval that needs to be confirmed before the handshake can proceed. If you already rejected a request, the player app shows **The wallet did not fund the channel** with the wallet's reason: choose **Retry** to send the request again and approve it in the wallet, or **Dismiss** to cancel the session. See [Troubleshooting](/guides/gaming-troubleshooting) for details.

:::

## Gameplay

Once the channel is **Active**, propose and play hands in the player app. Beta includes **[California Poker](/guides/gaming-california-poker-rules)** (CalPoker), **[Space Poker](/guides/gaming-space-poker-rules)**, and **[Krunk](/guides/gaming-krunk-rules)**. On-chain Chialisp, rules, and UI may still change.

Buy-ins can be equal or different per player. The per-hand stake is derived from the channel contributions (the UI uses the minimum of the two contributions as the default per-hand stake).

## Game Completion

After a game completes, you'll see the results screen with options to start a new hand or end the session. Clean shutdown returns channel funds when both players cooperate and keep the app open until shutdown finishes. The **Channel** status in the Game tab dashboard reads **Shutting Down**, then **Finalizing clean shutdown** while the close confirms, and **Clean shutdown successful** when the session is finished. A session that went on chain instead shows **Unrolled to chain** until every hand has resolved, then **All games complete**.

## Troubleshooting

For troubleshooting assistance, see the [Troubleshooting Guide](/guides/gaming-troubleshooting) which includes both developer and user-facing troubleshooting information.

## Known Issues

For a complete list of known issues, see the [Known Issues](/guides/gaming-known-issues) document.
