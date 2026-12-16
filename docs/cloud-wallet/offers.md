---
title: Offers
slug: /cloud-wallet/offers
---

This guide shows how to create, accept, share, and cancel Offers in the Chia Cloud Wallet.

:::info

You need a Cloud Wallet account and at least one vault. If you have not created a vault yet, follow the [Getting Started Guide](/cloud-wallet/getting-started) first.

:::

## Prerequisites

- An active [Chia Cloud Wallet](https://vault.chia.net/) account with at least one vault
- Access to your vault spend key (Chia Signer app or passkey) to sign offer create, accept, and on-chain cancel transactions

## Open Offers

1. Log in to your [Chia Cloud Wallet](https://vault.chia.net/) account.

2. Open `Offers` from the left-hand menu.

3. Use the tabs to switch between `Offers you accepted` and `Offers you created`. From the header you can also start `Accept Offer` or `Create Offer`.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-01_empty_light.png" alt="Offers page before any offers, with Accept Offer and Create Offer" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-01_empty_dark.png" alt="Offers page before any offers, with Accept Offer and Create Offer" width="100%" className="theme-image-dark"/>
</div>

If you have unsigned offer transactions waiting, a `Pending Signature` section appears above the lists. Use `Sign & Submit` to finish signing, or `Cancel` to discard an unsigned offer.

Vault names on the offers lists and the offer details page are links to that vault.

## Create an Offer

1. From Offers, click `Create Offer`.

2. Next to `You offer from`, choose the vault that will fund the offer.

3. Under `You offer`, click `Add Asset` and select assets you currently hold in that vault (XCH, tokens, or NFTs). Enter amounts as needed. Click `Add Asset` again to offer more than one asset.

4. Under `You receive`, choose what you want in return with `+ XCH`, `+ Token`, or `+ NFT`. You can request assets you do not already hold. For a token, pick a known token or choose `+ Add token details` and enter its asset ID. For an NFT, enter its `nft1…` ID. Leaving this side empty creates a one-sided offer: whoever takes it pays nothing. When you create a one-sided offer, the app asks you to confirm with `Yes, Continue`.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-02_create_light.png" alt="Create Offer form offering 100 DOCS from a vault for 0.05 XCH" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-02_create_dark.png" alt="Create Offer form offering 100 DOCS from a vault for 0.05 XCH" width="100%" className="theme-image-dark"/>
</div>

5. Under `Offer Settings`, choose an `Expiration`: `Expires after` (set days, hours, and minutes) or `Never expires`. `Expires after` is selected by default.

6. Under `Coin Splitting`, leave `Split coins first` selected unless you have a reason to change it. The wallet then runs a separate coin-split transaction (with an optional `Split Fee`) so the offer locks only the amount it needs. `Use coins as they are` skips that transaction, but the offer may lock up a large part of your spendable balance until it is taken or canceled.

7. Optionally check `Add a fee to the offer` and enter an `Offer Fee`. This is rarely needed. It is paid from this vault when someone takes the offer.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-03_settings_light.png" alt="Offer Settings with expiration, coin splitting, and the split fee" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-03_settings_dark.png" alt="Offer Settings with expiration, coin splitting, and the split fee" width="100%" className="theme-image-dark"/>
</div>

8. Click `Create Offer`. Confirm the offer and sign (`Sign and Send` for a passkey, or approve the request in the Chia Signer app).

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-04_confirm_light.png" alt="Confirm dialog for the new offer" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-04_confirm_dark.png" alt="Confirm dialog for the new offer" width="100%" className="theme-image-dark"/>
</div>

After signing, the offer appears under `Offers you created`. When its status is `Open`, you can share it with the counterparty.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-05_created_light.png" alt="Offers you created with an open offer" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-05_created_dark.png" alt="Offers you created with an open offer" width="100%" className="theme-image-dark"/>
</div>

## Share a created Offer

From the created list or the offer details page, open the actions menu while the offer is `Open`:

- `Copy Offer` copies the offer string to the clipboard
- `Download Offer` saves the offer as a file
- `Share on Dexie` posts the offer to [Dexie](https://dexie.space) (confirm with `Share`, then optionally `View on Dexie`)

Only share offers with people you intend to trade with. Anyone who has the offer string or file may be able to take it if they meet the terms.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-07_actions_light.png" alt="Actions menu of an open offer: View Details, Copy Offer, Download Offer, Share on Dexie, and cancel options" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-07_actions_dark.png" alt="Actions menu of an open offer: View Details, Copy Offer, Download Offer, Share on Dexie, and cancel options" width="100%" className="theme-image-dark"/>
</div>

## Accept an Offer

1. From Offers, click `Accept Offer`.

2. Under `Select Vault`, choose the vault that will send the assets you are giving.

3. Under `Offer Details`, paste the offer string (it starts with `offer1`) into the text area, click `Upload File` to load an offer file, or drop an offer file anywhere on the page.

4. Review `You give` and `You receive` (including any NFT royalty lines). Each token shows an `Asset ID` and each NFT shows an `NFT ID`, with a copy button next to it. XCH has no asset ID row. Confirm you have enough balance and any required NFTs.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-06_accept_light.png" alt="Accept Offer with a pasted offer: you give XCH and receive a token" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-06_accept_dark.png" alt="Accept Offer with a pasted offer: you give XCH and receive a token" width="100%" className="theme-image-dark"/>
</div>

5. Check the `Expires` row under the offer details. It shows when the offer expires and is absent for offers that never expire. An expired offer shows the alert `This offer has expired and can no longer be accepted.` and `Accept Offer` is disabled. An offer that was taken or canceled shows `This offer can no longer be accepted. It was taken, canceled, or has expired.`

6. Review fees. If the maker included a fee, the fee card is titled `Additional Fee (Optional)` and says that any fee you enter is added to the `Included Fee` of that amount. Otherwise it is titled `Transaction Fee`.

7. Click `Accept Offer`, then confirm and sign (`Sign and Send` for a passkey, or approve the request in the Chia Signer app).

If the offer asks for one of your NFTs, the Cloud Wallet compares the royalty the offer states for that NFT with the royalty set on the NFT itself. When they differ, clicking `Accept Offer` shows an error: `This offer states the wrong royalty for NFT nft1…, so it can't be taken. Ask whoever created it for a new one.` Without this check, an offer that states no royalty would move the NFT without paying its royalty recipient. The offer cannot be taken as written. Ask the maker to create a new offer for that NFT and accept that one instead.

You cannot accept an offer with the same vault that created it. Accepted offers appear under `Offers you accepted`.

## Manage created Offers

On `Offers you created`, each open offer supports `View Details`, `Copy Offer`, `Download Offer`, and `Share on Dexie` when available. To cancel an offer, use `Cancel Off-Chain` or `Cancel On-Chain` (see [Cancel an Offer](#cancel-an-offer)).

`Offers you accepted` supports `View Details` only.

### Cancel an Offer

`Cancel On-Chain` appears when the offer is open, meaning it is valid on the blockchain. `Cancel Off-Chain` is always available while the offer is pending (for example, the create spend is still waiting in the mempool). For an open offer, `Cancel Off-Chain` appears only if it is enabled for your account, alongside `Cancel On-Chain`. Use the option that is shown.

`Cancel Off-Chain` cancels the offer in the Cloud Wallet and makes reserved funds spendable again. It does not publish a cancellation on the blockchain. If you already shared the offer (for example on [Dexie](https://dexie.space) or as a file), someone who has a copy may still be able to accept it if the offer later becomes valid.

`Cancel On-Chain` submits a cancellation transaction to the blockchain so the offer cannot be accepted by anyone. It takes a `Transaction Fee` and requires a signature.

After an off-chain cancel, if the offer becomes open (for example, a pending create spend later confirms), `Cancel On-Chain` appears so you can finish invalidating it. If an offer's status changes while a cancel dialog is open, the dialog closes and asks you to review the available options.

#### Cancel Off-Chain

1. From `Offers you created` or the offer details page, choose `Cancel Off-Chain` when it is shown.

2. Review the `Cancel Offer Off-Chain` dialog, then click `Cancel Off-Chain`.

#### Cancel On-Chain

1. From `Offers you created` or the offer details page, choose `Cancel On-Chain`.

2. Review the `Cancel Offer On-Chain` dialog and enter a `Transaction Fee` if you want to speed confirmation.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/offers-08_cancel_on_chain_light.png" alt="Cancel Offer On-Chain dialog with a transaction fee" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/offers-08_cancel_on_chain_dark.png" alt="Cancel Offer On-Chain dialog with a transaction fee" width="100%" className="theme-image-dark"/>
</div>

3. Click `Cancel On-Chain` and sign (`Sign and Send` for a passkey, or approve the request in the Chia Signer app).

See [Known Issues](/cloud-wallet/known-issues) for related cancellation limitations.

## Pending transactions and open offers

An open offer is a pending spend from your vault: the coins it offers stay reserved until the offer is taken, cancelled, or expires. In most cases this does not hold up other activity. Once a vault has settled at least one transaction since it was created, recovered, or upgraded, it can have several transactions and offers in flight at the same time, and the Cloud Wallet keeps them valid whichever one confirms first.

The vault runs one transaction at a time in these cases:

- **A brand-new vault.** Until the vault's first transaction has settled, you cannot create a second transaction or offer. The app shows `This new vault's first transaction is still processing. Please wait for it to settle before creating additional transactions or offers.` If that first action was an offer, the vault stays blocked while the offer is open: `Cannot create multiple vault transactions from a fresh vault. Cancel your open offer and perform a transfer to enable parallel transactions.` Cancel the offer, make a transfer (for example, send a small amount to yourself), and create the offer again once the transfer has settled.
- **After a recovery or vault upgrade.** The first transaction after the vault's keys or puzzle change must settle before you create another transaction or offer: `This vault's first transaction after updating keys is still processing. Please wait for it to settle before creating additional transactions or offers.` See [Recovery](/cloud-wallet/recovery) and [Vault Upgrade](/cloud-wallet/vault-upgrade).
- **A recovery in progress.** While a recovery is pending, the vault cannot create transactions or offers until the recovery completes or is cancelled. The app shows `This vault has a recovery in progress. Wait for it to settle, or cancel it, before creating another transaction.` See [Activity during a recovery](/cloud-wallet/recovery#activity-during-a-recovery).

A transaction or offer that is still waiting for a signature counts as pending. Sign it (for offers, from `Pending Signature`) or cancel it to free the vault. You can always cancel the offer that is blocking the vault. Clawing back a transfer you sent with a clawback window is not held up by an open offer; see [Send Clawback](/cloud-wallet/send-clawback#when-a-clawback-has-to-wait).

## Tips

- Keep `Split coins first` selected for most creates so less of your spendable balance stays reserved for the offer.
- Coins reserved by an open offer can reduce your spendable balance until the offer settles or is cancelled.
- A brand-new vault runs one transaction or offer at a time until its first one settles. If you created an offer first, cancel it and make a transfer before creating another. See [Pending transactions and open offers](#pending-transactions-and-open-offers) and [Known Issues](/cloud-wallet/known-issues).

## Troubleshooting

- If the vault is still being minted, wait until this clears: `This vault is currently being minted. You cannot perform transactions until the minting process is complete.`
- If the app says the vault's first transaction is still processing, that it cannot create multiple transactions from a fresh vault, or that a recovery is in progress, see [Pending transactions and open offers](#pending-transactions-and-open-offers)
- For create or accept failures, check balances, NFT ownership, and that the offer has not expired or already been taken
- If accepting fails with `This offer states the wrong royalty for NFT nft1…, so it can't be taken. Ask whoever created it for a new one.`, the offer records a royalty for an NFT you would give that does not match the royalty set on the NFT. No setting in the Cloud Wallet changes this. Ask the maker for a new offer for that NFT (see [Accept an Offer](#accept-an-offer))
- For signing problems, confirm your Chia Signer app or passkey can approve the `Confirm Offer` request
- For additional support, use [In App Support](/cloud-wallet/in-app-support)
