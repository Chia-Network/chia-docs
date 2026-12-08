---
title: Airdrops
slug: /cloud-wallet/airdrops
---

This guide shows how to send a token (CAT) from a Cloud Wallet vault to many recipients at once with an airdrop, then track the recipients and manage clawbacks.

:::info

You need a Cloud Wallet account and a vault that holds a token with a spendable balance. If you have not created a vault yet, follow the [Getting Started Guide](/cloud-wallet/getting-started) first. To add tokens to a vault, see [Tokens](/cloud-wallet/tokens).

:::

## Prerequisites

- An active [Chia Cloud Wallet](https://vault.chia.net/) account with a vault that holds a token with a spendable balance
- Access to your vault spend key (Chia Signer app or passkey) to sign the airdrop
- A CSV file of recipients (see [Prepare the CSV file](#prepare-the-csv-file))
- XCH in the same vault to pay the network fee

## What an airdrop does

An airdrop sends one token from your vault to every address in a CSV file in a single transaction. You can give any recipient a clawback window (in minutes), and you can return that recipient's tokens to your vault until the window ends. See [Send Clawback](/cloud-wallet/send-clawback) for how clawbacks work.

Airdrops cannot be undone once sent, except through a clawback.

## Open the Create Airdrop page

You can start an airdrop from your vault or from a token's snapshot of holders.

From your vault, the airdrop sends from that vault:

- Vault page: open the vault's `⋯` (More) menu and click `Create Airdrop`. You choose the token and the recipients.
- A token in the vault: go to the vault's `Tokens` tab, open the token and click `Create Airdrop`. The token is already selected.

From a token's page, the token is already selected and you choose the vault to send from (it's picked for you when only one of your vaults holds the token). `Download Template` then lists the snapshot's holder addresses, without your sending vault, with the amounts left for you to fill in:

- `Saved Snapshots` tab: click `Airdrop` on a saved snapshot.
- `Token History` tab: open the snapshot's `⋯` menu and click `Create Airdrop`. It's disabled when the snapshot has no holders.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/airdrops-01_vault_menu_light.png" alt="Vault More menu with the Create Airdrop item" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/airdrops-01_vault_menu_dark.png" alt="Vault More menu with the Create Airdrop item" width="100%" className="theme-image-dark"/>
</div>

## Prepare the CSV file

Click `Download Template` in the `Recipients` card to get `Airdrop_Template.csv`, which has the header row and one example row to replace (from a snapshot, one row per holder instead). The file has one recipient per row with these columns:

| Column                         | Description                                                                                                                             |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `Address`                      | The recipient's address (or puzzle hash)                                                                                                |
| `Amount`                       | The amount of the token to send, with up to 3 decimals                                                                                  |
| `Clawback (minutes, optional)` | How long the clawback stays open, as a whole number of minutes counted from when the airdrop is created. Leave it empty for no clawback |

Example:

```text
Address,Amount,"Clawback (minutes, optional)"
xch1q7…3xk,10,
xch1z9…v4m,0.125,1440
```

The `Recipients` card describes the same three columns. The recipients table shows the clawback as `Clawback Window` (a duration) while you prepare the airdrop and as `Clawback Expiry` (a date) once the airdrop is created, because the app turns the minutes into an expiration time when it creates the airdrop.

Notes:

- The header row is optional. Blank lines are ignored.
- Only `.csv` files can be uploaded.
- A file supports up to about 38,000 recipients. For more, split the file into several airdrops.
- `Address` must be an address for the vault's network (`xch` on mainnet, `txch` on testnet) or a 64-character hex puzzle hash (an `0x` prefix is fine).
- A recipient must not be the vault you are sending from. The row shows `You can't airdrop to the vault you're sending from.` and the file is not accepted until you remove the row.
- `Amount` must be greater than 0 with up to 3 decimals.
- The clawback is blank or a whole number of minutes. 0 is not accepted, and a value that looks like a timestamp is rejected with `Clawback looks like a timestamp. Use minutes, like 30.`
- List each address once per clawback value. A repeat shows `Duplicate of row N. List each address once per clawback expiration.`

These checks run when the file is uploaded, and each failing row is highlighted in the recipients table with its message.

## Create the airdrop

1. Log in to your [Chia Cloud Wallet](https://vault.chia.net/) account.

2. Open the `Create Airdrop` page using one of the entry points above.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/airdrops-02_create_form_light.png" alt="Create Airdrop page with the Token, Recipients and Fee cards" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/airdrops-02_create_form_dark.png" alt="Create Airdrop page with the Token, Recipients and Fee cards" width="100%" className="theme-image-dark"/>
</div>

3. In the `Token` card, choose the token to send. It is already selected when you came from the token in the `Tokens` tab, or when the vault holds only one token with a spendable balance. Only tokens with a spendable balance can be selected, and the card's footer shows the spendable balance of the selected token.

4. In the `Recipients` card, drop your CSV file or click `Browse Files`. Use `Replace` or the remove button to change the file.

   The file is checked right away. If rows have problems, the card says how many rows have problems and highlights them with their message in the recipients table. Fix them in your file and upload it again. If the total is more than the vault's spendable balance, lower the amounts or add more of the token to the vault.

   When the file is valid, the recipients table ends with a summary row showing the number of recipients and the total amount.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/airdrops-03_recipients_light.png" alt="Recipients card with a valid CSV file and the recipients table" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/airdrops-03_recipients_dark.png" alt="Recipients card with a valid CSV file and the recipients table" width="100%" className="theme-image-dark"/>
</div>

5. In the `Fee` card, enter a fee. It is paid in XCH from the same vault, and the card's footer shows the vault's spendable XCH.

6. Click `Create Airdrop`. The button stays disabled until the airdrop can be sent (a vault, a token, a valid file and enough of the token in the vault); hovering over it tells you what is missing. When the airdrop is created, the app shows `Airdrop created. Sign it to send.`, opens the signing request and takes you to the vault's `Transactions` tab.

7. Sign the airdrop with your Chia Signer app or passkey. It is submitted to the network as soon as it is signed.

## Track an airdrop

The airdrop appears in the vault's transaction list as `Airdrop` with the number of recipients and, when any use a clawback, how many have one. Open the transaction to see the recipients table and click `Download CSV` to save the file you sent.

Once the airdrop is submitted, the recipients table has a `Status` column that shows where each recipient's payment stands:

| Status             | Meaning                                                            |
| ------------------ | ------------------------------------------------------------------ |
| `Pending`          | The payment is not on-chain yet                                    |
| `Delivered`        | The tokens are on-chain and the payment has no clawback            |
| `Clawback pending` | The clawback window is still open                                  |
| `Clawback expired` | The clawback window has ended and the payment is not finalized yet |
| `Finalized`        | The clawback was finalized so the recipient can spend the tokens   |
| `Clawed back`      | The tokens were returned to your vault                             |

On small screens the status shows in the details under each recipient instead.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/airdrops-04_tx_details_light.png" alt="Airdrop transaction details with the recipients table and Status column" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/airdrops-04_tx_details_dark.png" alt="Airdrop transaction details with the recipients table and Status column" width="100%" className="theme-image-dark"/>
</div>

If a clawback window ends before the airdrop has finished delivering, the table flags that row and warns that the payment can no longer be clawed back.

When recipients have a clawback, the transaction also has a `Clawbacks` section. Each entry shows the amount, the number of recipients and when the clawback ends, with these actions:

- `Claw Back`: return the tokens to your vault. It only returns payments whose clawback window is still open and skips the ones that have ended.
- `Finalize`: end the clawback early so the recipients can spend the tokens.
- `Push Through`: after the clawback expires, send the tokens to recipients whose wallets do not support clawbacks.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/airdrops-05_clawbacks_light.png" alt="Clawbacks section of an airdrop with the Claw Back and Finalize actions" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/airdrops-05_clawbacks_dark.png" alt="Clawbacks section of an airdrop with the Claw Back and Finalize actions" width="100%" className="theme-image-dark"/>
</div>

If a batch has payments with different clawback windows, the entry says how many are still pending and how many have expired. After a partial claw back or finalize, the batch is split into one entry per outcome, such as `Clawed back` or `Finalized`. The entry with payments that are still unspent keeps the actions, so you can push through the expired ones. For clawed back payments, `Download CSV` saves the returned recipients in the airdrop template format, with the clawback column blank, so you can upload it as a new airdrop.

Clawback actions are only available after the airdrop confirms on-chain.

## Related

- [Send Clawback](/cloud-wallet/send-clawback)
- [Tokens](/cloud-wallet/tokens)
- [Tooltips](/cloud-wallet/tooltips)
