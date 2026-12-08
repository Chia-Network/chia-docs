---
sidebar_label: NFTs
title: NFT CLI
slug: /reference-client/cli-reference/nft-cli
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Reference

### `create`

Functionality: Create an NFT wallet

Usage: chia wallet nft create [OPTIONS]

Options:

| Short Command | Long Command      | Type    | Required | Description                                                                                              |
| :------------ | :---------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port | INTEGER | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint     | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                       |
| -di           | --did-id          | TEXT    | False    | DID Id to use                                                                                            |
| -n            | --name            | TEXT    | False    | Set the NFT wallet name                                                                                  |
| -h            | --help            | None    | False    | Show a help message and exit                                                                             |

<details>
<summary>Example 1 - Create an NFT wallet that is not linked to a DID</summary>

Create an NFT Wallet:

```bash
chia wallet nft create
```

Response:

```
Successfully created an NFT wallet with id 3 on key 4288332900
```

</details>

<details>
<summary>Example 2 - Create an NFT wallet that is linked to a DID, specifying the fingerprint and name</summary>

```bash
chia wallet nft create -f 4288332900 -di did:chia:17jvhl9z8zj6jma2uxk4mqj22p90hfpf29svlvlyalu8ksyefsvpql7f403 -n "DID-linked NFT Wallet"
```

Response:

```
Successfully created an NFT wallet with id 4 on key 4288332900
```

</details>
<details>
<summary>Show both of these NFT wallets</summary>

```bash
chia wallet show
```

Response:

```
Wallet height: 1117958
Sync status: Synced
Balances, fingerprint: 4288332900

Chia Wallet:
   -Total Balance:         0.999989999991 txch (999989999991 mojo)
   -Pending Total Balance: 0.999989999991 txch (999989999991 mojo)
   -Spendable:             0.999989999991 txch (999989999991 mojo)
   -Type:                  STANDARD_WALLET
   -Wallet ID:             1

New Name:
   -Total Balance:         1.0
   -Pending Total Balance: 1.0
   -Spendable:             1.0
   -Type:                  DECENTRALIZED_ID
   -DID ID:                did:chia:17jvhl9z8zj6jma2uxk4mqj22p90hfpf29svlvlyalu8ksyefsvpql7f403
   -Wallet ID:             2

NFT Wallet:
   -Total Balance:         0.0
   -Pending Total Balance: 0.0
   -Spendable:             0.0
   -Type:                  NFT
   -Wallet ID:             3

DID-linked NFT Wallet:
   -Total Balance:         0.0
   -Pending Total Balance: 0.0
   -Spendable:             0.0
   -Type:                  NFT
   -DID ID:                did:chia:17jvhl9z8zj6jma2uxk4mqj22p90hfpf29svlvlyalu8ksyefsvpql7f403
   -Wallet ID:             4
```

</details>

---

### `mint`

Functionality: Mint an NFT

Usage: chia wallet nft mint [OPTIONS]

Options:

| Short Command | Long Command                  | Type      | Required | Description                                                                                              |
| :------------ | :---------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port             | INTEGER   | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint                 | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --id                          | INTEGER   | True     | Id of the NFT wallet to use                                                                              |
| -u            | --uris                        | TEXT      | True     | Comma separated list of content URIs                                                                     |
| -nh           | --hash                        | TEXT      | True     | NFT content hash                                                                                         |
| -mu           | --metadata-uris               | TEXT      | False    | Comma separated list of metadata URIs                                                                    |
| -mh           | --metadata-hash               | TEXT      | False    | NFT metadata hash                                                                                        |
| -lu           | --license-uris                | TEXT      | False    | Comma separated list of license URIs                                                                     |
| -lh           | --license-hash                | TEXT      | False    | NFT license hash                                                                                         |
| -ra           | --royalty-address             | TEXT      | False    | Royalty address                                                                                          |
| -rp           | --royalty-percentage-fraction | INTEGER   | False    | NFT royalty percentage fraction in basis points. Example: 175 would represent 1.75% [default: 0]         |
| -ta           | --target-address              | TEXT      | False    | Target address                                                                                           |
| -en           | --edition-number              | INTEGER   | False    | NFT edition number [default: 1]                                                                          |
| -et           | --edition-total               | INTEGER   | False    | NFT edition total number [default: 1]                                                                    |
| -m            | --fee                         | TEXT      | False    | Set the fees per transaction, in XCH [default: 0]                                                        |
|               | --no-did-ownership            | None      | False    | Disable DID ownership support. If this flag is not set, then DID ownership is supported by default       |
|               | --push / --no-push            | BOOLEAN   | False    | Push the transaction to the network [default: push]                                                      |
|               | --transaction-file-out        | TEXT      | False    | A file to write relevant transactions to                                                                 |
|               | --valid-at                    | INTEGER   | False    | UNIX timestamp at which the associated transactions become valid                                         |
|               | --expires-at                  | INTEGER   | False    | UNIX timestamp at which the associated transactions expire                                               |
|               | --include-coin                | HEXSTRING | False    | Include this coin in the spend                                                                           |
|               | --primary-coin                | HEXSTRING | False    | Use this coin as the primary coin that creates the conditions                                            |
|               | --exclude-coin                | HEXSTRING | False    | Exclude this coin from being spent                                                                       |
|               | --exclude-amount              | XCH       | False    | Exclude any coins with this XCH or CAT amount from being included                                        |
| -ma           | --min-coin-amount             | XCH       | False    | Ignore coins worth less than this much XCH or CAT units                                                  |
| -l            | --max-coin-amount             | XCH       | False    | Ignore coins worth more than this much XCH or CAT units                                                  |
|               | --reuse / --new-address       | BOOLEAN   | False    | Reuse existing address for the change                                                                    |
| -h            | --help                        | None      | False    | Show a help message and exit                                                                             |

