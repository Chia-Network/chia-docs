---
sidebar_label: Offers
title: Offer CLI
slug: /reference-client/cli-reference/offer-cli
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<details><summary>Note about Windows command escaping</summary>

This document will use Linux/MacOS RPC syntax. When running rpc commands on Windows, you'll need to escape all quotes with backslashes.

For example, here is a typical RPC command on Linux and MacOS:

```powershell
chia rpc wallet create_new_wallet '{"wallet_type": "nft_wallet"}'
```

To run the same command on Windows, you need to escape the quotes, so it looks like this:

```powershell
chia rpc wallet create_new_wallet '{\"wallet_type\": \"nft_wallet\"}'
```

</details>

## Reference

### `make_offer`

Functionality: Create an offer of XCH/CATs/NFTs for XCH/CATs/NFTs.

Usage: `chia wallet make_offer [OPTIONS]`

Options:

| Short Command |              Long Command              |   Type  | Required | Description                                                                                                                                                    |
| :-----------: | :------------------------------------: | :-----: | :------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|      -wp      | --wallet-rpc_port | INTEGER |   False  | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml  |
|       -f      |              --fingerprint             | INTEGER |   False  | Set the fingerprint to specify which wallet to use                                                                                                             |
|       -o      |                 --offer                |   TEXT  |   True   | An asset to offer and the amount, formatted like asset:amount (see below). Can be repeated                  |
|       -r      |                --request               |   TEXT  |   False  | An asset to receive and the amount, formatted like asset:amount (see below). Can be repeated                |
|       -p      |               --filepath               |   FILE  |   True   | The path to write the generated offer file to                                                                                                                  |
|       -m      |                  --fee                 |   XCH   |   False  | A fee to add to the offer when it gets taken, in XCH [default: 0]                          |
|               |                 --reuse                |   None  |   False  | Set this flag to reuse an existing address for the offer [Default: generate a new address] |
|               |               --override               |   None  |   False  | Creates offer without checking for unusual values                                                                                                              |
|               |               --valid-at               | INTEGER |   False  | UNIX timestamp at which the associated transactions become valid                                                                                               |
|               |              --expires-at              | INTEGER |   False  | UNIX timestamp at which the associated transactions expire                                                                                                     |
|       -h      |                 --help                 |   None  |   False  | Show a help message and exit                                                                                                                                   |

Each `--offer` and `--request` value takes the form `asset:amount`, where `asset` is one of the following:

- A wallet ID: `1` for XCH, or the ID of a CAT wallet.
- A CAT asset ID (the TAIL hash, as a 64-character hex string).
- An NFT ID (`nft1...`). Use an amount of `1`.

Amounts are in XCH or CAT units, not mojos. `--request` may be omitted only when `--override` is set.

---

### **`take_offer`**

Functionality: Examine or take an offer.

Usage: `chia wallet take_offer [OPTIONS] PATH_OR_HEX`

Options:

| Short Command |              Long Command              |    Type   | Required | Description                                                                                                                                                   |
| :-----------: | :------------------------------------: | :-------: | :------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|      -wp      | --wallet-rpc_port |  INTEGER  |   False  | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
|       -f      |              --fingerprint             |  INTEGER  |   False  | Set the fingerprint to specify which wallet to use                                                                                                            |
|       -e      |             --examine-only             |    None   |   False  | Print the summary of the offer file but do not take it                                                                                                        |
|       -m      |                  --fee                 |    XCH    |   False  | The fee to use when pushing the completed offer, in XCH [default: 0]                      |
|               |           --push / --no-push           |    None   |   False  | Push the transaction to the network [default: push]                                       |
|               |               --valid-at               |  INTEGER  |   False  | UNIX timestamp at which the associated transactions become valid                                                                                              |
|               |              --expires-at              |  INTEGER  |   False  | UNIX timestamp at which the associated transactions expire                                                                                                    |
|               |         --reuse / --new-address        |    None   |   False  | Reuse an existing address for the change, or generate a new one                                                                                               |
|      -ma      |            --min-coin-amount           |    XCH    |   False  | Ignore coins worth less than this much XCH or CAT units                                                                                                       |
|       -l      |            --max-coin-amount           |    XCH    |   False  | Ignore coins worth more than this much XCH or CAT units                                                                                                       |
|               |             --exclude-coin             | HEXSTRING |   False  | Exclude this coin from being spent. Can be repeated                                                                                           |
|               |             --include-coin             | HEXSTRING |   False  | Include this coin in the spend. Can be repeated                                                                                               |
|               |             --primary-coin             | HEXSTRING |   False  | Use this coin as the primary coin that creates the conditions                                                                                                 |
|               |            --exclude-amount            |    XCH    |   False  | Exclude any coins with this XCH or CAT amount from being included. Can be repeated                                                            |
|               |         --transaction-file-out         |    TEXT   |   False  | A file to write relevant transactions to                                                                                                                      |
|       -h      |                 --help                 |    None   |   False  | Show a help message and exit                                                                                                                                  |

