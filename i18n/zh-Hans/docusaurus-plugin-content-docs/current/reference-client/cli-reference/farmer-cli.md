---
sidebar_label: Farmer
title: Farmer CLI
slug: /reference-client/cli-reference/farmer-cli
---

Commands that query farming and pooling state through the farmer and wallet RPC clients. Default farmer RPC port is 8559 (`farmer.rpc_port`). JSON-RPC methods are documented on [Farmer RPC](/reference-client/rpc-reference/farmer-rpc).

Sources: [`chia/cmds/farm.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/farm.py), [`chia/cmds/farm_funcs.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/farm_funcs.py), [`chia/cmds/plotnft.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft.py), [`chia/cmds/plotnft_funcs.py`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py).

## Reference

## `chia farm summary`

Functionality: Print farming status: blockchain sync via full node, harvester summaries, plot counts, and wallet-reported farmed amounts when those services are reachable.

Usage: `chia farm summary [OPTIONS]`

Options:

| Short Command | Long Command             | Type    | Required | Description                                                                                               |
| :------------ | :----------------------- | :------ | :------- | :-------------------------------------------------------------------------------------------------------- |
| `-p`          | `--rpc-port`             | INTEGER | False    | Full node RPC port (see `full_node.rpc_port` in `config.yaml`).        |
| `-wp`         | `--wallet-rpc-port`      | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port`).                               |
| `-hp`         | `--harvester-rpc-port`   | INTEGER | False    | Harvester RPC port for the local harvester (see `harvester.rpc_port`). |
| `-fp`         | `--farmer-rpc-port`      | INTEGER | False    | Farmer RPC port (see `farmer.rpc_port`).                               |
| `-i`          | `--include-pool-rewards` | None    | False    | Include pool farming rewards in displayed totals.                                         |
| `-h`          | `--help`                 | None    | False    | Show a help message and exit.                                                             |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia farm summary
chia farm summary -fp 8559 -p 8555
```
````

Response:

Shape follows [`summary`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/farm_funcs.py) (`print` calls). Illustrative synced farm with one local harvester (amounts and sizes vary):

````mdx-code-block
```text
Farming status: Farming
Total chia farmed: 2.5
User transaction fees: 0.001
Block rewards: 2.499
Last height farmed: 4100000
Local Harvester
   120 plots of size: 12.345 TiB on-disk, 11.800 TiBe (effective)