<details>
   <summary>Example 1 - Mint an NFT that is not associated with a DID</summary>

```bash
chia wallet nft mint -i 3 -u https://images.pexels.com/photos/11053072/pexels-photo-11053072.jpeg -nh 14836b86a48e1b2b5e857213af97534704475b4c155d34b2cb83ed4b7cba2bb0
```

Response (the spend bundle is shortened here):

```
NFT minted Successfully with spend bundle: …
```

</details>

<details>
   <summary>Example 2 - Mint an NFT that is associated with a DID. Specify all URLs and hashes, along with a royalty of 3%</summary>

```bash
chia wallet nft mint -f 2522319413 -i 2 -ra txch1r2hc8zaxmqetkwuqz99nspwa7dlhnyx6uuxlt8srrsd2n7pscwfqgjhy7h -ta txch1z456h8t2wyzhrpzz8mf844zd6jc6tf7stlwggdf57hm3f3mh6cmqf2kzv2 -u https://images.pexels.com/photos/12051365/pexels-photo-12051365.jpeg -nh fca3e8ddae9bf8dc7d4100f36d15395744650b3751420cc647fcf973243b533f -mu https://metadata_example.com -mh 868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e -lu https://license_example.com -lh 358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82 -et 1337 -en 42 -rp 300
```

Response (the spend bundle is shortened here):

```
NFT minted Successfully with spend bundle: …
```

Show the results of running Example 2:

```bash
chia wallet nft list -i 2
```

Response:

```
NFT identifier:            nft1yxvkdfgpxfyx47wqq56jww87m0ka878c9a9wyr9hqrq0f479phxqps7rtf
Launcher coin ID:          219966a50132486af9c005352738fedbedd3f8f82f4ae20cb700c0f4d7c50dcc
Launcher puzhash:          eff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9
Current NFT coin ID:       b2084a3d30780b3b02c967135bdee387aaf9e5114ffe70275c81f7f3257157e2
On-chain data/info:        ((117 "https://images.pexels.com/photos/12051365/pexels-photo-12051365.jpeg") (104 . 0xfca3e8ddae9bf8dc7d4100f36d15395744650b3751420cc647fcf973243b533f) (28021 "https://metadata_example.com") (27765 "https://license_example.com") (29550 . 42) (29556 . 1337) (28008 . 0x868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e) (27752 . 0x358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82))
Owner DID:                 None
Minter DID:                None
Royalty percentage:        None
Royalty puzhash:           None
NFT content hash:          fca3e8ddae9bf8dc7d4100f36d15395744650b3751420cc647fcf973243b533f
Metadata hash:             868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e
License hash:              358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82
NFT edition total:         1337
Current NFT number in the edition: 42
Metadata updater puzhash:  fe8a4b4e27a2e29a4d3fc7ce9d527adbcaccbab6ada3903ccf3ba9a769d2d78b
NFT minting block height:  1126632
Inner puzzle supports DID: False
NFT is pending for a transaction: False

URIs:
   https://images.pexels.com/photos/12051365/pexels-photo-12051365.jpeg

Metadata URIs:
   https://metadata_example.com

License URIs:
   https://license_example.com
```

</details>

<details>
   <summary>Example 3 - Mint a video NFT that is associated with a DID</summary>

Here we'll use a direct link to a .webp file:

```bash
chia wallet nft mint -f 3792481086 -i 5 -ra xch1u0p2yq5nez92l0rajw0699ppgu9da8hw3e8qlvphr756zf5yxn6sllagty -ta xch1yr62k5fmpj386rf0ljp3n8p9jzmxuv7axmqpmmkeuucktetummqsvqy4vw -u https://img.starstorm.io/sol3.webp -nh 186ffc3d5694c199c3d970e724d959e7ca2e13d8e7dd26e77c4bb0ddbea13dac -mu "https://pastebin.com/raw/jfuGnCMD" -mh a5b69e5875389f82f57be37ceb28972a5b7a93877982d4a62ce377a62f303159 -lu https://raw.githubusercontent.com/Chia-Network/chia-blockchain/main/LICENSE -lh 30a358857da6b49f57cfe819c1ca43bfe007f528eb784df5da5cb64577e0ffc6 -rp 300 -m 0.000615
```

Response (the spend bundle is shortened here):

```
NFT minted Successfully with spend bundle: …
```

</details>

---