`PATH_OR_HEX` is the path to an offer file, or the offer's text. `--reuse` and `--new-address` are also accepted as `--reuse-puzhash` and `--generate-new-puzhash`. `--min-coin-amount` and `--max-coin-amount` are also accepted as `--min-amount` and `--max-amount`.

---

### **`cancel_offer`**

Functionality: Cancel an existing offer. Must be the offer's Maker.

Usage: `chia wallet cancel_offer [OPTIONS]`

Options:

| Short Command |              Long Command              |    Type   | Required | Description                                                                                                                                                                                  |
| :-----------: | :------------------------------------: | :-------: | :------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|      -wp      | --wallet-rpc_port |  INTEGER  |   False  | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml                                |
|       -f      |              --fingerprint             |  INTEGER  |   False  | Set the fingerprint to specify which wallet to use                                                                                                                                           |
|      -id      |                  --id                  | HEXSTRING |   True   | The offer ID that you wish to cancel                                                                                                                                                         |
|               |               --insecure               |    None   |   False  | Set this flag to disable making an on-chain transaction and simply mark the offer as canceled [Default: cancel on-chain] |
|       -m      |                  --fee                 |    XCH    |   False  | The fee to use when canceling the offer securely, in XCH [default: 0]                                                    |
|               |           --push / --no-push           |    None   |   False  | Push the transaction to the network [default: push]                                                                      |
|               |               --valid-at               |  INTEGER  |   False  | UNIX timestamp at which the associated transactions become valid                                                                                                                             |
|               |              --expires-at              |  INTEGER  |   False  | UNIX timestamp at which the associated transactions expire                                                                                                                                   |
|               |         --reuse / --new-address        |    None   |   False  | Reuse an existing address for the change, or generate a new one                                                                                                                              |
|      -ma      |            --min-coin-amount           |    XCH    |   False  | Ignore coins worth less than this much XCH or CAT units                                                                                                                                      |
|       -l      |            --max-coin-amount           |    XCH    |   False  | Ignore coins worth more than this much XCH or CAT units                                                                                                                                      |
|               |             --exclude-coin             | HEXSTRING |   False  | Exclude this coin from being spent. Can be repeated                                                                                                                          |
|               |             --include-coin             | HEXSTRING |   False  | Include this coin in the spend. Can be repeated                                                                                                                              |
|               |             --primary-coin             | HEXSTRING |   False  | Use this coin as the primary coin that creates the conditions                                                                                                                                |
|               |            --exclude-amount            |    XCH    |   False  | Exclude any coins with this XCH or CAT amount from being included. Can be repeated                                                                                           |
|               |         --transaction-file-out         |    TEXT   |   False  | A file to write relevant transactions to                                                                                                                                                     |
|       -h      |                 --help                 |    None   |   False  | Show a help message and exit                                                                                                                                                                 |

`--reuse` and `--new-address` are also accepted as `--reuse-puzhash` and `--generate-new-puzhash`. `--min-coin-amount` and `--max-coin-amount` are also accepted as `--min-amount` and `--max-amount`.

---

### **`get_offers`**

Functionality: Get the status of existing offers. Displays only active/pending offers by default.

Usage: `chia wallet get_offers [OPTIONS]`

Options:

| Short Command |                   Long Command                   |    Type   | Required | Description                                                                                                                                                   |
| :-----------: | :----------------------------------------------: | :-------: | :------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|      -wp      |      --wallet-rpc_port      |  INTEGER  |   False  | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
|       -f      |                   --fingerprint                  |  INTEGER  |   False  | Set the fingerprint to specify which wallet to use                                                                                                            |
|      -id      |                       --id                       | HEXSTRING |   False  | The ID of the offer that you wish to examine                                                                                                                  |
|       -p      |                    --filepath                    |    TEXT   |   False  | The path to rewrite the offer file to (must be used in conjunction with --id)                                                              |
|      -em      |                --exclude-my-offers               |    None   |   False  | Exclude your own offers from the output                                                                                                                       |
|      -et      |              --exclude-taken-offers              |    None   |   False  | Exclude offers that you've accepted from the output                                                                                                           |
|      -ic      |                --include-completed               |    None   |   False  | Include offers that have already been confirmed/canceled or failed                                                                                            |
|       -s      |                    --summaries                   |    None   |   False  | Show the assets being offered and requested for each offer                                                                                                    |
|               | --sort-by-relevance / --sort-by-confirmed-height |    None   |   False  | Sort the offers by relevance or by confirmed height [default: confirmed height]           |
|       -r      |                     --reverse                    |    None   |   False  | Reverse the order of the output                                                                                                                               |
|       -h      |                      --help                      |    None   |   False  | Show a help message and exit                                                                                                                                  |