Plot count for all harvesters: 120
Total size of plots: 12.345 TiB, 11.800 TiBe (effective)
Estimated network space: 20.000 EiB
Expected time to win: 3 weeks
Note: log into your key using 'chia wallet show' to see rewards for each key
```
````

Other branches print different first lines for `Farming status:` (`Not available`, `Syncing`, `Not synced or not connected to peers`, `Not running`). If the farmer RPC is down: `Plot count: Unknown` / `Total size of plots: Unknown` / `Estimated network space: Unknown`. Wallet offline shows `For details on farmed rewards and fees you should run 'chia start wallet'...`.

</details>

---

## `chia farm challenges`

Functionality: Print recent signage points from the farmer. Each line is one signage point: `Hash` is the challenge hash, and `Index` is that challenge's signage-point index (`0` to `63`). Do not treat consecutive lines with the same hash as different challenges.

Usage: `chia farm challenges [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                                                                           |
| :------------ | :------------------ | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `-fp`         | `--farmer-rpc-port` | INTEGER | False    | Farmer RPC port.                                                                                                                                                      |
| `-l`          | `--limit`           | INTEGER | False    | Limit the number of challenges shown. Use `0` to disable the limit [default: 20]. |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                                                                         |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia farm challenges -l 10
```
````

Response:

[`challenges`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/farm_funcs.py) prints the newest signage points first (newest `limit` rows when `-l` is set). Within one challenge the hash repeats while the index changes:

````mdx-code-block
```text
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 63
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 62
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 61
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 60
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 59
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 58
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 57
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 56
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 55
Hash: 0xa1b2c3d4e5f6789012345678901234567890abcd1234567890abcd1234567890 Index: 54
```
````

</details>

---

## `chia farm connect-solver` {#chia-farm-connect-solver}

Functionality: Point the farmer at a Solver service using `host:port` (hostname or IP plus port). Node IDs are not accepted; [`solver_connect`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/farm_funcs.py) parses the argument with `parse_host_port`. The same integration is available over farmer RPC as `connect_to_solver` on [Farmer RPC](/reference-client/rpc-reference/farmer-rpc). See also [Solver CLI](/reference-client/cli-reference/solver-cli).

Usage: `chia farm connect-solver [OPTIONS] SOLVER_ADDRESS`

Options:

| Short Command | Long Command        | Type    | Required | Description                                   |
| :------------ | :------------------ | :------ | :------- | :-------------------------------------------- |
| `-fp`         | `--farmer-rpc-port` | INTEGER | False    | Farmer RPC port.              |
| `-h`          | `--help`            | None    | False    | Show a help message and exit. |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia farm connect-solver 192.0.2.10:8666
```
````

Response:

[`solver_connect`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/farm_funcs.py) on success:

````mdx-code-block
```text
✓ Updated config with solver peer 192.0.2.10:8666
✓ Connected to solver at 192.0.2.10:8666
```
````

Other outcomes include `Solver address must be in format [IP:Port]`, `✗ Failed to update config: …`, `✗ Could not connect to farmer. Make sure farmer is running.`, or `✗ Failed to connect to solver: …`.

</details>

---

## Plot NFT {#plot-nft}

The `chia plotnft` group manages plot NFTs through the wallet RPC. The subcommands `show`, `create`, `join`, `leave`, `inspect`, `claim`, `transfer` and `melt` share two wallet options: `-f` / `--fingerprint` INTEGER selects the key, and `-wp` / `--wallet-rpc_port` INTEGER (underscore, as `chia plotnft -h` prints it) sets the wallet RPC port. Where `-i` / `--id` INTEGER is accepted it picks the pool wallet and is optional: without it the command uses the only pool wallet, and otherwise fails with `No pool wallet found. Use 'chia plotnft create' to create a new pooling wallet.` or `More than one pool wallet found. Use -i to specify pool wallet id.`; an id that is not a pool wallet fails with `Wallet with id: N is not a pool wallet.` Every `-m` / `--fee` is in XCH, required, and defaults to `0`; the help text is the same sentence on every command, but only `create` spends the fee twice. `get_login_link` and `change_payout_instructions` take no wallet options. `transfer` and `melt` are available in Chia 3.0.0 and later (currently beta); they are not in 2.7.6 or earlier.

### `chia plotnft show`

Functionality: Display launcher IDs, pool URLs, state, and related wallet-side plot NFT details.

Usage: `chia plotnft show [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                  |
| :------------ | :------------------ | :------ | :------- | :------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                            |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`). |
| `-i`          | `--id`              | INTEGER | False    | Wallet id to use.                                                            |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                |

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft show -f 2121994410
```
````

Response:

Printed by [`pprint_pool_wallet_state`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) / [`pprint_all_pool_wallet_state`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py). Example for a self-pooling wallet (addresses and ids vary):

````mdx-code-block
```text
Wallet height: 4100123
Sync status: Synced
Wallet ID: 3
Current state: SELF_POOLING
Current state from block height: 3050000
Launcher ID: 0x7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab
Target address (not for plotting): xch1jgfdw46k802z8e5ms70mywcahtwj7wur46x8z69uchpvgazmyjqsr92pf
Number of plots: 8
Owner public key: 0xabcdef...
Pool contract address (use ONLY for plotting - do not send money to this address): xch1qpuzafwenx85x8stjslepmumcyu09t23zppgyq6wlsq5xtxw75xs00xewp
Claimable balance: 0.0 xch