### `set_did`

Functionality: Set the DID associated with an NFT

Usage: chia wallet nft set_did [OPTIONS]

Options:

| Short Command | Long Command            | Type      | Required | Description                                                                                              |
| :------------ | :---------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port       | INTEGER   | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint           | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --id                    | INTEGER   | True     | Id of the NFT wallet to use                                                                              |
| -di           | --did-id                | TEXT      | True     | DID ID to set on the NFT                                                                                 |
| -ni           | --nft-coin-id           | TEXT      | True     | Coin ID of the NFT coin to set the DID on                                                                |
| -m            | --fee                   | TEXT      | False    | Set the fees per transaction, in XCH [default: 0]                                                        |
|               | --push / --no-push      | BOOLEAN   | False    | Push the transaction to the network [default: push]                                                      |
|               | --transaction-file-out  | TEXT      | False    | A file to write relevant transactions to                                                                 |
|               | --valid-at              | INTEGER   | False    | UNIX timestamp at which the associated transactions become valid                                         |
|               | --expires-at            | INTEGER   | False    | UNIX timestamp at which the associated transactions expire                                               |
|               | --include-coin          | HEXSTRING | False    | Include this coin in the spend                                                                           |
|               | --primary-coin          | HEXSTRING | False    | Use this coin as the primary coin that creates the conditions                                            |
|               | --exclude-coin          | HEXSTRING | False    | Exclude this coin from being spent                                                                       |
|               | --exclude-amount        | XCH       | False    | Exclude any coins with this XCH or CAT amount from being included                                        |
| -ma           | --min-coin-amount       | XCH       | False    | Ignore coins worth less than this much XCH or CAT units                                                  |
| -l            | --max-coin-amount       | XCH       | False    | Ignore coins worth more than this much XCH or CAT units                                                  |
|               | --reuse / --new-address | BOOLEAN   | False    | Reuse existing address for the change                                                                    |
| -h            | --help                  | None      | False    | Show a help message and exit                                                                             |

<details>
   <summary>Example</summary>

Set the DID on an NFT in wallet `2` and include a 1-mojo fee:

```bash
chia wallet nft set_did -f 590161281 -i 2 -di did:chia:1cxw5dqug4gavvgylx88zfkmqv235ryr6j9tvyjwwuga0pa52wjvqavdyar -ni 0xf3450f0cc18e1ded3615eb2ce52bc67be8550ff03fa128f4515b49d157a3d9ad -m 0.000000000001
```

Response (one line; the puzzle reveals and solutions are shortened here):

```
Transaction to set DID on NFT has been initiated with: {'coin_spends': [{'coin': {'parent_coin_info': '0xac2e92501afd2c4e9f5ac2dd9d1b997b01fec0f3f40ac2cb3c2d7472f0f3555d', 'puzzle_hash': '0x1a2e7976000f4775ff9d81cd8f6033c9e02e252195632a2da30e3d9e12e55eef', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}, {'coin': {'parent_coin_info': '0xb9d3d05020ebbd6279923377abf33a2cf9714e153f8f283b7b39b7417d1f72ef', 'puzzle_hash': '0x38d332b735c5b1a94b239a4019b9d7b6de4e5846b1d29bc174940e2fbbec7f8f', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}, {'coin': {'parent_coin_info': '0x2fb76e4abf88c1bb6033690a9748a873383774690265cbe19eff01970c8cde1a', 'puzzle_hash': '0x9e5ee1d992073324d0b008d17c6258d7bc878296cb03c11791567fac8414e097', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}], 'aggregated_signature': '0x9925e60697330c525c9a2ba03fa923a10d49c00a37caaecfb6d298fb5ff0eb73c05278ea02f9c90a0399c24a548fbe61002c38988e8d9af0bef4b137b086beee393d547ca70de3b19cc7e698bd8bb89b21ecd0cad23437e0a736db5a6c0ef712'}
```

</details>

---

### `sign_message`

Functionality: Sign a message using a specified NFT ID. This command does not modify the blockchain.

Usage: chia wallet nft sign_message [OPTIONS]

Options:

| Short Command | Long Command      | Type    | Required | Description                                                                                              |
| :------------ | :---------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port | INTEGER | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint     | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --nft_id          | TEXT    | True     | NFT ID you want to use for signing                                                                       |
| -m            | --hex_message     | TEXT    | True     | The message you want to sign                                                                             |
| -h            | --help            | None    | False    | Show a help message and exit                                                                             |

<details>
   <summary>Example 1: Basic signing</summary>

```bash
chia wallet nft sign_message -f 590161281 -i nft12dfld077vn3ywp4vdx9ljg96k89kpr6jlqwkm7lgaf3g8jwn2l4q6eytqs -m "This is a test message."
```

Response:

```
Message: This is a test message.
Public Key: a5b35d3370745ae7634022ddd970379b4ed4acdd2d34622f1dfdf2b9923b16ac6e8b317abcf1cc8beb1e882d341e4458
Signature: 88eb8bacdc6b19614aa7744c3b3809e3c0ff76ba398fe6eebb7eaeb2fcb35452243edf85f31c92bdc17422511cc529fc16c95d62d91b58ec2b01986d6d768fe2a332edab95057b5ed2c1682d5817b2fc6694a6f1ebd3ee9040d5760c4a230c0d
Signing Mode: BLS_SIG_BLS12381G2_XMD:SHA-256_SSWU_RO_AUG:CHIP-0002_
```

</details>

<details>
   <summary>Example 2: Obtain and validate a signature</summary>

This example was created on the testnet. For applying these instructions to mainnet, the only material difference is in the prefix of the address (txch/xch).

Start by signing a message:

```bash
chia wallet nft sign_message -f 52772570 -i nft1srnr973dl9hqlswfl9wz5f2xap27ue8057yf6hw2erav2tf987vs4ql9y2 -m 'happy happy joy joy'
```

Response:

```
Message: happy happy joy joy
Public Key: a563d59587cb79ca4ecd544733955f869e9f0f41d0707bc3ada31058917566defd4a1560b528b2bd6849b7c7f29de308
Signature: 8b7b6fa8cd7689313df0900a726309f40100020f9a1e6ffdf8c0fd043057c383dbbec76cb091b5943330c215831225570be2bf966a148a334e17d8fc888f36a7a08e71faf4ffb3418a0b18a965fbed4208fa83da02071c7c192a80c8ceb8f2b6
Signing Mode: BLS_SIG_BLS12381G2_XMD:SHA-256_SSWU_RO_AUG:CHIP-0002_
```

Next, let's say you want to verify whether the above signature came from a specific NFT. Start by obtaining the NFT's information:

```bash
chia rpc wallet nft_get_info '{"coin_id":"nft1srnr973dl9hqlswfl9wz5f2xap27ue8057yf6hw2erav2tf987vs4ql9y2"}'
```

Note the `p2_address` in the response:

```bash
{
    "nft_info": {
        "chain_info": "((117 \"https://bafybeibhw4np3amsybmddqohgkkxgcbsl3x7lc2pagckc6u422zhz6liai.ipfs.nftstorage.link/8.png\") (104 . 0x57bab753284cad6800460fddfca94f916a0d98a8b5329318075472a31fa22a74) (28021 \"https://bafybeibhw4np3amsybmddqohgkkxgcbsl3x7lc2pagckc6u422zhz6liai.ipfs.nftstorage.link/8.json\") (27765) (29550 . 1) (29556 . 1) (28008 . 0xf1ae0cd509485cfe8f273163ba6dfdd4a7465de3cd2cc912265c420f3768338a))",
        "data_hash": "0x57bab753284cad6800460fddfca94f916a0d98a8b5329318075472a31fa22a74",
        "data_uris": [
            "https://bafybeibhw4np3amsybmddqohgkkxgcbsl3x7lc2pagckc6u422zhz6liai.ipfs.nftstorage.link/8.png"
        ],
        "edition_number": 1,
        "edition_total": 1,
        "launcher_id": "0x80e632fa2df96e0fc1c9f95c2a2546e855ee64efa7889d5dcac8fac52d253f99",
        "launcher_puzhash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9",
        "license_hash": "0x",
        "license_uris": [],
        "metadata_hash": "0xf1ae0cd509485cfe8f273163ba6dfdd4a7465de3cd2cc912265c420f3768338a",
        "metadata_uris": [
                 "https://bafybeibhw4np3amsybmddqohgkkxgcbsl3x7lc2pagckc6u422zhz6liai.ipfs.nftstorage.link/8.json"
        ],
        "mint_height": 2130045,
        "minter_did": null,
        "nft_coin_id": "0x6cd6c98916e8fcb6ad8c0fcf28cd2ed8b65c8163f7072bf491366a99f26770ce",
        "off_chain_metadata": null,
        "owner_did": null,
        "p2_address": "0x56eaa066a0d202ffa30cf6a9ecc6d13002c32cc16d9507ef83ae9b8972a9700a",
        "pending_transaction": false,
        "royalty_percentage": null,
        "royalty_puzzle_hash": null,
        "supports_did": false,
        "updater_puzhash": "0xfe8a4b4e27a2e29a4d3fc7ce9d527adbcaccbab6ada3903ccf3ba9a769d2d78b"
    },
    "success": true
}
```

