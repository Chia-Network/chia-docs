---
slug: /guides/gaming-users-guide
title: Users Guide
---

:::important Early beta

Chia Gaming is in **early beta**. In the project's own words, the games work end to end on mainnet, and you should still expect bugs; keep your stakes small. The current release is **[0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3)**. You can play in your browser from the hosted player app, install the desktop app, or build from the [Developers Guide](/guides/gaming-developers-guide). You still need a hub to find an opponent; the player app suggests one.

:::

:::note Session persistence

Game sessions are persisted in the player app (IndexedDB, with a few small preferences in localStorage). Reloading restores an in-progress session automatically (0.4.0-beta.2 and later; 0.4.0-beta.1 asks whether to **Resume Session** or **Start over**). Clearing site data, wiping Electron app data, using a different browser profile, or erasing the app's local data yourself (**Full reset** on the Wallet tab, or **Erase local data** and **Start over** on a recovery screen; each asks for confirmation in 0.4.0-beta.3, while earlier builds confirm only **Full reset**) still abandons the local copy of that session. Channel coins on-chain are independent of the client: if you abandon a live session, funds follow on-chain timeout and shutdown rules. See the [Troubleshooting Guide](/guides/gaming-troubleshooting) for each recovery screen.

:::

## Intro

This guide walks through playing a Chia Gaming session with two players (Alice and Bob). You can run the **hosted** player app in a browser or the **Electron** desktop app; both use the same game bundle. For live play, each player connects a wallet: **Cloud Wallet**, a Chia wallet (**2.7.1 or later**) via **Link Wallet** (WalletConnect), or **Sage Wallet**. A **hub** service provides matchmaking and relays game messages; the desktop app does not include a hub.

Development builds (the local demo and `--dev` desktop builds) add a **Continue with Simulator** option for play without real XCH. The hosted release and the desktop installers do not include it. Both players must use the same network (mainnet or testnet11) and the **same hub**.

:::note Network

The **Mainnet** / **Testnet** toggle is under **Advanced options** on the Choose Connection screen. Both players and both wallets must be on the same network. The toggle is locked while a session is open.

:::

:::important Two players, two wallets

Live play requires **two separate wallets** (for example two computers, or two user profiles each with its own wallet). You cannot run both players from the same wallet on one machine. See the [Developers Guide](/guides/gaming-developers-guide) testing section for details.

:::

:::note Handshaking Timing