```
````

Pool-farming states add lines such as `Current pool URL:`, `Current difficulty:`, `Points balance:`, and payout lines from the same function.

</details>

### `chia plotnft create`

Functionality: Create a new plot NFT singleton (self pool or pool farming).

Usage: `chia plotnft create [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                                                                                                                                                        |
| :------------ | :------------------ | :------ | :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                                                                                                                                                                                                  |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port.                                                                                                                                                                                                                                   |
| `-s`          | `--state`           | CHOICE  | True     | `local` (self-farming) or `pool` (see `chia plotnft create -h`).                                                                                                                                             |
| `-u`          | `--pool-url`        | TEXT    | False    | Pool URL including its scheme, for example `https://pool.example.com:444`; must start with `https://` on mainnet (`Pool URLs must be HTTPS on mainnet` otherwise); required when `--state` is `pool` and rejected with `local`. |
| `-m`          | `--fee`             | XCH     | True     | Fee per transaction in XCH (used twice: singleton creation and init) [default: 0].                                                          |
| `-y`          | `--yes`             | None    | False    | No prompts.                                                                                                                                                                                                                                        |
| `-v`          | `--version`         | CHOICE  | True     | Version of the plot NFT: `1` or `2` [default: 1].                                                                                                              |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                                                                                                                                                      |

:::note

Version `2` creates a plot NFT for the Pooling Protocol v2 ([CHIP-59](https://github.com/Chia-Network/chips/pull/203), draft). It is not enabled by default: unless the `CHIA_PLOTNFT_V2_ENABLED` environment variable is set to a value other than `false` (for example `TRUE`), the command prints `Version 2 PlotNFTs not currently supported` and does nothing.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft create -s local -m 0.00005 -y
```
````

Response:

[`create`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints intent, then on submission uses [`transaction_submitted_msg`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/cmds_util.py) and [`transaction_status_msg`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/cmds_util.py):

````mdx-code-block
```text
Will create a plot NFT.
Transaction submitted to nodes: [{'peer_id': 'a1b2c3d4e5f6…', 'inclusion_status': 'SUCCESS', 'error_msg': None}]
Run 'chia wallet get_transaction -f 2121994410 -tx 0xd4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890' to get status
```
````

(`sent_to` entries mirror mempool submission status objects; exact JSON varies. Pool mode first prints pool headers from `create_pool_args` when fetching pool info.)

</details>

<!-- Legacy anchors preserved for external links -->

<span id="other-chia-plotnft-subcommands"></span>

### `chia plotnft join`

Functionality: Join a plot NFT to a pool, or switch it to a different pool.

Usage: `chia plotnft join [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                                                                                           |
| :------------ | :------------------ | :------ | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                                                                                                                                     |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`).                                                                                                          |
| `-u`          | `--pool-url`        | TEXT    | True     | Pool URL including its scheme, for example `https://pool.example.com:444`; must start with `https://` on mainnet (`Pool URLs must be HTTPS on mainnet` otherwise). |
| `-m`          | `--fee`             | XCH     | True     | Fee per transaction in XCH [default: 0].                                                                          |
| `-y`          | `--yes`             | None    | False    | No prompts.                                                                                                                                                                           |
| `-i`          | `--id`              | INTEGER | False    | Wallet id of the plot NFT to use (see [Plot NFT](#plot-nft) for the default).                                                                                      |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                                                                                         |

The wallet must be synced (`Wallet must be synced before joining a pool.`), and a plot NFT that already farms to the same URL is rejected with `Wallet id: <id> is already farming to pool <url>`, where `<id>` is the `-i` value as given, so it reads `Wallet id: None` when `-i` is left out. The command fetches `<url>/pool_info` (or `<url>/v2/pool_info` for a version 2 plot NFT) and fails if the pool's `relative_lock_height` is above 1000 (`Relative lock height too high for this pool, cannot join`) or its `protocol_version` differs from the plot NFT version. It then pretty-prints the pool info, states its intent and asks for confirmation unless `-y` is given. The wallet side is [`pw_join_pool`](/reference-client/rpc-reference/wallet-rpc#pw_join_pool).

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft join -f 2121994410 -i 3 -u https://pool.example.com:444 -m 0.00005
```
````

Response:

[`join_pool`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the pool info, the intent line and the confirmation prompt, then on submission the same two lines as `create` (pool values vary):

````mdx-code-block
```text
{'authentication_token_timeout': 5,
 'description': 'Example pool',
 'fee': '0.01',
 'logo_url': 'https://pool.example.com/logo.png',
 'minimum_difficulty': 10,
 'name': 'Example Pool',
 'protocol_version': 1,
 'relative_lock_height': 100,
 'target_puzzle_hash': '0x2f2c9ba1b2315d413a92b5f034fa03282ccba1767fd9ae7b14d942b969ed5d57'}

Will join pool: https://pool.example.com:444 with Plot NFT 2121994410.
Confirm (y/n): y
Transaction submitted to nodes: [{'peer_id': 'a1b2c3d4e5f6…', 'inclusion_status': 'SUCCESS', 'error_msg': None}]
Run 'chia wallet get_transaction -f 2121994410 -tx 0xd4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890' to get status
```
````

</details>

### `chia plotnft leave`

Functionality: Leave a pool and return the plot NFT to self-farming.

Usage: `chia plotnft leave [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                  |
| :------------ | :------------------ | :------ | :------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                                                            |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`).                                 |
| `-y`          | `--yes`             | None    | False    | No prompts.                                                                                                  |
| `-m`          | `--fee`             | XCH     | True     | Fee per transaction in XCH [default: 0]. |
| `-i`          | `--id`              | INTEGER | False    | Wallet id of the plot NFT to use (see [Plot NFT](#plot-nft) for the default).             |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                |

The command states its intent and asks for confirmation unless `-y` is given. The wallet side is [`pw_self_pool`](/reference-client/rpc-reference/wallet-rpc#pw_self_pool).

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft leave -f 2121994410 -i 3 -m 0.00005
```
````

Response:

[`self_pool`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the intent line and the prompt, then on submission the same two lines as `create`:

````mdx-code-block
```text
Will start self-farming with Plot NFT on wallet id 3 fingerprint 2121994410.
Confirm (y/n): y
Transaction submitted to nodes: [{'peer_id': 'a1b2c3d4e5f6…', 'inclusion_status': 'SUCCESS', 'error_msg': None}]
Run 'chia wallet get_transaction -f 2121994410 -tx 0xd4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890' to get status
```
````

</details>

### `chia plotnft claim`

Functionality: Claim the rewards a self-farming plot NFT has won.

Usage: `chia plotnft claim [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                  |
| :------------ | :------------------ | :------ | :------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                                                            |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`).                                 |
| `-i`          | `--id`              | INTEGER | False    | Wallet id of the plot NFT to use (see [Plot NFT](#plot-nft) for the default).             |
| `-m`          | `--fee`             | XCH     | True     | Fee per transaction in XCH [default: 0]. |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                |

There is no confirmation prompt and no `-y` option. The wallet side is [`pw_absorb_rewards`](/reference-client/rpc-reference/wallet-rpc#pw_absorb_rewards).

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft claim -f 2121994410 -i 3 -m 0.00005
```
````

Response:

[`claim_cmd`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the intent line, then on submission the same two lines as `create`:

````mdx-code-block
```text
Will claim rewards for wallet ID: 3.
Transaction submitted to nodes: [{'peer_id': 'a1b2c3d4e5f6…', 'inclusion_status': 'SUCCESS', 'error_msg': None}]
Run 'chia wallet get_transaction -f 2121994410 -tx 0xd4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890' to get status
```
````

</details>

### `chia plotnft inspect`

Functionality: Print the plot NFT's pool wallet state and unconfirmed transactions as one line of JSON.

Usage: `chia plotnft inspect [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                      |
| :------------ | :------------------ | :------ | :------- | :--------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                                                |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`).                     |
| `-i`          | `--id`              | INTEGER | False    | Wallet id of the plot NFT to use (see [Plot NFT](#plot-nft) for the default). |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                    |

The `pool_wallet_info` object is the `state` returned by [`pw_status`](/reference-client/rpc-reference/wallet-rpc#pw_status); each unconfirmed transaction is reduced to its `sent_to` list and `transaction_id`.

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft inspect -f 2121994410 -i 3
```
````

Response:

[`inspect_cmd`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints a single `json.dumps` line. Shown here wrapped and with the long `current_inner` puzzle abbreviated as `…`; the full value is in the `pw_status` example:

````mdx-code-block
```json
{"pool_wallet_info": {"current": {"owner_pubkey": "0xa2c2a511421dcc4a88cb523f2c8784050687982c3b22deaee6b2ab0b409fe50660101079619d34f71214d00d650dd88f", "pool_url": "", "relative_lock_height": 0, "state": 1, "target_puzzle_hash": "0x7b1ede8172c025d85040db053aa1b03115daf3099acb302cc92cd545202137f2", "version": 1}, "current_inner": "0xff02ffff01ff02ffff01ff02ffff03ff82017fffff01ff04ffff04ff1cffff04ff5fff808080…", "launcher_coin": {"amount": 1, "parent_coin_info": "0x0908243d25a95d27a254c46301ae954bf9aca2fe7a18673a3b29dc40401d2416", "puzzle_hash": "0xeff07522495060c066f66f32acc2a77e3a3e737aca8baea4d1a64ea4cdc13da9"}, "launcher_id": "0x7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab", "p2_singleton_puzzle_hash": "0xd1a74bf2022d701bee11b17b30118ef16edd258493d16e710fbc984bffc17aa3", "singleton_block_height": 2871654, "target": null, "tip_singleton_coin_id": "0xa7c25e2640c6d009c8d7a02bd06eb103071b1572a23d24cccc5810bb01000160"}, "unconfirmed_transactions": [{"sent_to": [["a1b2c3d4e5f6…", 1, null]], "transaction_id": "d4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890"}]}
```
````

</details>

### `chia plotnft get_login_link`

Functionality: Print a login link for the pool a plot NFT farms to.

Usage: `chia plotnft get_login_link [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                            |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-l`          | `--launcher_id` | HEXSTRING | True     | Launcher ID of the plot NFT: 64 hex characters (32 bytes), with or without `0x`. Use `chia plotnft show` to get it. |
| `-h`          | `--help`        | None      | False    | Show a help message and exit.                                                                                                                                          |

This command takes no wallet options. It calls the farmer RPC, so the farmer must be running. The farmer side is [`get_pool_login_link`](/reference-client/rpc-reference/farmer-rpc#get_pool_login_link).

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft get_login_link -l 0x7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab
```
````

Response:

[`get_login_link`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the URL the farmer returns (`<pool url>/login`, or `<pool url>/v2/login` for a version 2 plot NFT, with the launcher id, the current authentication token and a 96-byte BLS signature as 192 hex characters), or fails with `Was not able to get login link.`:

````mdx-code-block
```text
https://pool.example.com:444/login?launcher_id=7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab&authentication_token=4823911&signature=8f0c2b1a3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8a0b1c2d3e4f5061728394a5b6c7d8e9f0a1b2c3d4e5f60718293a4b5c6d7e8f9b1c2d3e4f5a60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f90
```
````

</details>

### `chia plotnft change_payout_instructions`

Functionality: Change the address a pool pays rewards to for one plot NFT.

Usage: `chia plotnft change_payout_instructions [OPTIONS]`

Options:

| Short Command | Long Command    | Type      | Required | Description                                                                                                                                                                            |
| :------------ | :-------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-l`          | `--launcher_id` | HEXSTRING | True     | Launcher ID of the plot NFT: 64 hex characters (32 bytes), with or without `0x`. Use `chia plotnft show` to get it. |
| `-a`          | `--address`     | ADDRESS   | True     | New address for payout instructions; must be an XCH address.                                                                                                           |
| `-h`          | `--help`        | None      | False    | Show a help message and exit.                                                                                                                                          |

This command takes no wallet options and makes no RPC call: it rewrites `payout_instructions` for that launcher in the pooling share state on this machine (see [Pool Farming](/reference-client/farming/pool-farming) for the file). Repeat it on every machine that farms the plot NFT.

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft change_payout_instructions -l 0x7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab -a xch1jgfdw46k802z8e5ms70mywcahtwj7wur46x8z69uchpvgazmyjqsr92pf
```
````

Response:

[`change_payout_instructions`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the launcher id without the `0x` prefix. The second and third lines echo the parsed address object, not the bare address: `CliAddress(puzzle_hash=<bytes32: ...>, original_address='xch1...', address_type=<AddressType.XCH: 'xch'>)`, where `puzzle_hash` is the 32-byte puzzle hash decoded from the address and `original_address` is the address as typed (the puzzle hash below is illustrative):

````mdx-code-block
```text
Launcher Id: 7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab Found, Updating Config.
Payout Instructions for launcher id: 7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab successfully updated to: CliAddress(puzzle_hash=<bytes32: 9212d75d58eea11f34dc3cfd9176777aee97b3b83ae8e3d4bcc5c2c47459b240>, original_address='xch1jgfdw46k802z8e5ms70mywcahtwj7wur46x8z69uchpvgazmyjqsr92pf', address_type=<AddressType.XCH: 'xch'>).
You will need to change the payout instructions on every device you use to: CliAddress(puzzle_hash=<bytes32: 9212d75d58eea11f34dc3cfd9176777aee97b3b83ae8e3d4bcc5c2c47459b240>, original_address='xch1jgfdw46k802z8e5ms70mywcahtwj7wur46x8z69uchpvgazmyjqsr92pf', address_type=<AddressType.XCH: 'xch'>).
```
````

If no plot NFT on this machine has that launcher id: `Launcher Id: 7f8e9d0c1b2a345678901234567890abcdef1234567890abcdef1234567890ab Not found.`

</details>

### `chia plotnft transfer`

Functionality: Transfer a version 2 plot NFT to another key (fingerprint) on this machine.

Usage: `chia plotnft transfer [OPTIONS]`

Options:

| Short Command | Long Command           | Type    | Required | Description                                                                                                                  |
| :------------ | :--------------------- | :------ | :------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`        | INTEGER | False    | Fingerprint of the wallet to use.                                                                            |
| `-wp`         | `--wallet-rpc_port`    | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`).                                 |
| `-i`          | `--id`                 | INTEGER | False    | Wallet id of the plot NFT to use (see [Plot NFT](#plot-nft) for the default).             |
|               | `--target-fingerprint` | INTEGER | True     | Fingerprint of the key that receives the plot NFT.                                                           |
| `-m`          | `--fee`                | XCH     | True     | Fee per transaction in XCH [default: 0]. |
| `-h`          | `--help`               | None    | False    | Show a help message and exit.                                                                                |

:::note

**Available in**: Chia 3.0.0 and later versions (currently beta). This subcommand is not in 2.7.6 or earlier releases.

Version 2 only. On a version 1 plot NFT the wallet RPC fails with `` `plotnft_transfer` called on a non-pooling v2 wallet ``. See the version 2 note under [`chia plotnft create`](#chia-plotnft-create).

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft transfer -f 2121994410 -i 3 --target-fingerprint 3344556677 -m 0.00005
```
````

Response:

[`transfer_cmd`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the intent line without a prompt, then on submission the same two lines as `create`:

````mdx-code-block
```text
Will transfer plot NFT for wallet ID: 3 to fingerprint: 3344556677.
Transaction submitted to nodes: [{'peer_id': 'a1b2c3d4e5f6…', 'inclusion_status': 'SUCCESS', 'error_msg': None}]
Run 'chia wallet get_transaction -f 2121994410 -tx 0xd4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890' to get status
```
````

</details>

### `chia plotnft melt`

Functionality: Melt a version 2 plot NFT, destroying its singleton. The plot NFT must be self-farming; the wallet rejects a pooling one with `Cannot melt a pooling PlotNFT`.

Usage: `chia plotnft melt [OPTIONS]`

Options:

| Short Command | Long Command        | Type    | Required | Description                                                                                                                  |
| :------------ | :------------------ | :------ | :------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `-f`          | `--fingerprint`     | INTEGER | False    | Fingerprint of the wallet to use.                                                                            |
| `-wp`         | `--wallet-rpc_port` | INTEGER | False    | Wallet RPC port (see `wallet.rpc_port` in `config.yaml`).                                 |
| `-i`          | `--id`              | INTEGER | False    | Wallet id of the plot NFT to use (see [Plot NFT](#plot-nft) for the default).             |
| `-m`          | `--fee`             | XCH     | True     | Fee per transaction in XCH [default: 0]. |
| `-h`          | `--help`            | None    | False    | Show a help message and exit.                                                                                |

:::note

**Available in**: Chia 3.0.0 and later versions (currently beta). This subcommand is not in 2.7.6 or earlier releases.

Version 2 only. On a version 1 plot NFT the wallet RPC fails with `` `plotnft_melt` called on a non-pooling v2 wallet ``. See the version 2 note under [`chia plotnft create`](#chia-plotnft-create).

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia plotnft melt -f 2121994410 -i 3 -m 0.00005
```
````

Response:

[`melt_cmd`](https://github.com/Chia-Network/chia-blockchain/blob/main/chia/cmds/plotnft_funcs.py) prints the intent line without a prompt, then on submission the same two lines as `create`:

````mdx-code-block
```text
Will melt plot NFT for wallet ID: 3
Transaction submitted to nodes: [{'peer_id': 'a1b2c3d4e5f6…', 'inclusion_status': 'SUCCESS', 'error_msg': None}]
Run 'chia wallet get_transaction -f 2121994410 -tx 0xd4e5f6a7b8c9012345678901234567890abcdef1234567890abcdef1234567890' to get status
```
````

</details>

When plotting **pool** plots, pass the **pool contract address** from `chia plotnft show` to your plotter (`-c`), not the legacy pool public key option.

## Related

- [CLI overview](/reference-client/cli-reference/cli)
- [Harvester CLI](/reference-client/cli-reference/harvester-cli)
- [Solver CLI](/reference-client/cli-reference/solver-cli)
- [Wallet CLI](/reference-client/cli-reference/wallet-cli)
- [Farmer RPC](/reference-client/rpc-reference/farmer-rpc)