Next, convert the `p2_address` to an address. Spacescan.io has a [tool](https://www.spacescan.io/tools/puzzlehashconverter) that will perform this conversion.
It is also possible to do this conversion from the command line with the [chia-dev-tools repo](https://github.com/Chia-Network/chia-dev-tools), as shown here:

```bash
cdv encode --prefix txch 0x56eaa066a0d202ffa30cf6a9ecc6d13002c32cc16d9507ef83ae9b8972a9700a
```

Note that the `--prefix` flag is only needed if you are not running on mainnet. In this case, the resulting address begins with `txch`:

```bash
txch12m42qe4q6gp0lgcv7657e3k3xqpvxtxpdk2s0mur46dcju4fwq9qx5g0vx
```

Finally, call the `verify_signature` wallet RPC and pass in the address you just obtained:

```
chia rpc wallet verify_signature '{
  "pubkey": "a563d59587cb79ca4ecd544733955f869e9f0f41d0707bc3ada31058917566defd4a1560b528b2bd6849b7c7f29de308",
  "signature": "8b7b6fa8cd7689313df0900a726309f40100020f9a1e6ffdf8c0fd043057c383dbbec76cb091b5943330c215831225570be2bf966a148a334e17d8fc888f36a7a08e71faf4ffb3418a0b18a965fbed4208fa83da02071c7c192a80c8ceb8f2b6",
  "signing_mode": "BLS_SIG_BLS12381G2_XMD:SHA-256_SSWU_RO_AUG:CHIP-0002_",
  "message": "happy happy joy joy",
  "address": "txch12m42qe4q6gp0lgcv7657e3k3xqpvxtxpdk2s0mur46dcju4fwq9qx5g0vx"
}'
```

The result shows that the signature is valid:

```
{
    "isValid": true,
    "success": true
}
```

</details>

---

### `list`

Functionality: List the current NFTs

Usage: chia wallet nft list [OPTIONS]

Options:

| Short Command | Long Command      | Type    | Required | Description                                                                                              |
| :------------ | :---------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port | INTEGER | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint     | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --id              | INTEGER | True     | Id of the NFT wallet to use                                                                              |
|               | --num             | INTEGER | False    | Number of NFTs to return                                                                                 |
|               | --start-index     | INTEGER | False    | Which starting index to start listing NFTs from                                                          |
| -h            | --help            | None    | False    | Show a help message and exit                                                                             |

<details>
   <summary>Example 1 - Show NFTs from a wallet that is not associated with a DID</summary>

```bash
chia wallet nft list -i 2
```

Response:

```
NFT identifier:            nft1yxvkdfgpxfyx47wqq56jww87m0ka878c9a9wyr9hqrq0f479phxqps7rtf
Launcher coin ID:          219966a50132486af9c005352738fedbedd3f8f82f4ae20cb700c0f4d7c50dcc
Launcher puzhash:          eff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9
Current NFT coin ID:       b2084a3d30780b3b02c967135bdee387aaf9e5114ffe70275c81f7f3257157e2
On-chain data/info:        ((117 "https://images.pexels.com/photos/12051365/pexels-photo-12051365.jpeg") (104 . 0xfca3e8ddae9bf8dc7d4100f36d15395744650b3751420cc647fcf973243b533f) (28021 "https://metadata_example.com") (27765 "https://license_example.com") (29550 . 42) (29556 . 1337) (28008 . 0x868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e) (27752 . 0x358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82))
Owner DID:                 None
Minter DID:                None
Royalty percentage:        None
Royalty puzhash:           None
NFT content hash:          fca3e8ddae9bf8dc7d4100f36d15395744650b3751420cc647fcf973243b533f
Metadata hash:             868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e
License hash:              358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82
NFT edition total:         1337
Current NFT number in the edition: 42
Metadata updater puzhash:  fe8a4b4e27a2e29a4d3fc7ce9d527adbcaccbab6ada3903ccf3ba9a769d2d78b
NFT minting block height:  1126632
Inner puzzle supports DID: False
NFT is pending for a transaction: False

URIs:
   https://images.pexels.com/photos/12051365/pexels-photo-12051365.jpeg

Metadata URIs:
   https://metadata_example.com

License URIs:
   https://license_example.com
```

</details>

<details>
   <summary>Example 2 - Show NFTs from a wallet that is associated with a DID</summary>

```bash
chia wallet nft list -i 4
```

Response:

```
NFT identifier:            nft1s5hlcv0q3edg5vf33dkzrg0z35dnhch5tszntcma0zc7mcrpqurqlhwceh
Launcher coin ID:          852ffc31e08e5a8a31318b6c21a1e28d1b3be2f45c0535e37d78b1ede0610706
Launcher puzhash:          eff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9
Current NFT coin ID:       48e92b64a0a5b7f4c7b6d9df1d1766901785ef26970113eb01c64f3444c5c56d
On-chain data/info:        ((117 "https://images.pexels.com/photos/11053072/pexels-photo-11053072.jpeg") (104 . 0x14836b86a48e1b2b5e857213af97534704475b4c155d34b2cb83ed4b7cba2bb0) (28021 "https://metadata_example.com") (27765 "https://license_example.com") (29550 . 42) (29556 . 1337) (28008 . 0x868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e) (27752 . 0x358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82))
Owner DID:                 did:chia:16kgxghw80cjlytl7x7zxuuux32v308fnmcgkfrh652rtcdqexm4q7gsarr
Minter DID:                did:chia:16kgxghw80cjlytl7x7zxuuux32v308fnmcgkfrh652rtcdqexm4q7gsarr
Royalty percentage:        300
Royalty puzhash:           1aaf838ba6d832bb3b80114b3805ddf37f7990dae70df59e031c1aa9f830c392
NFT content hash:          14836b86a48e1b2b5e857213af97534704475b4c155d34b2cb83ed4b7cba2bb0
Metadata hash:             868463c2ae6f8a9585156c9ad9f4b9b01eeacc56fec82aa629c97135ff21823e
License hash:              358d4eb4aedefbec22824036299eff24216d213a95c8f986f862f0a89a250a82
NFT edition total:         1337
Current NFT number in the edition: 42
Metadata updater puzhash:  fe8a4b4e27a2e29a4d3fc7ce9d527adbcaccbab6ada3903ccf3ba9a769d2d78b
NFT minting block height:  1126708
Inner puzzle supports DID: True
NFT is pending for a transaction: False

URIs:
   https://images.pexels.com/photos/11053072/pexels-photo-11053072.jpeg

Metadata URIs:
   https://metadata_example.com

License URIs:
   https://license_example.com
```

</details>

---

### `get_info`

Functionality: Get info about an NFT

Usage: chia wallet nft get_info [OPTIONS]

Options:

| Short Command | Long Command      | Type    | Required | Description                                                                                              |
| :------------ | :---------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port | INTEGER | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint     | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                       |
| -ni           | --nft-coin-id     | TEXT    | True     | Id of the NFT coin for which to show info                                                                |
| -h            | --help            | None    | False    | Show a help message and exit                                                                             |

<details>
   <summary>Example</summary>

Get coin info by NFT Coin ID:

```bash
chia wallet nft get_info -ni 1338537ad709b6b99430216519780dbee187a3057ce1130ef750d28ccb97e14a
```

Response:

```
NFT identifier:            nft1hf22udrkfvpykwm6fu826e0xdeflha2d99tr7zdnvzuh36leahcsu7h2c3
Launcher coin ID:          ba54ae34764b024b3b7a4f0ead65e66e53fbf54d29563f09b360b978ebf9edf1
Launcher puzhash:          eff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9
Current NFT coin ID:       1338537ad709b6b99430216519780dbee187a3057ce1130ef750d28ccb97e14a
On-chain data/info:        ((117 "https://images.pexels.com/photos/11053072/pexels-photo-11053072.jpeg") (104 . 0x14836b86a48e1b2b5e857213af97534704475b4c155d34b2cb83ed4b7cba2bb0) (28021) (27765) (29550 . 1) (29556 . 1))
Owner DID:                 None
Minter DID:                None
Royalty percentage:        None
Royalty puzhash:           None
NFT content hash:          14836b86a48e1b2b5e857213af97534704475b4c155d34b2cb83ed4b7cba2bb0
Metadata hash:
License hash:
NFT edition total:         1
Current NFT number in the edition: 1
Metadata updater puzhash:  fe8a4b4e27a2e29a4d3fc7ce9d527adbcaccbab6ada3903ccf3ba9a769d2d78b
NFT minting block height:  1127233
Inner puzzle supports DID: False
NFT is pending for a transaction: False

URIs:
   https://images.pexels.com/photos/11053072/pexels-photo-11053072.jpeg

Metadata URIs:

License URIs:
```

</details>

---

### `transfer`

Functionality: Transfer an NFT

Usage: chia wallet nft transfer [OPTIONS]

Options:

| Short Command | Long Command            | Type      | Required | Description                                                                                              |
| :------------ | :---------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port       | INTEGER   | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint           | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --id                    | INTEGER   | True     | Id of the NFT wallet to use                                                                              |
| -ni           | --nft-coin-id           | TEXT      | True     | Id of the NFT coin to transfer                                                                           |
| -ta           | --target-address        | TEXT      | True     | Target recipient wallet address                                                                          |
| -m            | --fee                   | TEXT      | False    | Set the fees per transaction, in XCH. [default: 0]                                                       |
|               | --push / --no-push      | BOOLEAN   | False    | Push the transaction to the network [default: push]                                                      |
|               | --transaction-file-out  | TEXT      | False    | A file to write relevant transactions to                                                                 |
|               | --valid-at              | INTEGER   | False    | UNIX timestamp at which the associated transactions become valid                                         |
|               | --expires-at            | INTEGER   | False    | UNIX timestamp at which the associated transactions expire                                               |
|               | --include-coin          | HEXSTRING | False    | Include this coin in the spend                                                                           |
|               | --primary-coin          | HEXSTRING | False    | Use this coin as the primary coin that creates the conditions                                            |
|               | --exclude-coin          | HEXSTRING | False    | Exclude this coin from being spent                                                                       |
|               | --exclude-amount        | XCH       | False    | Exclude any coins with this XCH or CAT amount from being included                                        |
| -ma           | --min-coin-amount       | XCH       | False    | Ignore coins worth less than this much XCH or CAT units                                                  |
| -l            | --max-coin-amount       | XCH       | False    | Ignore coins worth more than this much XCH or CAT units                                                  |
|               | --reuse / --new-address | BOOLEAN   | False    | Reuse existing address for the change                                                                    |
| -h            | --help                  | None      | False    | Show a help message and exit                                                                             |

<details>
<summary>Example 1 - Send an NFT from a wallet not associated with a DID</summary>

This recipient in this example will be a common burn address (an address for which nobody has the private key):

```bash
chia wallet nft transfer -i 2 -ni 889b12b6d4585bb63f51cf9b4e6ac138c2042330c0f3d386d40be6a4a42b9a4a -ta txch1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqm6ksh7qddh
```

Response (the spend bundle is printed on one line; the puzzle reveal and solution are shortened here):

```
NFT transferred successfully
spend bundle: {'coin_spends': [{'coin': {'parent_coin_info': '0x0520b0fb4e64341a1eac44ef5f3e7da59650e5d525dce445d3e081783998ce98', 'puzzle_hash': '0x1c6cbebe36eb2bf3c90e819feeea0c35ad6ead5b10773e10a87821f50acf9ba1', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}], 'aggregated_signature': '0x86f5ca73687ac07518d933f8994b7e6dd73c0359b5266aab7fa744931082bd1220421a65c32900f0a20c66febfb599ba025b45119f5f3312b7abfcb2ae12dfd634b8ad206e227a877782d6c89ed25e7e543af07d31b49650214084add93960f3'}
```

</details>

<details>
<summary>Example 2 - Send an NFT from a wallet associated with a DID</summary>

This recipient in this example will be a common burn address (an address for which nobody has the private key):

```bash
chia wallet nft transfer -i 3 -ni 8daa6ce105509c65a7e72e74ed5fa7c46dfbd96987727c85a9808fcf7d4d98a0 -ta txch1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqm6ksh7qddh
```

Response (the spend bundle is printed on one line; the puzzle reveal and solution are shortened here):

```
NFT transferred successfully
spend bundle: {'coin_spends': [{'coin': {'parent_coin_info': '0x6064cdebf09a8ef51666fbbac40f6ab64321bd473b0098965d8f0486b98bdc6b', 'puzzle_hash': '0xd56eb24bccec23d6d91cb2adb292f824c770543a242dc6be8f02e18a3e151a80', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}], 'aggregated_signature': '0xa91bb34bccb51344e09a0a8ced2ef205f95e59ddd1118d54b30b2c9bd36673061ec71fef4b5018fc5538a0b1798f168e065283929f355272ee8443f8553e68d9545f260629e374ea84603fae52d98140703b5480888e0b67101df3934765dac7'}
```

</details>

---

### `add_uri`

Functionality: Add a data URI to an NFT

Usage: chia wallet nft add_uri [OPTIONS]

Options:

| Short Command | Long Command            | Type      | Required        | Description                                                                                              |
| :------------ | :---------------------- | :-------- | :-------------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port       | INTEGER   | False           | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint           | INTEGER   | False           | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --id                    | INTEGER   | True            | Id of the NFT wallet to use                                                                              |
| -ni           | --nft-coin-id           | TEXT      | True            | Id of the NFT coin to update                                                                             |
| -u            | --uri                   | TEXT      | True (see INFO) | Data URI to add to the NFT                                                                               |
| -mu           | --metadata-uri          | TEXT      | True (see INFO) | Metadata URI to add to the NFT                                                                           |
| -lu           | --license-uri           | TEXT      | True (see INFO) | License URI to add to the NFT                                                                            |
| -m            | --fee                   | TEXT      | False           | Set the fees per transaction, in XCH. [default: 0]                                                       |
|               | --push / --no-push      | BOOLEAN   | False           | Push the transaction to the network [default: push]                                                      |
|               | --transaction-file-out  | TEXT      | False           | A file to write relevant transactions to                                                                 |
|               | --valid-at              | INTEGER   | False           | UNIX timestamp at which the associated transactions become valid                                         |
|               | --expires-at            | INTEGER   | False           | UNIX timestamp at which the associated transactions expire                                               |
|               | --include-coin          | HEXSTRING | False           | Include this coin in the spend                                                                           |
|               | --primary-coin          | HEXSTRING | False           | Use this coin as the primary coin that creates the conditions                                            |
|               | --exclude-coin          | HEXSTRING | False           | Exclude this coin from being spent                                                                       |
|               | --exclude-amount        | XCH       | False           | Exclude any coins with this XCH or CAT amount from being included                                        |
| -ma           | --min-coin-amount       | XCH       | False           | Ignore coins worth less than this much XCH or CAT units                                                  |
| -l            | --max-coin-amount       | XCH       | False           | Ignore coins worth more than this much XCH or CAT units                                                  |
|               | --reuse / --new-address | BOOLEAN   | False           | Reuse existing address for the change                                                                    |
| -h            | --help                  | None      | False           | Show a help message and exit                                                                             |

<details>
<summary>Example</summary>

Add a URI to an NFT by NFT coin ID:

```bash
chia wallet nft add_uri -i 3 -ni 254e54c6c8f2ecec8f4f5ec8291dab47b4042b350b6f1e1852212d194fc61537 -u https://sample.uri
```

Response (one line; the puzzle reveal and solution are shortened here):

```
URI added successfully with spend bundle: {'coin_spends': [{'coin': {'parent_coin_info': '0xf08bc1510b7f293724692f546e1437c5b81bf81048ffa4980218919f260d1df8', 'puzzle_hash': '0x62b893778a69b217e4392a490c169fa1099d9710e2c273015de98f3e4be5d198', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}], 'aggregated_signature': '0xb605edf55dd94da2a22c9eafc1e18ba07740d4e2f36712a15cb17cf425f22dce38a02be75f263bf8227aca3e0649a5731650c068e58dd59571825e5310cc682894284381f6751420cd783dafc7ee044319ea14c1f0a6b3f3f6fabc2bc33d72d4'}
```

Get new NFT info by Wallet ID:

```bash
chia wallet nft list -i 3
```

Response:

```
NFT identifier:            nft14tdr9adtnraplgq8u7fm7aa75gvzetru8dcq4ea9rac3xdfk4kzsm47vr5
Launcher coin ID:          aada32f5ab98fa1fa007e793bf77bea2182cac7c3b700ae7a51f71133536ad85
Launcher puzhash:          eff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9
Current NFT coin ID:       02de32c2c18c5a1049cfd5192021a9a8b08388e1ecd9e915468724fe91e4669b
On-chain data/info:        ((117 "https://sample.uri" "https://images.pexels.com/photos/12051365/pexels-photo-12051365.jpeg") (104 . 0xfca3e8ddae9bf8dc7d4100f36d15395744650b3751420cc647fcf973243b533f) (28021) (28008 . 0x00) (27765) (27752 . 0x00) (29550 . 42) (29556 . 1337))
```

</details>

---

### `set_did`

Functionality: Set a DID on an NFT

Usage: chia wallet nft set_did [OPTIONS]

Options:

| Short Command | Long Command            | Type      | Required | Description                                                                                              |
| :------------ | :---------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------- |
| -wp           | --wallet-rpc-port       | INTEGER   | False    | Set the port where the Wallet is hosting the RPC interface. See the rpc_port under wallet in config.yaml |
| -f            | --fingerprint           | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                       |
| -i            | --id                    | INTEGER   | True     | Id of the NFT wallet to use                                                                              |
| -di           | --did-id                | TEXT      | True     | DID Id to set on the NFT                                                                                 |
| -ni           | --nft-coin-id           | TEXT      | True     | Id of the NFT coin on which to set the DID                                                               |
| -m            | --fee                   | TEXT      | False    | Set the fees per transaction, in XCH. [default: 0]                                                       |
|               | --push / --no-push      | BOOLEAN   | False    | Push the transaction to the network [default: push]                                                      |
|               | --transaction-file-out  | TEXT      | False    | A file to write relevant transactions to                                                                 |
|               | --valid-at              | INTEGER   | False    | UNIX timestamp at which the associated transactions become valid                                         |
|               | --expires-at            | INTEGER   | False    | UNIX timestamp at which the associated transactions expire                                               |
|               | --include-coin          | HEXSTRING | False    | Include this coin in the spend                                                                           |
|               | --primary-coin          | HEXSTRING | False    | Use this coin as the primary coin that creates the conditions                                            |
|               | --exclude-coin          | HEXSTRING | False    | Exclude this coin from being spent                                                                       |
|               | --exclude-amount        | XCH       | False    | Exclude any coins with this XCH or CAT amount from being included                                        |
| -ma           | --min-coin-amount       | XCH       | False    | Ignore coins worth less than this much XCH or CAT units                                                  |
| -l            | --max-coin-amount       | XCH       | False    | Ignore coins worth more than this much XCH or CAT units                                                  |
|               | --reuse / --new-address | BOOLEAN   | False    | Reuse existing address for the change                                                                    |
| -h            | --help                  | None      | False    | Show a help message and exit                                                                             |

<details>
<summary>Example</summary>

```bash
chia wallet nft set_did -i 2 -di did:chia:16kgxghw80cjlytl7x7zxuuux32v308fnmcgkfrh652rtcdqexm4q7gsarr -ni 6052a11829c20e9fb9c8fd66b38565e1fcfdedae3d3b410dfb6caef363fb22d8
```

Response (one line; the puzzle reveals and solutions are shortened here):

```
Transaction to set DID on NFT has been initiated with: {'coin_spends': [{'coin': {'parent_coin_info': '0xf3c16450c3bda3f913ebcb9ad8291e8bd658d3c0e166d745203106e1149df51b', 'puzzle_hash': '0xccd5da42dd88885494d6a8fa7863310565eec33961d7425554bfeaa23d16a563', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}, {'coin': {'parent_coin_info': '0xdaefa89b6346915a8925a3c825201d21ea2b5f655766fbc9b244d5cdf0b6d3e4', 'puzzle_hash': '0xe28652b116337599961cb6d138091bbced075a0cee2b8307360ec98c62f7e2d8', 'amount': 1}, 'puzzle_reveal': '0x…', 'solution': '0x…'}], 'aggregated_signature': '0x85b31b9cab5f943e8aee056869abe5b83cf6f4ba82abf0818eb235f29776c1413980e97944dd305c11bd936b1412324e19cc5a7dbff3be62f1ed0b8fe6b7dffec019036882cc09988c76ca978164767f31af5e95f4ea919f5c7c9ec8d1fc21cc'}
```

</details>

---
