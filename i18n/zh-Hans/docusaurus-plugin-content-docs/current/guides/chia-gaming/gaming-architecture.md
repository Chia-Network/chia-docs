---
slug: /guides/gaming-architecture
title: Architecture
---

This document explains the architecture and core concepts of the Chia Gaming system. Understanding these concepts is essential for developers building games or integrating with the platform.

## System Overview

The Chia Gaming system enables trustless two-player games using **state channels** on the Chia blockchain. Players lock funds into a shared on-chain coin, play the game entirely off-chain (fast, free, private), and settle the result back on-chain when done.

The system consists of:

- **Player app (hosted)**: Static HTML/JS/CSS/WASM on any web server. Players open it in a browser; the project publishes each release at [chia-network.github.io/chia-gaming/player](https://chia-network.github.io/chia-gaming/player/). Development builds include a **simulator** option for play without real XCH.
- **Player app (Electron desktop)**: The **same** React + WASM bundle, packaged as a native installer (`desktop/`, `tools/build-electron.sh`). Origin is `chiagaming://app`. The desktop shell allowlists hub origins and Cloud Wallet origins, opens Cloud Wallet sign-in and approvals in the system browser, and does not replace the hub. Production installers omit the simulator.
- **Hub**: Matchmaking UI and WebSocket relay. Provides a player list (with **Busy** and **Playing vs** presence) and challenges, and ferries game messages between peers. Hubs are third-party code; anyone can run one. Required for both hosted and desktop players. The player app suggests the public hub `https://hub.nokitlan.com` and remembers the last hub used.
- **Wallet (live play)**: One of three wallet connections signs spends and reads chain state; a full node on the same machine is not required for players.
  - **Cloud Wallet** (`Continue with Cloud Wallet`): the player app signs in with OAuth against the Cloud Wallet for the selected network (`api.vault.chia.net` / `vault.chia.net` on mainnet, `api.vault.chiatest.net` / `vault.chiatest.net` on testnet; `front-end/src/constants/env.ts`) and funds the session from one of the vaults the sign-in granted (`front-end/src/lib/wallet/CloudBlockchainInterface.ts`). Spends become Cloud Wallet signature requests that the player approves in a Cloud Wallet window (a pop-up in the browser, the system browser on desktop); the app polls the request for the result. Cloud Wallet also supplies a deposit address and, on mainnet, a **Buy XCH** purchase page.
  - **Chia wallet** (`Link Wallet`): connected via WalletConnect. The player app reads chain state and submits transactions through the wallet (for example `chia_getCoinRecordsByNames`, `chia_pushTransactions`; `front-end/src/lib/wallet/RealBlockchainInterface.ts`).
  - **Sage Wallet** (`Sage Wallet`): also paired over WalletConnect, with the CHIP-0002 method set Sage implements (`SageMethod` in `front-end/src/constants/wallet-connect.ts`; `front-end/src/lib/wallet/SageBlockchainInterface.ts`).
- **Simulator (development builds only)**: Optional local service (`chia-gaming-sim`, port 5800: HTTP `/health` and WebSocket `/ws`) used instead of a wallet when testing without real XCH. Configured in `front-end/src/settings.ts`. Shown under **Advanced options** only in `--dev` builds of the player bundle.

## State Channels

A state channel is a mechanism that allows two parties to transact off-chain while retaining on-chain security guarantees. The general flow is:

1. **Open**: Both players fund a shared on-chain coin (the "channel coin")
2. **Play**: Game moves happen off-chain, with each state update signed by both parties
3. **Close**: The final state is settled on-chain, distributing funds according to the game outcome

The key insight is that either party can unilaterally close the channel at any time by posting the latest agreed-upon state to the blockchain. This means neither player needs to trust the other; if one party disappears or misbehaves, the other can always recover their funds.

## Coin Hierarchy

The on-chain state is represented by a hierarchy of coins (simplified; see `OVERVIEW.md` in the chia-gaming repository for the full tree including per-player funding coins and the launcher):

```
Funding coins (one per player) → launcher → Channel Coin
    → Unroll Coin → reward coins and/or Game Coins (referee puzzle)
```

- **Channel Coin**: Holds the channel funds after the handshake. Controlled by a 2-of-2 aggregate key; off-chain play updates signed unroll commitments without moving the channel coin until shutdown or dispute.
- **Unroll Coin**: Represents the latest mutually-agreed state with a sequence number. A higher sequence number preempts a lower one during dispute resolution.
- **Game coins**: Created when a game is forced on-chain. Each is governed by a referee puzzle (written in Rue, `puzzles/referee/`) for that game type; on-chain moves are validated against that puzzle if a dispute is forced.

## The Potato Protocol

The "potato" is a conceptual token that alternates between players, determining whose turn it is to act. The protocol ensures:

- Only one player can propose a state update at a time
- Each state update increments a sequence number
- Both players sign each state transition
- The latest signed state is always available for on-chain settlement

The name comes from "hot potato": you hold it when it's your turn, and pass it when you've made your move. Each potato pass is a batch of game actions plus half-signatures over the new unroll commitment. See `OVERVIEW.md` in the chia-gaming repository for the batch protocol, handshake (messages A–D), and handler phases.

## Referee Pattern

Each game type implements a **referee**: a puzzle written in Rue (`puzzles/referee/`) that can validate game moves on-chain. During normal play, the referee is never invoked because both players agree on the game state. However, if a dispute arises:

1. Either player posts the game state on-chain
2. The referee puzzle validates each subsequent move
3. After a timeout or game completion, the referee distributes funds

The referee ensures that even if the off-chain communication breaks down, the game can always be completed fairly, on-chain (albeit more slowly and at transaction cost).

<!-- Legacy anchors preserved for external links -->

<span id="game-handlers"></span>

### Game packages

Each game is a **package**. Its rules are Rue sources under `puzzles/games/<key>/`, compiled to `.clvm.bin` artifacts; its TypeScript/React UI lives under `games/<key>/ui/`, and optional Rust tests under `games/<key>/rust/`. Packages register in `games/registry.json`. Off-chain **handlers** and on-chain **validators** are Rue programs; the Rust host (`src/session_phases/`, `src/channel_state/`, `src/referee/`) runs the channel, potato, and referee without game-specific presentation logic.

To add a game, follow [`GAME_WRITING_GUIDE.md`](https://github.com/Chia-Network/chia-gaming/blob/main/GAME_WRITING_GUIDE.md). Handler calling conventions are in [`HANDLER_GUIDE.md`](https://github.com/Chia-Network/chia-gaming/blob/main/HANDLER_GUIDE.md).

## Connection Types

Per the connectivity model in the chia-gaming repository (`CONNECTIVITY.md`), the **blockchain itself is not a connection**; it is the ground truth. What you connect to in the player app are three operational axes plus session state:

| Axis    | Purpose                                                      | How it is reached                                                                                                                                              |
| ------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wallet  | Sign spends, read balances and coin records                  | Cloud Wallet (OAuth sign-in, signature requests); a Chia or Sage wallet over WalletConnect; simulator only in --dev builds. |
| Hub     | Matchmaking UI (iframe) and message relay | WebSocket to the hub you joined (desktop: origin must be allowlisted)                                                       |
| Peer    | Opponent game traffic                                        | Relayed over the hub's WebSocket                                                                                                                               |
| Session | In-progress channel obligation                               | Local state + on-chain coins; not a socket                                                                                                                     |

### Session Rollover

Durable session state is stored in **IndexedDB** (one complete session record). localStorage holds only small preferences (for example hub URL and network). A reload should restore the session; the player app treats reload like a dropped remote connection and reconnects the wallet and hub. In Electron that storage lives under `chiagaming://app`, not a website origin.

The **hub** connection auto-reconnects with backoff after transient outages (`CONNECTIVITY.md`). Peer traffic rides on the hub WebSocket: if the hub is down, the peer is down. Transient hub or peer loss degrades the session (yellow “Peer pings look stuck”) rather than automatically going on-chain; the player can reconnect or choose **Go On Chain**. Clearing site data (hosted) or app data (desktop) loses the local session; the on-chain obligation remains until shutdown or timeout. Wallet disconnect stalls signing until the wallet is reconnected.

A live session binds to one wallet account (provider scope). Reconnecting that same account resumes work. Connecting a different account is treated as a mismatch: the app does not apply funding or cleanup to the wrong wallet. With Cloud Wallet, that account is the vault chosen in the **Play with** selector; the selector is locked until the session finishes.

<span id="tracker-availability"></span>

### Hub Availability

The hub is only required for:

- Initial matchmaking (player list and challenges)
- Relaying messages between peers during gameplay

It is **not** required for on-chain settlement. If the hub disappears permanently, players can still close the channel on-chain using their locally stored state.

### Hub presence

Each player app tells the hub whether it is available. While a session is live, being restored or started, or while the wallet or blockchain connection is not ready, the app reports itself **busy** with a reason (`in-session`, `restoring`, `starting`, `wallet-disconnected`, `blockchain-not-ready`; `front-end/src/lib/application/Application.ts`). The hub service broadcasts only the busy flag and strips the reasons from the roster it sends to other players (`withoutBusyReasons` in `hub/hub-service/src/index.ts`); each player receives their own reasons privately. The hub UI renders other players as **Busy** (or **Playing vs** an opponent) and shows the reason labels only on the player's own entry (`hub/hub-frontend/src/hub.tsx`).

## WalletConnect Integration

The player app communicates with the Chia wallet via WalletConnect using the `chia` namespace. The following methods are used:

| Method                       | Purpose                                                                |
| ---------------------------- | ---------------------------------------------------------------------- |
| `chia_getWallets`            | List available wallets                                                 |
| `chia_getWalletBalance`      | Check available balance                                                |
| `chia_getNextAddress`        | Get a receive address                                                  |
| `chia_getHeightInfo`         | Get current blockchain height                                          |
| `chia_selectCoins`           | Select coins for channel funding                                       |
| `chia_createOfferForIds`     | Create offers (channel open and optional fee spend) |
| `chia_cancelOffer`           | Cancel an offer when the protocol needs to withdraw it                 |
| `chia_pushTransactions`      | Push signed transactions to the mempool                                |
| `chia_createNewRemoteWallet` | Create a remote wallet for tracking channel coins                      |
| `chia_registerRemoteCoins`   | Register channel coins for observation                                 |
| `chia_getCoinRecordsByNames` | Look up specific coin records                                          |
| `chia_getPuzzleAndSolution`  | Get puzzle/solution for spent coins                                    |
| `chia_getFullNodePeerCount`  | Wallet peer-count check                                                |

Sage pairs over the same WalletConnect transport but advertises its own method set (`SageMethod` in `front-end/src/constants/wallet-connect.ts`); the player app picks the namespace profile (`chia-wallet` or `sage`) from the button the player chose.

### Channel open (handshake)

Opening a channel still lands as **one** on-chain funding transaction, but each wallet goes through **several** WalletConnect steps during the A–D handshake (for example `chia_selectCoins`, `chia_createOfferForIds` for that player’s funding share and for an optional fee offer, and `chia_pushTransactions`). Handshake D is the receiver’s acceptance; each player locally combines the C and D halves, validates the result, and submits the assembled spend. Approve each request in the Chia wallet; a missing approval can make the handshake look stuck even though only one transaction is submitted on chain. With Cloud Wallet the equivalent steps are signature requests, approved in the Cloud Wallet approval window (the system browser on desktop); if Cloud Wallet refuses to cancel a withdrawn offer, the app shows a notice and the offer's coins stay reserved until the player cancels it in Cloud Wallet. Before accepting, the app asks the wallet whether it can cover the buy-in plus the fee (**Checking funds…**) and keeps the consent dialog open with a **Wallet cannot fund this session** message if it cannot. While the funding transaction confirms, the game pane shows a 2048 challenge (`front-end/src/components/Setup2048.tsx`) until the channel is **Active** or setup fails.

Live WalletConnect play can attach a **transaction fee** from the player app Wallet tab (mojos or XCH). The default is **100,000,000 mojos** (0.0001 XCH). Any nonnegative amount is accepted, including **0**; the default is an initial preference (`DEFAULT_TRANSACTION_FEE_MOJOS` in `front-end/src/constants/fees.ts`), not a network minimum. Starting with version 2.7.6, farmers by default don't include transactions paying less than 4 mojos per cost in the blocks they create, so a zero-fee spend can stay in the mempool and never confirm (see [Minimum Fee for Block Inclusion](/chia-blockchain/architecture/mempool/fees/#minimum-block-fee)). Whether a node admits the spend depends on its fee rate (fee divided by the complete bundle's cost) and on congestion; when its mempool is full it rejects rates below 5 mojos per cost unit (`INVALID_FEE_TOO_CLOSE_TO_ZERO`, which a zero fee does not bypass) and rates that do not beat competing transactions (`INVALID_FEE_LOW_FEE`). A configured fee is a validate-only `chia_createOfferForIds` offer, converted in WASM and aggregated into the protocol bundle. If that offer cannot be signed, the protocol spend is still submitted without a fee and the UI warns. Simulator sessions do not use this fee path.

## Security Model

The security of the system rests on several guarantees:

1. **Unilateral close**: Either player can always close the channel on-chain
2. **Latest state wins**: Higher sequence numbers always supersede lower ones
3. **Timeout protection**: If one player disappears during an on-chain dispute, the other can claim funds after a timeout
4. **Hub is a relay, not a co-signer**: The hub ferries matchmaking and game messages; it does not hold channel keys or settle balances. Players still rely on signed off-chain state and on-chain puzzles for security.
5. **Wallet isolation**: The player app never has access to private keys; live signing happens in the connected wallet (a WalletConnect wallet's approval prompts, or Cloud Wallet's signature-request approvals)

## Frontend Architecture

The frontend is one player bundle plus a separately deployed hub. The player bundle is either **hosted** as static files or **packaged** in Electron; both load the hub iframe.

### Player App

The **hosted** form of the player bundle (static files in a browser):

- Fully static (HTML/JS/CSS/WASM): no server-side logic
- Contains the WASM game engine compiled from Rust
- Offers three wallet connections on the Choose Connection screen: **Continue with Cloud Wallet**, **Link Wallet** (WalletConnect), and **Sage Wallet**; the **Network** toggle sits under **Advanced options**
- Cloud Wallet sign-in, approvals, and **Buy XCH** open in pop-up windows on the player app's origin; its OAuth callback is `<player URL>/oauth/callback`
- Persists durable session state in IndexedDB
- Loads the hub's matchmaking UI in an iframe (session credential via origin-restricted `postMessage`, not in the iframe URL)
- Development (`--dev`) builds add **Continue with Simulator** under **Advanced options** and a local-hub shortcut

### Player App (Electron desktop)

- Same `front-end/` bundle as the hosted app, inside a sandboxed Electron shell (`desktop/`)
- Custom scheme `chiagaming://app` (not `file://`), so storage and WASM behave like the hosted origin
- Production installers ship with **Cloud Wallet**, **Link Wallet**, and **Sage Wallet**; the simulator and local-hub shortcut exist only in `--dev` desktop builds
- Cloud Wallet sign-in and signature approvals open in the **system browser** (Electron has no passkey support). Sign-in returns through a one-time loopback listener on `127.0.0.1`; approvals need no return path because the app polls the signature request; token requests are relayed by the main process (`desktop/src/main/cloudWalletBrowser.ts`). The allowed Cloud Wallet origins are `cloudWalletOrigins` in `config.json`
- Still talks to a **hosted hub** over the network; the shell allowlists hub origins (`config.json` `hubOrigins`, defaulting to `https://hub.nokitlan.com`, plus hubs entered in the picker)
- Does not include the hub service. Build with `tools/build-electron.sh`, or download desktop installers from [0.4.0-beta.3](https://github.com/Chia-Network/chia-gaming/releases/tag/0.4.0-beta.3). A release whose installers are unsigned says so in its notes; verify downloads against the checksum files. See [`desktop/README.md`](https://github.com/Chia-Network/chia-gaming/blob/main/desktop/README.md).

<span id="tracker-lobby--relay"></span>

### Hub (Matchmaking + Relay)

- Express + WebSocket service
- Serves the hub UI (player list with **Busy** / **Playing vs** presence, challenges, optional different buy-ins per player)
- Relays game messages between connected peers
- Loaded inside an iframe within the player app (hosted or Electron)
- Must be on a **different origin** from the player app (security boundary). The player app passes a hub session credential with origin-restricted `postMessage`, not in the iframe URL.

This separation ensures that the hub (which is third-party code) cannot access the player app's wallet session or game state.