Each peak (block) on mainnet takes approximately 1 minute. Opening a channel still lands as **one** on-chain funding transaction. During the A–D handshake each player signs their own funding half; each side then locally combines the C and D halves and submits the assembled spend (see `OVERVIEW.md` in the chia-gaming repository). Each wallet must still approve **several** requests (coin selection, funding offers, and pushing the transaction), not just one prompt. Each wallet must see that transaction confirm and the channel reach **Active** before play begins, so expect several minutes of waiting. The UI shows handshake progress during this period, along with a small [2048 challenge](#the-2048-challenge) to pass the time. If you reject a funding request in the wallet, the player app (0.4.0-beta.3 or later) reports that the wallet did not fund the channel and offers **Retry** to ask the wallet again or **Dismiss** to cancel the session.

:::

## Where to play

- **Hosted player app**: open [chia-network.github.io/chia-gaming/player](https://chia-network.github.io/chia-gaming/player/) in a browser. It is a static site that runs entirely in your browser; each published release becomes the default player.
- **Desktop app**: download the macOS, Windows, or Linux installer from the [0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3) release. When a release ships unsigned installers, its release notes say so; expect macOS Gatekeeper or Windows SmartScreen warnings in that case, and verify the download against the `SHA256SUMS-*.txt` files on the same release before allowing it.
- **Self-hosted**: the same release has player and hub archives you can serve yourself. See [Using Release Artifacts](/guides/gaming-developers-guide#using-release-artifacts).

Whichever you use, you also need a **hub**. The hub picker is prefilled with the public hub `https://hub.nokitlan.com`, and anyone can run their own (see [Developers Guide](/guides/gaming-developers-guide)). Both players must join the same hub.

## Connecting a wallet

The **Wallet** tab opens on a **Choose Connection** screen with these options, in order:

1. **Continue with Cloud Wallet**: sign in to your [Cloud Wallet](/cloud-wallet) account and play from one of its vaults.
2. **Link Wallet**: pair a Chia wallet (2.7.1 or later) over WalletConnect by scanning a QR code or pasting the pairing URI.
3. **Sage Wallet**: pair a Sage wallet the same way.
4. **Advanced options** (collapsed): the **Network** toggle (**Mainnet** / **Testnet**) and, in development builds only, **Continue with Simulator**.

### Cloud Wallet

Choosing **Continue with Cloud Wallet** signs you in with your Cloud Wallet account:

- In the **browser**, sign-in and every later approval open in a Cloud Wallet pop-up window. If your browser blocks it, the player app shows a notice with an **Open approval** button; allow pop-ups for the site and open it again.
- In the **desktop app**, sign-in and approvals open in your **system browser** (the desktop shell has no passkey support). Finish signing in there and the app window comes back to the front. **Cancel** in the Wallet tab ends a pending sign-in; an unanswered sign-in gives up after five minutes.

Once connected, the Wallet tab shows **Connected**, the vault name and a shortened address, and the balance in mojos. Below it, Cloud Wallet adds two top-up buttons:

- **Buy XCH** opens the Cloud Wallet purchase page for that vault (a pop-up in the browser, your system browser on desktop). The player app reports **Purchase placed** when the order goes through, or, for a bank microdeposit, that the deposit reaches your bank account in 1-2 business days and that you enter its code in Cloud Wallet to complete the purchase. **Buy XCH** is only offered on mainnet; the public testnet Cloud Wallet sells no XCH.
- **Deposit** shows the vault's receive address as a QR code and text, with a **Copy address** button, for transfers from any other wallet.

If your sign-in grants more than one vault, a **Play with** selector lets you choose which vault funds the session. The selector is disabled during a session with the note **Finish the session to switch wallets.**

### Link Wallet and Sage Wallet

**Link Wallet** and **Sage Wallet** show a QR code and a copyable pairing URI. The Wallet tab reads **Preparing connection…** while the pairing proposal is created, then **Setting up connection.** with the note that you may have to approve some operations in your wallet; **Cancel** aborts either step. With a Chia wallet you should see a `chia_getWalletBalance` request; choose "remember this decision" and confirm it. If you leave the QR code too long, the tab shows **QR code expired** with the text "This connection request timed out. Generate a new QR code to connect your wallet." Choose **Generate new QR code** to try again, or **Cancel** to go back.

Later reconnects should use the **same** wallet account that funded the channel. A different account is treated as a mismatch and is not used for funding or cleanup.

## Player 1: Alice

1. **Open the player app**: the [hosted player app](https://chia-network.github.io/chia-gaming/player/), a self-hosted URL (local demo: `http://localhost:3002`), or the desktop app. See the [Developers Guide](/guides/gaming-developers-guide) for how those packagings differ.

2. **Connect a wallet**: on the **Choose Connection** screen pick **Continue with Cloud Wallet**, **Link Wallet** (WalletConnect, 2.7.1 or later), or **Sage Wallet**. Check the network under **Advanced options** first. In a development build you can instead choose **Continue with Simulator** there. See [Connecting a wallet](#connecting-a-wallet).

3. **Check Your Light Wallet** (Link Wallet): You should see a `chia_getWalletBalance` request in your Chia Light Wallet. Choose "remember this decision" and confirm the request. Later reconnects should use the **same** wallet account that funded the channel.

4. **Set a transaction fee** (live play): In the player app Wallet tab, set **Transaction fee** (mojos or XCH). The default is **100,000,000 mojos** (0.0001 XCH). The field accepts any amount, including **0**. The default is a starting point, not a network minimum: the network admits a spend by its fee rate (fee divided by the transaction's cost) and by how full the mempool is, so a low or zero fee can be rejected when the mempool is busy. Starting with version 2.7.6, farmers by default don't include transactions paying less than 4 mojos per cost, even when the mempool isn't busy, so a zero fee may never confirm (see [Minimum Fee for Block Inclusion](/chia-blockchain/architecture/mempool/fees/#minimum-block-fee)). Simulator play does not need a fee.

5. **Connect to a hub**: The **Hub** tab opens on **Connect to Hub**. The URL field is prefilled with `https://hub.nokitlan.com`; the last hub you connected to is remembered, prefilled, and listed first in the suggestions (open them with the arrow at the right of the field). Type another hub's URL if you have one (local demo: `http://localhost:3003`), then press **Enter** or **Connect**. If the hub is hosted under a directory (its URL has a path, such as `/hubs/beta/`), enter the full URL including that directory. A hub over plain `http` to a remote host gets a warning that the connection is not encrypted. The hub UI loads in an iframe. It finds opponents and relays messages; it cannot take funds or change game outcomes, so never send funds to a hub or to players on it. In Electron, a new hub origin is allowlisted and the window reloads once so the CSP can include it. Do not open the hub URL in its own browser tab: the hub UI only works inside the player app, and hubs can be set up to send a direct visit to the player app instead (the local demo does this, so `http://localhost:3003` in a tab lands on `http://localhost:3002`).

6. **Appear as available**: Choose a display name and **Join Hub**. Alice is now listed under **Connected Players** for matchmaking on that hub. See [Hub presence](#hub-presence) for what other players see.

## Player 2: Bob

1. **Open a separate client**: Use a second computer, a private/incognito window, or a second Electron install that does not share Alice's session storage.

2. **Connect a wallet**: a **separate** wallet (Cloud Wallet account, Chia wallet 2.7.1 or later via Link Wallet, or Sage Wallet), or the simulator in a development build. Both players must use the same network (mainnet or testnet11). For live play, set a **transaction fee** the same way as Alice.

3. **Connect to the same hub**: Enter the same hub URL Alice used.

4. **Challenge or accept**: One player challenges the other from the hub player list. Challenges include each player's channel buy-in and channel/unroll timeouts (defaults are equal buy-ins and 15-block timeouts; timeouts must be in the 3–30 block range). The other player accepts or declines.

5. **Consent and handshake**: The player app shows a **New Session** dialog with the buy-ins and timeouts. If your wallet balance is short, the dialog says how much more you need; with Cloud Wallet it also offers **Buy XCH** and **Deposit** (see [Cloud Wallet](#cloud-wallet)), **Accept** stays disabled, and the dialog updates automatically when the funds arrive. When you choose **Accept**, the button reads **Checking funds…** while the app asks the wallet whether it can cover the buy-in plus the fee. If it cannot, a **Wallet cannot fund this session** message explains the shortfall and the dialog stays open for another try. Then the on-chain handshake runs. Wait until the channel is **Active**.

:::warning Handshaking Time

Handshaking on-chain takes a long time. Before the game starts, the channel-creation transaction must confirm and both wallets must see the channel become **Active**. Each peak takes approximately 1 minute, so expect several minutes of waiting.

:::

:::warning Pending wallet approvals

If the handshake seems to hang, check your wallet for pending requests. A Chia wallet may have a WalletConnect request waiting for approval; Cloud Wallet may have a signature request waiting in its approval window (or your system browser on desktop). The handshake cannot proceed until it is confirmed. If you already rejected a request, the player app shows **The wallet did not fund the channel** with the wallet's reason: choose **Retry** to send the request again and approve it in the wallet, or **Dismiss** to cancel the session. See [Troubleshooting](/guides/gaming-troubleshooting) for details.

:::

### The 2048 challenge

While the channel is being set up, the game pane shows **Setting up channel…** and a small 2048 game headed **Can you get 128 before the channel is set up?** It is a 2x3 board: move tiles with the arrow keys, by swiping, or with the on-screen arrows; the status line reads **Combine matching tiles to reach 128.** Reaching 128 changes it to **You won! Keep playing and see how far you can get!** and play continues. When no moves are left, the board says **No moves left. Try again!** and offers **Play again** (Enter also restarts). The challenge is only a pastime: it has no effect on the channel, and it disappears once the channel is **Active** or setup fails. The arrow keys go to the board while it is visible, except when a dialog, a notification, or a text field has focus.

## Hub presence

The hub lobby lists everyone on that hub under **Connected Players**, with your own entry marked **(You)**. A player who is in a game shows **Playing vs** their opponent's name. A player who is otherwise unavailable shows **Busy** to everyone else; the hub does not tell other players why. On your own entry you see the reason instead: **In a session**, **Restoring a session**, **Starting a session**, **Wallet disconnected**, or **Blockchain not ready**. You cannot send a challenge while you are unavailable, and nobody can challenge a busy player.

## Gameplay

Once the channel is **Active**, propose and play hands in the player app. Beta includes **[California Poker](/guides/gaming-california-poker-rules)** (CalPoker), **[Space Poker](/guides/gaming-space-poker-rules)**, and **[Krunk](/guides/gaming-krunk-rules)**. On-chain rules and UI may still change.

Buy-ins can be equal or different per player. The per-hand stake is derived from the channel contributions (the UI uses the minimum of the two contributions as the default per-hand stake).

## Game Completion

After a game completes, you'll see the results screen with options to start a new hand or end the session. Clean shutdown returns channel funds when both players cooperate and keep the app open until shutdown finishes. The **Channel** status in the Game tab dashboard reads **Shutting Down**, then **Finalizing clean shutdown** while the close confirms, and **Clean shutdown successful** when the session is finished. A session that went on chain instead shows **Unrolled to chain** until every hand has resolved, then **All games complete**.

## Troubleshooting

For troubleshooting assistance, see the [Troubleshooting Guide](/guides/gaming-troubleshooting) which includes both developer and user-facing troubleshooting information.

## Known Issues

For a complete list of known issues, see the [Known Issues](/guides/gaming-known-issues) document.
