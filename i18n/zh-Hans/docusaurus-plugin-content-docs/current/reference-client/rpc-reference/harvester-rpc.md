---
sidebar_label: Harvester
title: Harvester RPC
slug: /reference-client/rpc-reference/harvester-rpc
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

This document provides a comprehensive reference to Chia's Harvester RPC API.

<details><summary>Note about Windows command escaping</summary>

This document will use Linux/MacOS RPC syntax. When running rpc commands on Windows, you'll need to escape all quotes with backslashes.

For example, here is a typical RPC command on Linux and MacOS:

```powershell
chia rpc wallet create_new_wallet '{"wallet_type": "nft_wallet"}'
```

To run the same command on Windows, you need to escape the quotes, so it looks like this (the braces have been removed to support the formatting for this page. You still need to use them in your actual commands.):

```powershell
chia rpc wallet create_new_wallet '{\"wallet_type\": \"nft_wallet\"}'
```

</details>

---

### `add_plot_directory`

Functionality: Add a new plot directory

Usage: chia rpc harvester [OPTIONS] add_plot_directory [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters:

| Flag    | Type | Required | Description                           |
| :------ | :--- | :------- | :------------------------------------ |
| dirname | TEXT | True     | The full path of the directory to add |

:::note

Note that the new directory must already exist on the system

:::

<details><summary>Example</summary>

First, add the directory to the local file system:

````mdx-code-block
```bash
mkdir /plots_new
```
````

Next, add the new directory to the harvester's list:

````mdx-code-block
```bash
chia rpc harvester add_plot_directory '{"dirname": "/plots_new"}'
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

### `delete_plot`

Functionality: Delete a single plot

Usage: chia rpc harvester [OPTIONS] delete_plot [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters:

| Flag     | Type | Required | Description                         |
| :------- | :--- | :------- | :---------------------------------- |
| filename | TEXT | True     | The file name of the plot to delete |

:::note

As long as this command includes the required `filename` flag, it will always output `"success": true`, even if the filename was invalid

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester delete_plot '{"filename": "/plots/plot-k25-2022-07-11-19-22-a2ece0fd13e017f7b88911be5f91aa1e1866c89964c863f743f5c92e07118805.plot"}'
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

### `get_harvester_config`

Functionality: Show the harvester settings from `config.yaml` that `update_harvester_config` can change

Usage: chia rpc harvester [OPTIONS] get_harvester_config [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters: None

:::note

The response reads the `harvester` section of `config.yaml` and fills in the default for every key that is missing. The decompression settings are explained on the [compressed plot farming](/reference-client/farming/farming-compressed-plots) page. `refresh_parameter_interval_seconds` is `plots_refresh_parameter.interval_seconds` in `config.yaml`.

| Field                                                                                             | Description                                                                                                                                          |
| :------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| use_gpu_harvesting                                      | Whether a GPU decompresses compressed plots [Default: `false`]                   |
| gpu_index                                                                    | The GPU to use when there is more than one [Default: `0`]                        |
| enforce_gpu_index                                       | Whether to use only the GPU at `gpu_index` [Default: `false`]                    |
| disable_cpu_affinity                                    | Whether CPU affinity for the decompressor threads is disabled [Default: `false`] |
| parallel_decompressor_count                             | The number of decompressors that run in parallel [Default: `0`]                  |
| decompressor_thread_count                               | Threads per decompressor; `0` means half of the machine's cores [Default: `0`]   |
| recursive_plot_scan                                     | Whether the harvester scans the plot directories recursively [Default: `false`]  |
| refresh_parameter_interval_seconds | Seconds between plot list refreshes [Default: `120`]                             |

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester get_harvester_config
```
````

Response:

````mdx-code-block
```json
{
  "decompressor_thread_count": 0,
  "disable_cpu_affinity": false,
  "enforce_gpu_index": false,
  "gpu_index": 0,
  "parallel_decompressor_count": 0,
  "recursive_plot_scan": false,
  "refresh_parameter_interval_seconds": 120,
  "success": true,
  "use_gpu_harvesting": false
}
```
````

</details>

---

### `update_harvester_config`

Functionality: Change one or more harvester settings in `config.yaml`

Usage: chia rpc harvester [OPTIONS] update_harvester_config [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters:

| Flag                                                                                              | Type    | Required | Description                                                     |
| :------------------------------------------------------------------------------------------------ | :------ | :------- | :-------------------------------------------------------------- |
| use_gpu_harvesting                                      | BOOLEAN | False    | Whether a GPU decompresses compressed plots                     |
| gpu_index                                                                    | NUMBER  | False    | The GPU to use when there is more than one                      |
| enforce_gpu_index                                       | BOOLEAN | False    | Whether to use only the GPU at `gpu_index`                      |
| disable_cpu_affinity                                    | BOOLEAN | False    | Whether CPU affinity for the decompressor threads is disabled   |
| parallel_decompressor_count                             | NUMBER  | False    | The number of decompressors that run in parallel                |
| decompressor_thread_count                               | NUMBER  | False    | Threads per decompressor; `0` means half of the machine's cores |
| recursive_plot_scan                                     | BOOLEAN | False    | Whether the harvester scans the plot directories recursively    |
| refresh_parameter_interval_seconds | NUMBER  | False    | Seconds between plot list refreshes; must be at least `3`       |

:::note

Every parameter is optional. Only the keys present in the request are written to `config.yaml`; the other settings keep their current values. The settings are explained on the [compressed plot farming](/reference-client/farming/farming-compressed-plots) page. The harvester reads them when it starts, so restart it after the change.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester update_harvester_config '{"recursive_plot_scan": true, "refresh_parameter_interval_seconds": 300}'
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

### `get_plots`

Functionality: List all local plots

Usage: chia rpc harvester [OPTIONS] get_plots [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters: None

:::note

The plots will be grouped into three categories:

- `failed_to_open_filenames` - plots that the harvester was unable to open; these plots may be incomplete, corrupted or otherwise damaged
- `not_found_filenames` - typically these are plots that exist and are readable, but were created under a different key than the current one
- `plots` - a listing of all valid plots that were created with the current key used by the harvester

Each entry in `plots` has these fields. An original-format plot is a `.plot` file; a plot in the v2 proof format is a `.gplot` file that holds a plot group. Fields that only apply to one format are `null` for the other:

| Field                                                                                    | Description                                                                                                                                     |
| :--------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| filename                                                                                 | The plot file's path                                                                                                                            |
| size                                                                                     | The k size of an original-format plot; `null` for a v2 plot                                                                                     |
| plot_id                                                             | The plot ID of an original-format plot; `null` for a v2 plot                                                                                    |
| group_plot_id                                  | The plot group ID of a v2 plot; `null` for an original-format plot                                                                              |
| strength                                                                                 | The strength of a v2 plot; `null` for an original-format plot                                                                                   |
| pool_public_key                                | The pool public key, for plots created for solo farming (`null` otherwise)                                                   |
| pool_contract_puzzle_hash | The pool contract address (puzzle hash) of the plot NFT, for plots created for pooling (`null` otherwise) |
| plot_public_key                                | The plot public key                                                                                                                             |
| file_size                                                           | The file size in bytes                                                                                                                          |
| time_modified                                                       | The file's last modified time (Unix timestamp)                                                                               |
| compression_level                                                   | The compression level of an original-format plot (`0` for an uncompressed plot); `null` for a v2 plot                        |
| meta_group                                                          | The meta group of a v2 plot; `null` for an original-format plot                                                                                 |
| group_size                                                          | The number of plots in a v2 plot group; `null` for an original-format plot                                                                      |

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester get_plots
```
````

Response:

````mdx-code-block
```json
{
  "failed_to_open_filenames": [],
  "not_found_filenames": [
    "/plots/plot-k25-2022-07-11-21-33-4c01531e1b09b758705d1f12c77028e81cafb79c091330453eb249b089e46471.plot"
  ],
  "plots": [
    {
      "compression_level": 0,
      "file_size": 674281385,
      "filename": "/plots/plot-k25-2023-03-01-14-52-160798793b22b998133bbf5b2021ed70d24feb0e20d040668c685df2c7caf76a.plot",
      "group_plot_id": null,
      "group_size": null,
      "meta_group": null,
      "plot_id": "0x160798793b22b998133bbf5b2021ed70d24feb0e20d040668c685df2c7caf76a",
      "plot_public_key": "0xa82069430a7ef8a6491f8b3a5ec64553a33b86e0a713ad03106879231ae77161a0b860df659dbfbb1cc07b6343e95d62",
      "pool_contract_puzzle_hash": "0xf5daa5a0d83c6a628782a386aa1f94ff041e29c4da4b9b97f91f4d46563d8e9b",
      "pool_public_key": null,
      "size": 25,
      "strength": null,
      "time_modified": 1677653720
    },
    {
      "compression_level": null,
      "file_size": 1073741824,
      "filename": "/plots/plot-k28-7f3c0b4e9a2d6c1f8b5e3a7d2c9f4e6b1a8d5c3e7f2b9a4d6c1e8f5b3a7d2c9f.gplot",
      "group_plot_id": "0x7f3c0b4e9a2d6c1f8b5e3a7d2c9f4e6b1a8d5c3e7f2b9a4d6c1e8f5b3a7d2c9f",
      "group_size": 8,
      "meta_group": 0,
      "plot_id": null,
      "plot_public_key": "0xb1c6e2a4d8f03b7e5c9a1d4f6b8e2c0a3d5f7b9e1c4a6d8f0b2e4c6a8d0f2b4e6c8a0d2f4b6e8c0a2d4f6b8e0c2a4d6f",
      "pool_contract_puzzle_hash": "0xf5daa5a0d83c6a628782a386aa1f94ff041e29c4da4b9b97f91f4d46563d8e9b",
      "pool_public_key": null,
      "size": null,
      "strength": 2,
      "time_modified": 1764806400
    }
  ],
  "success": true
}
```
````

</details>

---

### `get_plot_directories`

Functionality: List all plot directories

Usage: chia rpc harvester [OPTIONS] get_plot_directories [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters: None

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester get_plot_directories
```
````

Response:

````mdx-code-block
```json
{
  "directories": ["/plots", "/plots_new"],
  "success": true
}
```
````

</details>

---

### `get_routes`

Functionality: List all available RPC routes

Usage: chia rpc harvester [OPTIONS] get_routes [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters: None

:::note

The list has the harvester's own routes first, then the routes every Chia RPC server shares (connections, version, logging and health), in registration order.

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester get_routes
```
````

Response:

````mdx-code-block
```json
{
  "routes": [
    "/get_plots",
    "/refresh_plots",
    "/delete_plot",
    "/add_plot_directory",
    "/get_plot_directories",
    "/remove_plot_directory",
    "/get_harvester_config",
    "/update_harvester_config",
    "/get_network_info",
    "/get_connections",
    "/open_connection",
    "/close_connection",
    "/stop_node",
    "/get_routes",
    "/get_version",
    "/healthz",
    "/get_log_level",
    "/set_log_level",
    "/reset_log_level"
  ],
  "success": true
}
```
````

</details>

---

### `refresh_plots`

Functionality: Refresh all plots from the harvester

Usage: chia rpc harvester [OPTIONS] refresh_plots [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters: None

:::note

If successful, this command will output `"success": true`

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester refresh_plots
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

### `remove_plot_directory`

Functionality: Remove a directory from the harvester's list of plot directories

Usage: chia rpc harvester [OPTIONS] remove_plot_directory [REQUEST]

Options:

| Short Command | Long Command | Type     | Required | Description                                                                           |
| :------------ | :----------- | :------- | :------- | :------------------------------------------------------------------------------------ |
| -j            | --json-file  | FILENAME | False    | Optionally instead of REQUEST you can provide a json file containing the request data |
| -h            | --help       | None     | False    | Show a help message and exit                                                          |

Request Parameters:

| Flag    | Type | Required | Description                              |
| :------ | :--- | :------- | :--------------------------------------- |
| dirname | TEXT | True     | The full path of the directory to remove |

:::note

As long as this command includes the required `dirname` flag, it will always output `"success": true`, even if the dirname is not in the directory list

:::

<details><summary>Example</summary>

````mdx-code-block
```bash
chia rpc harvester remove_plot_directory '{"dirname": "/plots_new"}'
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
