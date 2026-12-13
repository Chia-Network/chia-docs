---
sidebar_label: DataLayer
title: DataLayer CLI
slug: /reference-client/cli-reference/datalayer-cli
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

This page includes a comprehensive list of Chia's Command Line Interface commands for interacting with the DataLayer.

We also have documented the [RPC API](/reference-client/rpc-reference/datalayer-rpc) for interacting with the DataLayer.

Chia **strongly recommends** using DataLayer with a **trusted full node fully synced** to chain tip for production and security-sensitive workloads. To reach a synced state faster than syncing from genesis, use an official [database checkpoint](https://www.chia.net/farm/downloads/#database-checkpoint) and follow [Using the Official Database Snapshot Torrent](/reference-client/troubleshooting/node-syncing#using-the-official-database-snapshot-torrent). If the full node cannot run on the same machine as DataLayer, point this client at a synced full node **you own and operate** elsewhere and configure [trusted peers](/chia-blockchain/resources/faq#what-are-trusted-peers-and-how-do-i-add-them); **only** add nodes you control, never mark community or third-party hosts as trusted.

The relevant DataLayer commands can be found by running `chia data`:

```bash
(venv) $ chia data -h
```

Commands that modify the blockchain include an optional fee. Set it with the `-m` / `--fee` parameter, in XCH, as several of the examples in this document show. If the fee option is not specified, no fee is used (the default is `0`). A command's `-h` output lists `--fee` as `[default: 0; required]`, but the default satisfies it, so you can leave it out. DataLayer does not read a fee from `config.yaml`.

For commands that change the state of the DataLayer singleton (ie all on-chain commands), you will need to wait for confirmation before running another command. If you run a command before the previous transaction has been confirmed, you will receive this error: `Request failed: {'error': 'Already have a pending root waiting for confirmation.', 'success': False}`

The commands in this document will work with or without the `=` symbol. Additionally, hashes may or may not be prefixed with `0x`.

Every command that returns a result prints it as JSON (two-space indent, keys sorted alphabetically); `wallet_log_in` prints nothing. Commands whose RPC returns no data print `{"success": true}`.

---

## Reference

### `add_mirror`

Functionality: Add a new mirror from a local or remote data store. Triggers a Chia transaction

Usage: `chia data add_mirror [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                                                                            |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -store        | --id            | HEXSTRING | True     | The hexadecimal ID of the store to mirror                                                                                                                                                                                              |
| -a            | --amount        | INTEGER   | False    | The amount (in mojos) to spend to create the mirror. In theory, mirrors with a higher `amount` will be prioritized [default: 0] |
| -u            | --url           | TEXT      | False    | A URL where the mirror will reside. Can be repeated to add multiple URLs in the same command                                                                                                                           |
| -m            | --fee           | XCH       | False    | Set the fees for the transaction, in XCH [default: 0]                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml                                                  |
| -f            | --fingerprint   | INTEGER   | False    | Fingerprint of the wallet to use                                                                                                                                                                                                       |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                                                                           |

<details><summary>Example</summary>

Create one mirror with multiple URLs:

````mdx-code-block
```bash
chia data add_mirror -store 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f -a 1000 -u http://www.example.com:8575 -u http://www.example2.com:8575
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

</details>

---

### `add_missing_files`

Functionality: Use the database to restore all files for one or more local data stores

Usage: `chia data add_missing_files [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -i            | --ids           | TEXT    | False    | The hexadecimal store id(s) to reconstruct. Can be repeated. If not specified, all stores will be reconstructed                    |
| -o            | --overwrite     | None    | False    | If set, will overwrite files that already exist (default: not set)                                                                                 |
| -n            | --no-overwrite  | None    | False    | If set, will not overwrite files that already exist (default: set)                                                                                 |
| -d            | --directory     | TEXT    | False    | If specified, use a non-default directory to write the files (default: `~/.chia/mainnet/data_layer/db/server_files_location_<network>`)            |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER | False    | Fingerprint of the wallet to use                                                                                                                                                      |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

For this example, there is one local store:

````mdx-code-block
```bash
ls ~/.chia/mainnet/data_layer/db/server_files_location_testnet/
```
````

Response:

````mdx-code-block
```text
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-0000000000000000000000000000000000000000000000000000000000000000-delta-2-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-0000000000000000000000000000000000000000000000000000000000000000-full-2-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-b5420e65846ded936d1e4855c066247fc461a3b281cd9e0e69f3cfa4df529ba2-delta-3-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-b5420e65846ded936d1e4855c066247fc461a3b281cd9e0e69f3cfa4df529ba2-full-3-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-d6d6b4d6bbd77aaa5927c8a21a1451b35f4860a7f9a58e51dae04037da9c08e8-delta-4-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-d6d6b4d6bbd77aaa5927c8a21a1451b35f4860a7f9a58e51dae04037da9c08e8-full-4-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-e488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb-delta-1-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-e488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb-full-1-v1.0.dat
```
````

Intentionally move the files and create an empty folder. This will simulate file corruption:

````mdx-code-block
```bash
mv ~/.chia/mainnet/data_layer/db/server_files_location_testnet ~/.chia/mainnet/data_layer/db/server_files_location_testnet_bak
mkdir ~/.chia/mainnet/data_layer/db/server_files_location_testnet/
```
````

Next, restore the files:

````mdx-code-block
```bash
chia data add_missing_files
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

Finally, verify that the files have been restored:

````mdx-code-block
```bash
ls ~/.chia/mainnet/data_layer/db/server_files_location_testnet/
```
````

Response:

````mdx-code-block
```text
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-0000000000000000000000000000000000000000000000000000000000000000-delta-2-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-0000000000000000000000000000000000000000000000000000000000000000-full-2-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-b5420e65846ded936d1e4855c066247fc461a3b281cd9e0e69f3cfa4df529ba2-delta-3-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-b5420e65846ded936d1e4855c066247fc461a3b281cd9e0e69f3cfa4df529ba2-full-3-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-d6d6b4d6bbd77aaa5927c8a21a1451b35f4860a7f9a58e51dae04037da9c08e8-delta-4-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-d6d6b4d6bbd77aaa5927c8a21a1451b35f4860a7f9a58e51dae04037da9c08e8-full-4-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-e488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb-delta-1-v1.0.dat
1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f-e488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb-full-1-v1.0.dat
```
````

</details>

---

### `clear_pending_roots`

Functionality: Clear pending roots that will not be published, associated data may not be recoverable

Usage: `chia data clear_pending_roots [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The ID of the store from which to clear the pending roots                                                                                                                             |
|               | --yes           | None      | False    | Set to confirm the action without prompting [Default: not set / prompt to confirm]                                |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

To clear all pending roots, you need to enter the store ID. An example of this which also disables prompting: An example of this which also disables prompting:

````mdx-code-block
```bash
chia data clear_pending_roots -store 2772c8108e19f9fa98ff7bc7d4bafd821319bc90af6b610d086b85f4c21fa816 --yes
```
````

Response:

````mdx-code-block
```json
{
  "root": {
    "generation": 1,
    "node_hash": "e488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb",
    "status": 1,
    "tree_id": "2772c8108e19f9fa98ff7bc7d4bafd821319bc90af6b610d086b85f4c21fa816"
  },
  "success": true
}
```
````

</details>

---

### `create_data_store`

Functionality: Create a data store. Triggers a Chia transaction

Usage: `chia data create_data_store [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -m            | --fee           | XCH     | False    | Set the fees for the transaction, in XCH [default: 0]                                                             |
|               | --verbose       | None    | False    | Set to enable verbose output (adds the `txs` transaction records to the response)                                                                                  |
| -f            | --fingerprint   | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

Create a new data store:

````mdx-code-block
```bash
chia data create_data_store -m 0.00001
```
````

Response:

````mdx-code-block
```json
{
  "id": "1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f",
  "success": true
}
```
````

Create a data store with verbose output, which adds the `txs` transaction records that created the store:

````mdx-code-block
```bash
chia data create_data_store -m 0.000000001 --verbose
```
````

Response:

````mdx-code-block
```json
{
  "id": "31264f736a07683097a4b1bbedfa3b4d12631af1595b3905907a441bafb79c61",
  "success": true,
  "txs": [
    {
      "additions": [
        {
          "amount": 1,
          "parent_coin_info": "0x7a97a37cac145bd13b4da93c496dc32e83a526918727e0f6a1c305af996726e9",
          "puzzle_hash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9"
        },
        {
          "amount": 10983998895994,
          "parent_coin_info": "0x7a97a37cac145bd13b4da93c496dc32e83a526918727e0f6a1c305af996726e9",
          "puzzle_hash": "0xdc2d295cce761abd4123d03e7135c670d6c0ad39ec4e66503cec336439e8a2fb"
        },
        {
          "amount": 1,
          "parent_coin_info": "0x31264f736a07683097a4b1bbedfa3b4d12631af1595b3905907a441bafb79c61",
          "puzzle_hash": "0xba017f832d945b23f7b0a3dc4850a3bb9aff6e92cd2a333a7987b60ced1dab0a"
        }
      ],
      "amount": 1,
      "confirmed": false,
      "confirmed_at_height": 0,
      "created_at_time": 1660784389,
      "fee_amount": 1000,
      "memos": {},
      "name": "0x76d1e179a15f097c116e75c73486c3d47f7ebbb4791b5216a2828807f4ad9a5f",
      "removals": [
        {
          "amount": 10983998896995,
          "parent_coin_info": "0x110a907b5676553746e75623dd32ad231c080e9dabe50a99bc43beebaaa13531",
          "puzzle_hash": "0x3f5ea6f0f46c1d76fbc72e4116895536f7b7b167f9d9e5a38d708ad3e3fd434a"
        },
        {
          "amount": 1,
          "parent_coin_info": "0x7a97a37cac145bd13b4da93c496dc32e83a526918727e0f6a1c305af996726e9",
          "puzzle_hash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9"
        }
      ],
      "sent": 10,
      "sent_to": [],
      "spend_bundle": {
        "aggregated_signature": "0xb600c2cd9ddafb6655e14fe99b293a742746ba82ef3f05b8bb3a375af0d3824011a1909348a16745e19f826aceb2534e08c0d939f01eb92f9bfac5eb8cf0c97bad353d5e0fa89f95f329c45c5797d59fe4b1a8ce23fa6a64bd2ac385170fedd5",
        "coin_spends": [
          {
            "coin": {
              "amount": 10983998896995,
              "parent_coin_info": "0x110a907b5676553746e75623dd32ad231c080e9dabe50a99bc43beebaaa13531",
              "puzzle_hash": "0x3f5ea6f0f46c1d76fbc72e4116895536f7b7b167f9d9e5a38d708ad3e3fd434a"
            },
            "puzzle_reveal": "0xff02ffff01ff02ffff01ff02ffff03ff0bffff01ff02ffff03ffff09ff05ffff1dff0bffff1effff0bff0bffff02ff06ffff04ff02ffff04ff17ff8080808080808080ffff01ff02ff17ff2f80ffff01ff088080ff0180ffff01ff04ffff04ff04ffff04ff05ffff04ffff02ff06ffff04ff02ffff04ff17ff80808080ff80808080ffff02ff17ff2f808080ff0180ffff04ffff01ff32ff02ffff03ffff07ff0580ffff01ff0bffff0102ffff02ff06ffff04ff02ffff04ff09ff80808080ffff02ff06ffff04ff02ffff04ff0dff8080808080ffff01ff0bffff0101ff058080ff0180ff018080ffff04ffff01b0a50a6518ead71676147c2ee69111eaf7ad247fc624f4ae8e7c2a7fdfd28c8a31560183506bfa9c657af220e0caacc378ff018080",
            "solution": "0xff80ffff01ffff33ffa0eff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9ff0180ffff33ffa0dc2d295cce761abd4123d03e7135c670d6c0ad39ec4e66503cec336439e8a2fbff8609fd695a377a80ffff34ff8203e880ffff3cffa0b7fe85c45d675c4798e49b89c334dc345acdecb7955467e849c367b47495700e80ffff3dffa0cb7418c46c146ecf8515b5ec562c8d6884c6ff5a28daecfdb4a37301b3b92bb38080ff8080"
          },
          {
            "coin": {
              "amount": 1,
              "parent_coin_info": "0x7a97a37cac145bd13b4da93c496dc32e83a526918727e0f6a1c305af996726e9",
              "puzzle_hash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9"
            },
            "puzzle_reveal": "0xff02ffff01ff04ffff04ff04ffff04ff05ffff04ff0bff80808080ffff04ffff04ff0affff04ffff02ff0effff04ff02ffff04ffff04ff05ffff04ff0bffff04ff17ff80808080ff80808080ff808080ff808080ffff04ffff01ff33ff3cff02ffff03ffff07ff0580ffff01ff0bffff0102ffff02ff0effff04ff02ffff04ff09ff80808080ffff02ff0effff04ff02ffff04ff0dff8080808080ffff01ff0bffff0101ff058080ff0180ff018080",
            "solution": "0xffa0ba017f832d945b23f7b0a3dc4850a3bb9aff6e92cd2a333a7987b60ced1dab0aff01ffffa00000000000000000000000000000000000000000000000000000000000000000ffa0a5927d1773b24c508abb547f7fb803c57841dc2ef85c3074707355830ddb1f7e8080"
          }
        ]
      },
      "to_address": "xch1qgpqyqszqgpqyqszqgpqyqszqgpqyqszqgpqyqszqgpqyqszqgpqzc0j4g",
      "to_puzzle_hash": "0x0202020202020202020202020202020202020202020202020202020202020202",
      "trade_id": null,
      "type": 0,
      "valid_times": {
        "max_blocks_after_created": null,
        "max_height": null,
        "max_secs_after_created": null,
        "max_time": null,
        "min_blocks_since_created": null,
        "min_height": null,
        "min_secs_since_created": null,
        "min_time": null
      },
      "wallet_id": 0
    },
    {
      "additions": [
        {
          "amount": 1,
          "parent_coin_info": "0x7a97a37cac145bd13b4da93c496dc32e83a526918727e0f6a1c305af996726e9",
          "puzzle_hash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9"
        },
        {
          "amount": 10983998895994,
          "parent_coin_info": "0x7a97a37cac145bd13b4da93c496dc32e83a526918727e0f6a1c305af996726e9",
          "puzzle_hash": "0xdc2d295cce761abd4123d03e7135c670d6c0ad39ec4e66503cec336439e8a2fb"
        }
      ],
      "amount": 1,
      "confirmed": false,
      "confirmed_at_height": 0,
      "created_at_time": 1660784389,
      "fee_amount": 1000,
      "memos": {},
      "name": "0xa3128e387ecc892f9b4d7e0178ee3fab5620659b0dabcf34dd3305e0e10d221d",
      "removals": [
        {
          "amount": 10983998896995,
          "parent_coin_info": "0x110a907b5676553746e75623dd32ad231c080e9dabe50a99bc43beebaaa13531",
          "puzzle_hash": "0x3f5ea6f0f46c1d76fbc72e4116895536f7b7b167f9d9e5a38d708ad3e3fd434a"
        }
      ],
      "sent": 0,
      "sent_to": [],
      "spend_bundle": null,
      "to_address": "xch1alc82gjf2psvqehkdue2es480caruum6e296afx35e82fnwp8k5s6vrrej",
      "to_puzzle_hash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9",
      "trade_id": null,
      "type": 1,
      "valid_times": {
        "max_blocks_after_created": null,
        "max_height": null,
        "max_secs_after_created": null,
        "max_time": null,
        "min_blocks_since_created": null,
        "min_height": null,
        "min_secs_since_created": null,
        "min_time": null
      },
      "wallet_id": 1
    }
  ]
}
```
````

</details>

---

### `delete_mirror`

Functionality: Delete an owned mirror, by `coin_id`. Triggers a Chia transaction

Usage: `chia data delete_mirror [OPTIONS]`

Options:

| Short Command | Long Command                   | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :----------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -c            | --coin_id | HEXSTRING | True     | The coin_id of the mirror to delete (obtainable from the [get_mirrors](#get_mirrors) command)                            |
| -m            | --fee                          | XCH       | False    | Set the fees for the transaction, in XCH [default: 0]                                                             |
| -dp           | --data-rpc-port                | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint                  | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help                         | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data delete_mirror -c b5756487c17fe3a2628e45a9d3d42e89231af718bb1735e6c8441e07ec005f9d -m 0.000001
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

</details>

---

### `get_keys`

Functionality: Get all keys associated with a store ID

Usage: `chia data get_keys [OPTIONS]`

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id                             | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -r            | --root_hash | HEXSTRING | False    | The hexadecimal root hash                                                                                                                                                             |
| -dp           | --data-rpc-port                  | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint                    | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -p            | --page                           | INTEGER   | False    | Enables pagination of the output and requests a specific page                                                                                                                         |
|               | --max-page-size                  | INTEGER   | False    | Set how many bytes to be included in a page, if pagination is enabled [Default: 40 MB]                            |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                          |

:::info

Pagination is disabled by default. If it is enabled (by using the `page` flag), then the JSON response will include `total_pages` and `total_bytes`, in addition to the data.

If an item is larger than `max-page-size`, an error will be thrown.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_keys --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "keys": [
    "0x0004",
    "0x0005"
  ],
  "success": true
}
```
````

</details>

---

### `get_keys_values`

Functionality: Get all keys and values for a store. Must be subscribed to store ID

Usage: `chia data get_keys_values [OPTIONS]`

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id                             | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -r            | --root_hash | HEXSTRING | False    | The hexadecimal root hash                                                                                                                                                             |
| -dp           | --data-rpc-port                  | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint                    | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -p            | --page                           | INTEGER   | False    | Enables pagination of the output and requests a specific page                                                                                                                         |
|               | --max-page-size                  | INTEGER   | False    | Set how many bytes to be included in a page, if pagination is enabled [Default: 40 MB]                            |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                          |

:::info

Pagination is disabled by default. If it is enabled (by using the `page` flag), then the JSON response will include `total_pages` and `total_bytes`, in addition to the data.

If an item is larger than `max-page-size`, an error will be thrown.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_keys_values --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "keys_values": [
    {
      "atom": null,
      "hash": "0x26e60dd9b493eee1f6781fc13dd025e0bfafcde5a103c95dd087d91bd848d406",
      "key": "0x0004",
      "value": "0x0123456789abcdef"
    },
    {
      "atom": null,
      "hash": "0xc2dc94c2a85d7db4cfdd1d907bcc441c8fce595db2e2075b973fb8171e2f19a2",
      "key": "0x0005",
      "value": "0xbeadfeed"
    }
  ],
  "success": true
}
```
````

</details>

---

### `get_kv_diff`

Functionality: Get the kv diff between two hashes within the same store ID

Usage: `chia data get_kv_diff [OPTIONS]`

Options:

| Short Command                | Long Command                  | Type      | Required | Description                                                                                                                                                                           |
| :--------------------------- | :---------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store                       | --id                          | HEXSTRING | True     | The hexadecimal store ID                                                                                                                                                              |
| -hash_1 | --hash_1 | HEXSTRING | True     | The first hash to compare                                                                                                                                                             |
| -hash_2 | --hash_2 | HEXSTRING | True     | The second hash to compare                                                                                                                                                            |
| -dp                          | --data-rpc-port               | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f                           | --fingerprint                 | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -p                           | --page                        | INTEGER   | False    | Enables pagination of the output and requests a specific page                                                                                                                         |
|                              | --max-page-size               | INTEGER   | False    | Set how many bytes to be included in a page, if pagination is enabled [Default: 40 MB]                            |
| -h                           | --help                        | None      | False    | Show a help message and exit                                                                                                                                                          |

:::info

Pagination is disabled by default. If it is enabled (by using the `page` flag), then the JSON response will include `total_pages` and `total_bytes`, in addition to the data.

If an item is larger than `max-page-size`, an error will be thrown.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_kv_diff --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f -hash_1 0x26e60dd9b493eee1f6781fc13dd025e0bfafcde5a103c95dd087d91bd848d406 -hash_2 0xc2dc94c2a85d7db4cfdd1d907bcc441c8fce595db2e2075b973fb8171e2f19a2
```
````

Response:

````mdx-code-block
```json
{
  "diff": [
    {
      "key": "0005",
      "type": "INSERT",
      "value": "beadfeed"
    },
    {
      "key": "0004",
      "type": "DELETE",
      "value": "0123456789abcdef"
    }
  ],
  "success": true
}
```
````

</details>

---

### `get_mirrors`

Functionality: List all mirrors for a store ID

Usage: `chia data get_mirrors [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal ID of the store for which to get mirrors                                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_mirrors -store 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "mirrors": [
    {
      "amount": 1000,
      "coin_id": "0xb5756487c17fe3a2628e45a9d3d42e89231af718bb1735e6c8441e07ec005f9d",
      "confirmed_at_height": 1407351,
      "launcher_id": "0x1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f",
      "ours": true,
      "urls": [
        "http://www.example.com:8575",
        "http://www.example2.com:8575"
      ]
    }
  ],
  "success": true
}
```
````

</details>

---

### `get_owned_stores`

Functionality: Get owned stores

Usage: `chia data get_owned_stores [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_owned_stores
```
````

Response:

````mdx-code-block
```json
{
  "store_ids": [
    "39114b28a3674b6c2c0ed65d3518842fd17f9df46794f49cd223f9f3a463f09d",
    "5d8f5c88f27804f5c387e070403faece14acb74460bbf7d47739178a3774eff3",
    "77e9c21be435dded6e8c9b32e93b2b880665f5b34f860a642f22d3fa500ce457",
    "9d0c65e77c750eac28b3fa78e57cdcec59fe53448eb59bdfbfa694d89f262b4b"
  ],
  "success": true
}
```
````

</details>

---

### `get_proof`

Functionality: Obtains a merkle proof of inclusion for a given key

Usage: `chia data get_proof [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -k            | --key           | TEXT      | True     | The hexadecimal key. Repeat `-k` to prove more than one key in the same command                                                                                       |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

The proof is a proof of inclusion that a given key, value pair is in the specified datalayer store by chaining the Merkle hashes up to the published on-chain root hash.

A user can generate a proof for multiple k,v pairs in the same datastore.

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_proof --id 7de232eecc08dc5e524ad42fad205c9ec7dd3f342677edb7c2e139c51f55d40e -k 0x0003
```
````

Response:

````mdx-code-block
```json
{
  "proof": {
    "coin_id": "0x774e5f9ba7a8afbfa7fd2050347b4a2d400d3cd530637a18b61b094bb5a0f756",
    "inner_puzzle_hash": "0x875cc80014bc72f2028c27500d5b44bf6906cd13ad16d7b5f4a5da77a06c8c2f",
    "store_proofs": {
      "proofs": [
        {
          "key_clvm_hash": "0xa143e7ffd81147f136f921fef88760c46c7a05f15b81995f9c5cfed2a737a3f1",
          "layers": [],
          "node_hash": "0xe488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb",
          "value_clvm_hash": "0xed052604ee4ff3996c15ef9b2cb0925233a2e78b6168bb6e67d133e074109b42"
        }
      ],
      "store_id": "0x7de232eecc08dc5e524ad42fad205c9ec7dd3f342677edb7c2e139c51f55d40e"
    }
  },
  "success": true
}
```
````

</details>

---

### `get_root`

Functionality: Get the Merkle Root and timestamp of a given store ID

Usage: `chia data get_root [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_root --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "confirmed": true,
  "hash": "0xd6d6b4d6bbd77aaa5927c8a21a1451b35f4860a7f9a58e51dae04037da9c08e8",
  "success": true,
  "timestamp": 1661148611
}
```
````

</details>

---

### `get_root_history`

Functionality: Get a history of root hashes for a Store ID that you subscribe to

Usage: `chia data get_root_history [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_root_history --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "root_history": [
    {
      "confirmed": true,
      "root_hash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "timestamp": 1661141342
    },
    {
      "confirmed": true,
      "root_hash": "0xe488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb",
      "timestamp": 1661144917
    },
    {
      "confirmed": true,
      "root_hash": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "timestamp": 1661145223
    },
    {
      "confirmed": true,
      "root_hash": "0xb5420e65846ded936d1e4855c066247fc461a3b281cd9e0e69f3cfa4df529ba2",
      "timestamp": 1661145404
    },
    {
      "confirmed": true,
      "root_hash": "0xd6d6b4d6bbd77aaa5927c8a21a1451b35f4860a7f9a58e51dae04037da9c08e8",
      "timestamp": 1661148611
    }
  ],
  "success": true
}
```
````

</details>

---

### `get_subscriptions`

Functionality: Get subscribed stores, including the owned stores

Usage: `chia data get_subscriptions [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_subscriptions
```
````

Response:

````mdx-code-block
```json
{
  "store_ids": [
    "ba934d7f4ad47c34cb1a99d3c57adacb1883cff5528cca67c34f724f3560e401",
    "9d0c65e77c750eac28b3fa78e57cdcec59fe53448eb59bdfbfa694d89f262b4b",
    "39114b28a3674b6c2c0ed65d3518842fd17f9df46794f49cd223f9f3a463f09d",
    "77e9c21be435dded6e8c9b32e93b2b880665f5b34f860a642f22d3fa500ce457",
    "5d8f5c88f27804f5c387e070403faece14acb74460bbf7d47739178a3774eff3",
    "a101396917a68f79e9119eaef738162d73e23b43e952561f21bdb1a1c171df89",
    "0f2257618880bf2a6d8d3c223147e06fa547520802e44a5359d240cdf0b9dbe7"
  ],
  "success": true
}
```
````

</details>

---

### `get_sync_status`

Functionality: Get locally stored root compared to the root of the singleton

Usage: `chia data get_sync_status [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

If the `root_hash` matches the `target_root_hash`, then the store is synced.

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_sync_status -store 39114b28a3674b6c2c0ed65d3518842fd17f9df46794f49cd223f9f3a463f09d
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "sync_status": {
    "generation": 1,
    "root_hash": "532d8df550bdbdef28c1a7b27eaefc812afb99eabd59b3c041000c7ea352e900",
    "target_generation": 1,
    "target_root_hash": "532d8df550bdbdef28c1a7b27eaefc812afb99eabd59b3c041000c7ea352e900"
  }
}
```
````

</details>

---

### `get_value`

Functionality: Get a value from a Store's key

Usage: `chia data get_value [OPTIONS]`

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id                             | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -k            | --key                            | TEXT      | True     | The hexadecimal key                                                                                                                                                                   |
| -r            | --root_hash | HEXSTRING | False    | The hexadecimal root hash                                                                                                                                                             |
| -dp           | --data-rpc-port                  | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint                    | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data get_value --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f --key 0004
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "value": "0123456789abcdef"
}
```
````

</details>

---

### `plugins`

Functionality: Get information about configured uploader/downloader plugins

Usage: `chia data plugins [OPTIONS] COMMAND [ARGS]...`

Commands: `check` (Calls the plugin_info endpoint on all configured plugins)

Options:

| Short Command | Long Command | Type | Required | Description                  |
| :------------ | :----------- | :--- | :------- | :--------------------------- |
| -h            | --help       | None | False    | Show a help message and exit |

Note that currently `check` is the only sub-command under the `plugins` command. It is documented in the next section, [plugins check](#plugins-check).

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data plugins -h
```
````

Response:

````mdx-code-block
```text
Usage: chia data plugins [OPTIONS] COMMAND [ARGS]...

  Get information about configured uploader/downloader plugins

Options:
  -h, --help  Show this message and exit.

Commands:
  check  Calls the plugin_info endpoint on all configured plugins
```
````

</details>

---

### `plugins check`

Functionality: Calls the plugin_info endpoint on all configured plugins

Usage: `chia data plugins check [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data plugins check
```
````

Response:

````mdx-code-block
```json
{
  "plugin_status": {
    "downloaders": {},
    "uploaders": {}
  },
  "success": true
}
```
````

</details>

---

### `remove_subscription`

Functionality: Remove one or more URLs from a data store to which you subscribe. Note that this action will not remove the subscription to the data store itself. For that functionality, use [unsubscribe](#unsubscribe)

Usage: `chia data remove_subscription [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal ID of the store from which to remove URLs                                                                                                                             |
| -u            | --url           | TEXT      | False    | A URL to remove from the data store's subscription. This argument can be used multiple times in the same command                                                      |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data remove_subscription -store 8f6ed792bbbf5216f8e55064793f74ce01286b9c1d542cc4a357cf7f8712df1d -u http://www.example.com:8575
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

</details>

---

### `submit_all_pending_roots`

Functionality: Submit on chain all locally stored batches. Triggers a Chia transaction for each store with a pending root

Usage: `chia data submit_all_pending_roots [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -m            | --fee           | XCH     | False    | Set the fees for the transaction, in XCH [default: 0]                                                             |
| -f            | --fingerprint   | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

Pending roots are created by [update_data_store](#update_data_store) or [update_multiple_stores](#update_multiple_stores) when they are run with `--no-submit`. This command publishes all of them at once and returns one transaction ID per store.

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data submit_all_pending_roots -m 0.00001
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": [
    "0x2a64ef42baf05c6f4d446ba8638c2f2b2c26e5a91ad62e0c5151df40d0f92ec2",
    "0xea22328f8843fab4149d0589e43217d88047ceeb41ef610e59717d13127bab7c"
  ]
}
```
````

</details>

---

### `submit_pending_root`

Functionality: Submit on chain a locally stored batch. Triggers a Chia transaction

Usage: `chia data submit_pending_root [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal store id                                                                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -m            | --fee           | XCH       | False    | Set the fees for the transaction, in XCH [default: 0]                                                             |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

A pending root is created by [update_data_store](#update_data_store) when it is run with `--no-submit`. This command publishes the pending root of one store.

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data submit_pending_root --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f -m 0.00001
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": "0xed157b50b94a849d3d19a0ef4e1b0e07bda863e4d65bd1527fa6f59062bb5c78"
}
```
````

</details>

---

### `subscribe`

Functionality: Subscribe to a store ID

Usage: `chia data subscribe [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal ID of the store to which you would like to subscribe                                                                                                                  |
| -u            | --url           | TEXT      | False    | A URL where the data store resides. This argument can be used multiple times in the same command                                                                      |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

Subscribe to a data store without specifying any URLs:

````mdx-code-block
```bash
chia data subscribe -store 8f6ed792bbbf5216f8e55064793f74ce01286b9c1d542cc4a357cf7f8712df1d
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

Use the `subscriptions` RPC to list all current subscriptions:

````mdx-code-block
```bash
chia rpc data_layer subscriptions
```
````

Response:

````mdx-code-block
```json
{
  "store_ids": [
    "1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f",
    "8f6ed792bbbf5216f8e55064793f74ce01286b9c1d542cc4a357cf7f8712df1d"
  ],
  "success": true
}
```
````

</details>

<details><summary>Example: subscribe using multiple URLs</summary>

Subscribe to a data store using multiple URLs where that store resides:

````mdx-code-block
```bash
chia data subscribe -store 8f6ed792bbbf5216f8e55064793f74ce01286b9c1d542cc4a357cf7f8712df1d -u http://www.example.com:8575 -u http://www.example2.com:8575
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

Use the `subscriptions` RPC to list all current subscriptions:

````mdx-code-block
```bash
chia rpc data_layer subscriptions
```
````

Response:

````mdx-code-block
```json
{
  "store_ids": [
    "1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f",
    "8f6ed792bbbf5216f8e55064793f74ce01286b9c1d542cc4a357cf7f8712df1d"
  ],
  "success": true
}
```
````

</details>

---

### `unsubscribe`

Functionality: Unsubscribe from a store ID

Usage: `chia data unsubscribe [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal ID of the store from which you would like to unsubscribe                                                                                                              |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
|               | --retain        | None      | False    | Retain local .dat files [Default: false (don't retain data)]                   |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                          |

:::info

The `unsubscribe` command may or may not delete any data, depending on which version of Chia you are running:

- Prior to version 2.1, the command did not delete the .dat files, nor did it delete from the database.
- As of version 2.1, the command deletes the .dat files, but does not delete from the database.
- In a future release, the command will also delete from the database.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data unsubscribe -store 8f6ed792bbbf5216f8e55064793f74ce01286b9c1d542cc4a357cf7f8712df1d
```
````

Response:

````mdx-code-block
```json
{
  "success": true
}
```
````

</details>

---

### `update_data_store`

Functionality: Update a data store with a given changelist. Triggers a Chia transaction

Usage: `chia data update_data_store [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                                       |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -store        | --id            | HEXSTRING | True     | The hexadecimal store ID                                                                                                                                                                          |
| -d            | --changelist    | TEXT      | True     | A JSON array representing the changelist                                                                                                                                                          |
| -dp           | --data-rpc-port | INTEGER   | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml             |
| -m            | --fee           | XCH       | False    | Set the fees for the transaction, in XCH [default: 0]                                                                         |
| -f            | --fingerprint   | INTEGER   | False    | Set the fingerprint to specify which wallet to use                                                                                                                                                |
|               | --submit        | None      | False    | Submit the result on chain [Default: submit]                                                                                  |
|               | --no-submit     | None      | False    | Set to apply the changelist locally without submitting it on chain. Use [submit_pending_root](#submit_pending_root) to publish it later |
| -h            | --help          | None      | False    | Show a help message and exit                                                                                                                                                                      |

A few notes on the `-d` / `--changelist` option:

- The entire list must be formatted as a JSON array
- There are two actions allowed: `insert` and `delete`
- `insert` requires `key` and `value` flags
- `delete` requires a `key` flag only
- Keys and values must be written in hex format. Values can be derived from text or binary.
- Labels, keys and values must all be enclosed in double quotes
- Multiple inserts and deletes are allowed
- The size of a single `value` flag is limited to 100 MiB. However, adding anything close to that size has not been tested and could produce unexpected results.
- On Windows, you must escape the double quotes in the JSON array with backslashes. See below for an example. This is not required on MacOS or Linux.

The following examples will show the basic functionality of this command.

<details><summary>Example</summary>

Insert a single key/value pair:

````mdx-code-block
```bash
chia data update_data_store --id=1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f -d '[{"action":"insert", "key":"0003", "value":"abc123"}]'
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": "0xed157b50b94a849d3d19a0ef4e1b0e07bda863e4d65bd1527fa6f59062bb5c78"
}
```
````

</details>

<details><summary>Example: delete a single key</summary>

````mdx-code-block
```bash
chia data update_data_store --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f --changelist '[{"action":"delete", "key":"0003"}]'
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": "0x2a64ef42baf05c6f4d446ba8638c2f2b2c26e5a91ad62e0c5151df40d0f92ec2"
}
```
````

</details>

<details><summary>Example: insert two keys</summary>

````mdx-code-block
```bash
chia data update_data_store --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f --changelist '[{"action":"insert", "key":"0x0004", "value":"123abc"},{"action":"insert", "key":"0005", "value":"0xbeadfeed"}]'
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": "0xea22328f8843fab4149d0589e43217d88047ceeb41ef610e59717d13127bab7c"
}
```
````

List all keys and values after running the previous command:

````mdx-code-block
```bash
chia data get_keys_values --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "keys_values": [
    {
      "atom": null,
      "hash": "0x7e193b814080e50aa7780bcf71fd0422a0397ad3e57dc1eac71d93183efb39ba",
      "key": "0x0004",
      "value": "0x123abc"
    },
    {
      "atom": null,
      "hash": "0xc2dc94c2a85d7db4cfdd1d907bcc441c8fce595db2e2075b973fb8171e2f19a2",
      "key": "0x0005",
      "value": "0xbeadfeed"
    }
  ],
  "success": true
}
```
````

</details>

<details><summary>Example: an existing key cannot be overwritten</summary>

````mdx-code-block
```bash
chia data update_data_store --id=1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f -d '[{"action":"insert", "key":"0004", "value":"0123456789abcdef"}]'
```
````

Response:

````mdx-code-block
```text
Exception from 'data': {'error': 'Key already present: 0004', 'success': False}
```
````

</details>

<details><summary>Example: delete and add the same key in the same command</summary>

````mdx-code-block
```bash
chia data update_data_store --id=1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f -d '[{"action":"delete", "key":"0004"}, {"action":"insert", "key":"0004", "value":"0123456789abcdef"}]'
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": "0xf2631a4d326d937b4ac4c89c400d4f33b2d3caf34d7794cf89e2c5d06c9a4648"
}
```
````

Show the result of running the previous command:

````mdx-code-block
```bash
chia data get_keys_values --id 1a119374fc7d7055d3419fdcd7f93065f28a1e4acacdf9c73b933b27b685550f
```
````

Response:

````mdx-code-block
```json
{
  "keys_values": [
    {
      "atom": null,
      "hash": "0x26e60dd9b493eee1f6781fc13dd025e0bfafcde5a103c95dd087d91bd848d406",
      "key": "0x0004",
      "value": "0x0123456789abcdef"
    },
    {
      "atom": null,
      "hash": "0xc2dc94c2a85d7db4cfdd1d907bcc441c8fce595db2e2075b973fb8171e2f19a2",
      "key": "0x0005",
      "value": "0xbeadfeed"
    }
  ],
  "success": true
}
```
````

</details>

<details><summary>Example: a key/value pair that was inserted into the Climate Warehouse</summary>

````mdx-code-block
```bash
[{"action":"insert","key":"70726f6a6563747c37353339656336392d636238652d343464362d383832332d653062313135303162643433","value":"7b2263757272656e745265676973747279223a2243756c7469766f222c2272656769737472794f664f726967696e223a2243756c7469766f222c226f726967696e50726f6a6563744964223a224d6163546573743135222c2270726f6772616d223a224d6163546573743135222c2270726f6a6563744964223a224d6163546573743135222c2270726f6a6563744e616d65223a224d6163546573743135222c2270726f6a6563744c696e6b223a224d6163546573743135222c2270726f6a656374446576656c6f706572223a224d6163546573743135222c22736563746f72223a22456e6572677920646973747269627574696f6e222c2270726f6a65637454797065223a224f7a6f6e65204465706c6574696e67205375627374616e636573222c22636f766572656442794e4443223a224f757473696465204e4443222c226e6463496e666f726d6174696f6e223a224d6163546573743135222c2270726f6a656374537461747573223a22436f6d706c65746564222c22756e69744d6574726963223a2274434f3265222c226d6574686f646f6c6f6779223a22426173656c696e65204d6574686f646f6c6f677920666f72206465636f6d706f736974696f6e206f66204e324f2066726f6d206578697374696e672061646970696320616369642070726f64756374696f6e20706c616e7473202d2d2d2056657273696f6e20332e30222c2270726f6a65637454616773223a224d6163546573743135222c2276616c69646174696f6e426f6479223a22436172626f6e20436865636b2028496e646961292050726976617465204c74642e222c2270726f6a65637453746174757344617465223a22323032302d30332d32385430303a30303a30302e3030305a222c2276616c69646174696f6e44617465223a22323032322d30332d30315430303a30303a30302e3030305a222c2277617265686f75736550726f6a6563744964223a2237353339656336392d636238652d343464362d383832332d653062313135303162643433222c2274696d65537461676564223a313634363639343630322c226f7267556964223a2230623039643861653437626665323731366263323532383231333463653661613931616333646364663933363335616338656436626362333031626234636238227d"}]
```
````

The hex from this example can be decoded to obtain the following:

````mdx-code-block
```text
key = project|7539ec69-cb8e-44d6-8823-e0b11501bd43
value = {
    "currentRegistry":"Cultivo",
    "registryOfOrigin":"Cultivo",
    "originProjectId":"MacTest15",
    "program":"MacTest15",
    "projectId":"MacTest15",
    "projectName":"MacTest15",
    "projectLink":"MacTest15",
    "projectDeveloper":"MacTest15",
    "sector":"Energy distribution",
    "projectType":"Ozone Depleting Substances",
    "coveredByNDC":"Outside NDC",
    "ndcInformation":"MacTest15",
    "projectStatus":"Completed",
    "unitMetric":"tCO2e",
    "methodology":"Baseline Methodology for decomposition of N2O from existing adipic acid production plants --- Version 3.0",
    "projectTags":"MacTest15",
    "validationBody":"Carbon Check (India) Private Ltd.",
    "projectStatusDate":"2020-03-28T00:00:00.000Z",
    "validationDate":"2022-03-01T00:00:00.000Z",
    "warehouseProjectId":"7539ec69-cb8e-44d6-8823-e0b11501bd43",
    "timeStaged":1646694602,
    "orgUid":"0b09d8ae47bfe2716bc25282134ce6aa91ac3dcdf93635ac8ed6bcb301bb4cb8"
}
```
````

</details>

---

### `update_multiple_stores`

Functionality: Update several data stores, each with its own changelist, in one command. Triggers one Chia transaction per store

Usage: `chia data update_multiple_stores [OPTIONS]`

Options:

| Short Command | Long Command                         | Type    | Required | Description                                                                                                                                                                                                                           |
| :------------ | :----------------------------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -d            | --store_updates | TEXT    | True     | A JSON array of store updates, each with a `store_id` and a `changelist`                                                                                                                                                              |
| -dp           | --data-rpc-port                      | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml                                                 |
| -m            | --fee                                | XCH     | False    | Set the fees for the transaction, in XCH [default: 0]                                                                                                             |
| -f            | --fingerprint                        | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                                                                                                                                                    |
|               | --submit                             | None    | False    | Submit the result on chain [Default: submit]                                                                                                                      |
|               | --no-submit                          | None    | False    | Set to apply the changelists locally without submitting them on chain. Use [submit_all_pending_roots](#submit_all_pending_roots) to publish them later |
| -h            | --help                               | None    | False    | Show a help message and exit                                                                                                                                                                                                          |

Each entry of the `-d` / `--store_updates` array is a JSON object with two keys: `store_id` (the hexadecimal ID of an owned store) and `changelist` (an array in the same format as the `--changelist` option of [update_data_store](#update_data_store)).

<details><summary>Example</summary>

Insert a key into one store and delete a key from another in the same command:

````mdx-code-block
```bash
chia data update_multiple_stores -d '[{"store_id":"39114b28a3674b6c2c0ed65d3518842fd17f9df46794f49cd223f9f3a463f09d","changelist":[{"action":"insert","key":"0006","value":"cafe"}]},{"store_id":"5d8f5c88f27804f5c387e070403faece14acb74460bbf7d47739178a3774eff3","changelist":[{"action":"delete","key":"0003"}]}]' -m 0.00001
```
````

Response:

````mdx-code-block
```json
{
  "success": true,
  "tx_id": [
    "0x2a64ef42baf05c6f4d446ba8638c2f2b2c26e5a91ad62e0c5151df40d0f92ec2",
    "0xea22328f8843fab4149d0589e43217d88047ceeb41ef610e59717d13127bab7c"
  ]
}
```
````

</details>

---

### `verify_proof`

Functionality: Verifies a merkle proof of inclusion

Usage: `chia data verify_proof [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -p            | --proof         | TEXT    | False    | Proof to validate in JSON format (the command fails if this is omitted)                                                                                            |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER | False    | Set the fingerprint to specify which wallet to use                                                                                                                                    |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

Notes about this command:

- It only needs to perform a single lookup of the on-chain root.
- It doesn't need to have synced any of the data, or be subscribed to the data store.
- To keep the proofs smaller, only the clvm hash of the key and value are included in the proof, and not the actual key or value. (A clvm hash is just a sha256 hash of the data prepended with 0x01.)
- Datalayer uses CLVM hashes for ease of verification in CLVM, although for this specific use case, there is no on-chain validation happening.
- When using this command, pay attention to the `current_root` value in the returned JSON.
  - If `current_root` is `true`, this data chains to the current published root, and so if you synced the data, you can be sure it would be there.
  - If `current_root` is `false`, the root has moved from the time the proof was generated. You cannot make any assumptions in this case about whether the data is in fact in the datastore or not since the root has changed, therefore the data might have changed. It is up to the caller to determine how to treat this case; one possible action would be to obtain a new proof.

The proof to validate requires several fields:

- `coin_id`
- `inner_puzzle_hash`
- `store_proofs`
  - `store_id`
  - `proofs`
    - `key_clvm_hash`
    - `value_clvm_hash`
    - `node_hash`
    - `layers`

Each of these fields is output with the [get_proof](#get_proof) command. For more examples, see chia-blockchain [PR #16845](https://github.com/Chia-Network/chia-blockchain/pull/16845).

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data verify_proof -p '{"coin_id": "0x774e5f9ba7a8afbfa7fd2050347b4a2d400d3cd530637a18b61b094bb5a0f756", "inner_puzzle_hash": "0x875cc80014bc72f2028c27500d5b44bf6906cd13ad16d7b5f4a5da77a06c8c2f", "store_proofs": {"proofs": [{"key_clvm_hash": "0xa143e7ffd81147f136f921fef88760c46c7a05f15b81995f9c5cfed2a737a3f1","layers": [], "node_hash": "0xe488fa1bf0f712b224df0daf312b3d479f80e3a330d4bebd8f26a0d52dc0ebbb", "value_clvm_hash": "0xed052604ee4ff3996c15ef9b2cb0925233a2e78b6168bb6e67d133e074109b42"}], "store_id": "0x7de232eecc08dc5e524ad42fad205c9ec7dd3f342677edb7c2e139c51f55d40e"}}'
```
````

Response:

````mdx-code-block
```json
{
  "current_root": true,
  "success": true,
  "verified_clvm_hashes": {
    "inclusions": [
      {
        "key_clvm_hash": "0xa143e7ffd81147f136f921fef88760c46c7a05f15b81995f9c5cfed2a737a3f1",
        "value_clvm_hash": "0xed052604ee4ff3996c15ef9b2cb0925233a2e78b6168bb6e67d133e074109b42"
      }
    ],
    "store_id": "0x7de232eecc08dc5e524ad42fad205c9ec7dd3f342677edb7c2e139c51f55d40e"
  }
}
```
````

</details>

---

### `wallet_log_in`

Functionality: Request that the wallet service be logged in to the specified fingerprint

Usage: `chia data wallet_log_in [OPTIONS]`

Options:

| Short Command | Long Command    | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :-------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| -dp           | --data-rpc-port | INTEGER | False    | Set the port where the DataLayer is hosting the RPC interface. See rpc_port under data_layer in config.yaml |
| -f            | --fingerprint   | INTEGER | True     | Fingerprint of the wallet to use                                                                                                                                                      |
| -h            | --help          | None    | False    | Show a help message and exit                                                                                                                                                          |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia data wallet_log_in -f 2473726880
```
````

Response:

The command prints nothing when the login succeeds. Run any other `chia data` command afterwards to confirm that the DataLayer is using the selected wallet.

</details>

---
