---
sidebar_label: Plotters
title: Plotters
slug: /reference-client/cli-reference/plotter-cli
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

This document is a comprehensive listing of CLI commands for creating plots from within Chia.

## Reference

### `chiapos`

Functionality: Use the `chiapos` plotter

Usage: chia plotters chiapos [OPTIONS]

Options:

| Short Command | Long Command                                                  | Type      | Required | Description                                                                                                                                                                                                       |
| :------------ | :------------------------------------------------------------ | :-------- | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -t            | --tmp_dir                                | TEXT      | True     | Temporary directory 1 (where most of the plots temp data will be stored)                                                                                                                       |
| -2            | --tmp_dir2                               | TEXT      | False    | Temporary directory 2 [Default: same as `tmp_dir`]                                                                                            |
| -k            | --size                                                        | INTEGER   | False    | K value [Default: 32]                                                                                                                         |
| -m            | --memo                                                        | HEXSTRING | False    | Memo variable, hex encoded                                                                                                                                                                                        |
| -i            | --id                                                          | HEXSTRING | False    | Plot ID, hex encoded [Default: generate a random ID]                                                                                          |
| -b            | --buffer                                                      | INTEGER   | False    | Size of the buffer, in MB [Default: 4608]                                                                                                     |
| -u            | --buckets                                                     | INTEGER   | False    | Number of buckets [Default: 64]                                                                                                               |
| -s            | --stripes                                                     | INTEGER   | False    | Stripe size [Default: 65536]                                                                                                                  |
| -r            | --threads                                                     | INTEGER   | False    | Num threads [Default: 2]                                                                                                                      |
| -e            | --nobitfield                                                  | None      | False    | Disable bitfield [Default: bitfield is enabled]                                                                                               |
|               | --override-k                                                  | None      | False    | Force size smaller than 32 (only needed where `-k` is less than 32 [Default: disabled]                                     |
| -a            | --alt_fingerprint                        | INTEGER   | False    | Enter the alternative fingerprint of the key you want to use                                                                                                                                                      |
| -c            | --contract                                                    | TEXT      | False    | Pool Contract Address (64 chars) [Default: none]                                                                           |
| -f            | --farmerkey                                                   | HEXSTRING | False    | Farmer Public Key (48 bytes) [Default: use the key from the current wallet]                                                |
| -p            | --pool-key                                                    | HEXSTRING | False    | Pool Public Key (48 bytes) [Default: use the key from the current wallet (self-pooling)]                |
| -n            | --count                                                       | INTEGER   | False    | Number of plots to create [Default: 1]                                                                                                        |
| -x            | --exclude_final_dir | None      | False    | Skips adding [final dir] to harvester for farming [Default: copy to final dir is enabled] |
| -d            | --final_dir                              | TEXT      | True     | Final directory after plot has been created                                                                                                                                                                       |
|               | --compress                                                    | INTEGER   | False    | Accepted but ignored; `chiapos` plots are always uncompressed [Default: 1]                                                                    |
| -h            | --help                                                        | None      | False    | Show a help message and exit                                                                                                                                                                                      |

The `HEXSTRING` options (`-m`, `-i`, `-f`, `-p`) are decoded from hex before plotting, so a value that is not valid hex is rejected when the command is parsed. `--compress` is parsed but never read: `chiapos` cannot create compressed plots, so use a BladeBit plotter for those.

<details><summary>Example</summary>

Create one k32 plot with the keys from the local keychain:

````mdx-code-block
```bash
chia plotters chiapos -k 32 -n 1 -t /mnt/nvme/tmp -d /mnt/plots
```
````

</details>

### `madmax`

Functionality: Use the madMAx plotter

Usage: chia plotters madmax [OPTIONS]

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                                        |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -k            | --size                           | INTEGER   | False    | K value [Default: 32]                                                                                                          |
| -n            | --count                          | INTEGER   | False    | Number of plots to create [Default: 1]                                                                                         |
| -r            | --threads                        | INTEGER   | False    | Num threads [Default: 4]                                                                                                       |
| -u            | --buckets                        | INTEGER   | False    | Number of buckets [Default: 256]                                                                                               |
| -v            | --buckets3                       | INTEGER   | False    | Number of buckets for phases 3 and 4 [Default: 256]                                                                            |
| -t            | --tmp_dir   | TEXT      | True     | Temporary directory 1 (where most of the plots temp data will be stored)                                                                                                        |
| -2            | --tmp_dir2  | TEXT      | False    | Temporary directory 2 [Default: same as `tmp_dir`]                                                                             |
| -w            | --waitforcopy                    | None      | False    | Wait for the plot to finish copying before starting the next plot [Default: don't wait]                                        |
| -p            | --pool-key                       | HEXSTRING | False    | Pool Public Key (48 bytes) [Default: use the key from the current wallet (self-pooling)] |
| -f            | --farmerkey                      | HEXSTRING | False    | Farmer Public Key (48 bytes) [Default: use the key from the current wallet]                                 |
| -c            | --contract                       | TEXT      | False    | Pool Contract Address (64 chars) [Default: none]                                                            |
| -G            | --tmptoggle                      | None      | False    | Alternate tmpdir/tmpdir2 [Default: disabled]                                                                                   |
| -K            | --rmulti2                        | INTEGER   | False    | Thread multiplier for P2 [Default: 1]                                                                                          |
| -d            | --final_dir | TEXT      | True     | Final directory after plot has been created                                                                                                                                                        |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                                       |

The `HEXSTRING` options (`-p`, `-f`) are decoded from hex before plotting, so a value that is not valid hex is rejected when the command is parsed.

<details><summary>Example</summary>

Create one plot with the keys from the local keychain:

````mdx-code-block
```bash
chia plotters madmax -t /mnt/nvme/tmp -d /mnt/plots -n 1
```
````

</details>

---

## `bladebit`

Functionality: Use one of the BladeBit plotters

Usage: chia plotters bladebit \[cudaplot | ramplot | diskplot\] \[OPTIONS\]

In all three BladeBit commands, the `HEXSTRING` options (`-f`, `-p`, `-i` and, for `diskplot`, `-m`) are decoded from hex before plotting, so a value that is not valid hex is rejected when the command is parsed.

### `cudaplot`

Functionality: Use the BladeBit CUDA plotter

Usage: chia plotters bladebit cudaplot [OPTIONS]

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                                        |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -r            | --threads                        | INTEGER   | False    | Num threads [Default: 12]                                                                                                      |
| -n            | --count                          | INTEGER   | False    | Number of plots to create [Default: 1]                                                                                         |
| -f            | --farmerkey                      | HEXSTRING | False    | Farmer Public Key (48 bytes) [Default: use the key from the current wallet]                                 |
| -p            | --pool-key                       | HEXSTRING | False    | Pool Public Key (48 bytes) [Default: use the key from the current wallet (self-pooling)] |
| -c            | --contract                       | TEXT      | False    | Pool Contract Address (64 chars) [Default: none]                                                            |
| -t            | --tmp_dir   | TEXT      | False    | Temporary directory 1 (where most of the plot's temp data will be stored) [Default: in memory]              |
| -2            | --tmp_dir2  | TEXT      | False    | Temporary directory 2 [Default: same as `tmp_dir`]                                                                             |
| -i            | --id                             | HEXSTRING | False    | Plot ID, hex encoded [Default: generate a random ID]                                                                           |
| -w            | --warmstart                      | None      | False    | Set to enable warm start [Default: disabled]                                                                                   |
|               | --nonuma                         | None      | False    | Set to disable numa [Default: enabled]                                                                                         |
|               | --no-cpu-affinity                | None      | False    | Set to disable assigning automatic thread affinity [Default: enabled]                                                          |
| -v            | --verbose                        | None      | False    | Set to enable verbose output [Default: disabled]                                                                               |
| -d            | --final_dir | TEXT      | True     | Final directory after plot has been created                                                                                                                                                        |
|               | --compress                       | INTEGER   | False    | Compression level, 0-9 are accepted [Default: 1]                                                                               |
|               | --device                         | INTEGER   | False    | The CUDA device index (typically 0 or 1), set if more than one GPU is installed [Default: 0]                |
|               | --disk-128                       | None      | False    | Enable hybrid disk plotting, requires 128 GB of system RAM [Default: disabled]                                                 |
|               | --disk-16\*                      | None      | False    | Enable hybrid disk plotting, requires at least 16 GB of system RAM [Default: disabled] **\*SEE WARNING BELOW**                 |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                                       |

<details><summary>Example</summary>

Create one level 7 compressed plot with the keys from the local keychain:

````mdx-code-block
```bash
chia plotters bladebit cudaplot -d /mnt/plots -n 1 --compress 7
```
````

</details>

:::warning warning

A few notes about the `disk-16` option:

- As of BladeBit 3.1.0 (Chia 2.1.0), `disk-16` is experimental and still under development.
- The option is available in `chia plotters bladebit cudaplot`. The BladeBit that Chia installs is the same version as the [standalone release](https://github.com/Chia-Network/bladebit/).
- The mode needs a temporary directory. Set `tmp_dir`; `tmp_dir2` defaults to the same directory if you leave it out.
- Linux only. BladeBit exits with an error if you use `disk-16` on Windows.
- BladeBit turns off direct I/O for the temporary directories in this mode. Plots created this way appear to work, but more testing is still needed.
- Be sure to check all plots created with this option with [`chia plots check`](/reference-client/cli-reference/plots-cli#plots-check), as they could be invalid even if the plotter appeared to succeed.

:::

:::info

Computers with at least 256 GB of system memory should not use either the `disk-128` or `disk-16` options.
They should also not use `tmp_dir` or `tmp_dir2`.
In this case, plotting will be performed entirely in memory.

Computers with at least 128 GB of system memory (but less than 256 GB) should use the `disk-128`, `tmp_dir`, and `tmp_dir2` options.
In this case, most of the plotting will be done in memory, and some will be done on disk.

Linux computers with at least 16 GB of system memory (but less than 128 GB) can use the `disk-16`, `tmp_dir`, and `tmp_dir2` options.
However, **do so at your own risk**. (See the above warning for details.)
In this case, as much of the plotting as possible will be done in memory, and the rest will be done on disk.

:::

### `ramplot`

Functionality: Use the BladeBit RAM plotter

Usage: chia plotters bladebit ramplot [OPTIONS]

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                                        |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -r            | --threads                        | INTEGER   | False    | Num threads [Default: 12]                                                                                                      |
| -n            | --count                          | INTEGER   | False    | Number of plots to create [Default: 1]                                                                                         |
| -f            | --farmerkey                      | HEXSTRING | False    | Farmer Public Key (48 bytes) [Default: use the key from the current wallet]                                 |
| -p            | --pool-key                       | HEXSTRING | False    | Pool Public Key (48 bytes) [Default: use the key from the current wallet (self-pooling)] |
| -c            | --contract                       | TEXT      | False    | Pool Contract Address (64 chars) [Default: none]                                                            |
| -i            | --id                             | HEXSTRING | False    | Plot ID, hex encoded [Default: generate a random ID]                                                                           |
| -w            | --warmstart                      | None      | False    | Set to enable warm start [Default: disabled]                                                                                   |
|               | --nonuma                         | None      | False    | Set to disable numa [Default: enabled]                                                                                         |
|               | --no-cpu-affinity                | None      | False    | Set to disable assigning automatic thread affinity [Default: enabled]                                                          |
| -v            | --verbose                        | None      | False    | Set to enable verbose output [Default: disabled]                                                                               |
| -d            | --final_dir | TEXT      | True     | Final directory after plot has been created                                                                                                                                                        |
|               | --compress                       | INTEGER   | False    | Compression level, 0-9 are accepted [Default: 1]                                                                               |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                                       |

<details><summary>Example</summary>

Create one level 7 compressed plot in RAM with the keys from the local keychain:

````mdx-code-block
```bash
chia plotters bladebit ramplot -d /mnt/plots -n 1 --compress 7
```
````

</details>

### `diskplot`

Functionality: Use the BladeBit disk plotter

Usage: chia plotters bladebit diskplot [OPTIONS]

Options:

| Short Command | Long Command                     | Type      | Required | Description                                                                                                                                                                                        |
| :------------ | :------------------------------- | :-------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -r            | --threads                        | INTEGER   | False    | Num threads [Default: 12]                                                                                                      |
| -n            | --count                          | INTEGER   | False    | Number of plots to create [Default: 1]                                                                                         |
| -f            | --farmerkey                      | HEXSTRING | False    | Farmer Public Key (48 bytes) [Default: use the key from the current wallet]                                 |
| -p            | --pool-key                       | HEXSTRING | False    | Pool Public Key (48 bytes) [Default: use the key from the current wallet (self-pooling)] |
| -c            | --contract                       | TEXT      | False    | Pool Contract Address (64 chars) [Default: none]                                                            |
| -i            | --id                             | HEXSTRING | False    | Plot ID, hex encoded [Default: generate a random ID]                                                                           |
| -w            | --warmstart                      | None      | False    | Set to enable warm start [Default: disabled]                                                                                   |
|               | --nonuma                         | None      | False    | Set to disable numa [Default: enabled]                                                                                         |
| -v            | --verbose                        | None      | False    | Set to enable verbose output [Default: disabled]                                                                               |
| -d            | --final_dir | TEXT      | True     | Final directory after plot has been created                                                                                                                                                        |
|               | --no-cpu-affinity                | None      | False    | Set to disable assigning automatic thread affinity [Default: enabled]                                                          |
|               | --cache                          | TEXT      | False    | Size of cache to reserve for I/O, as a number with an optional unit suffix, e.g. `32G` (see below)                                              |
|               | --f1-threads                     | INTEGER   | False    | Override the default thread count (12) for F1 generation                                                                                                                        |
|               | --fp-threads                     | INTEGER   | False    | Override the default thread count (12) for forward propagation                                                                                                                  |
|               | --c-threads                      | INTEGER   | False    | Override the default thread count (12) for C table processing                                                                                                                   |
|               | --p2-threads                     | INTEGER   | False    | Override the default thread count (12) for Phase 2                                                                                                                              |
|               | --p3-threads                     | INTEGER   | False    | Override the default thread count (12) for Phase 3                                                                                                                              |
|               | --alternate                      | None      | False    | Set to halve the temp2 cache size requirements by alternating bucket writing methods between tables                                                                                                |
| -t            | --tmp_dir   | TEXT      | True     | Temporary directory 1 (where most of the plot's temp data will be stored)                                                                                                       |
| -2            | --tmp_dir2  | TEXT      | False    | Temporary directory 2 [Default: same as `tmp_dir`]                                                                             |
| -u            | --buckets                        | INTEGER   | False    | Number of buckets [Default: 256]                                                                                               |
| -m            | --memo                           | HEXSTRING | False    | Memo variable, hex encoded                                                                                                                                                                         |
|               | --no-t1-direct                   | None      | False    | Set to disable direct I/O on the temp 1 directory                                                                                                                                                  |
|               | --no-t2-direct                   | None      | False    | Set to disable direct I/O on the temp 2 directory                                                                                                                                                  |
|               | --compress                       | INTEGER   | False    | Compression level; pass `--compress 0`, see the note below [Default: 1]                                                        |
| -h            | --help                           | None      | False    | Show a help message and exit                                                                                                                                                                       |

`--cache` is passed to BladeBit unchanged, so it is a string, not a number. It takes a whole number with an optional unit suffix: `K`, `M`, `G`, `T`, `P` or `KiB`, `MiB`, `GiB`, `TiB`, `PiB` for powers of 1024, and `KB`, `MB`, `GB`, `TB`, `PB` for powers of 1000. A bare number is bytes. BladeBit's own help suggests about 192 GiB to keep the high-frequency Phase 1 I/O entirely in memory.

Chia sends `--compress` to BladeBit with its default of 1 unless you set it, and BladeBit refuses to create a compressed plot with `diskplot` (it stops with `diskplot is currently disabled for compressed plotting due to a bug.`), so pass `--compress 0`.

<details><summary>Example</summary>

Create one uncompressed plot with a 32 GiB I/O cache, with the keys from the local keychain:

````mdx-code-block
```bash
chia plotters bladebit diskplot -t /mnt/nvme/tmp -d /mnt/plots -n 1 --cache 32G --compress 0
```
````

</details>

### `simulate`

Functionality: Determine your farm's maximum capacity; this command is **only** avaible with the [standalone version](https://github.com/Chia-Network/bladebit/) of BladeBit.

Usage: bladebit simulate [OPTIONS] \<plot_file_path>

Options:

| Short Command | Long Command | Type      | Required | Description                                                                                                                                                                                                                             |
| :------------ | :----------- | :-------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -n            | --iterations | INTEGER   | False    | The number of iterations to run [Default: 100]                                                                                                                      |
| -p            | --parallel   | INTEGER   | False    | The number of instances to run in parallel [Default: 1]                                                                                                             |
| -l            | --lookup     | FLOAT     | False    | Maximum allowed time per proof lookup, in seconds [Default: 8.00]                                                                                   |
| -f            | --filter     | INTEGER   | False    | Plot filter bit count [Default: 512]                                                                                                                                |
|               | --partials   | INTEGER   | False    | Partials per-day simulation [Default: 300]                                                                                                                          |
|               | --power      | FLOAT     | False    | Time in seconds to run power simulation. -n is set automatically in this mode. -n is set automatically in this mode.                                                                    |
| -s            | --size       | TEXT      | False    | Size of farm, e.g. `100TB` (see note). Only used when `--power` is set.                                                                              |
|               | --seed       | HEXSTRING | False    | 64 char hex string to use as a random seed for challenges                                                                                                                                                                               |
|               | --no-cuda    | None      | False    | If set, don't use CUDA for decompression. [Default: not set] [Default: not set] |
| -d            | --device     | INTEGER   | False    | Cuda device index, to be used when more than one device exists [Default: 0]                                                                                         |
| -h            | --help       | None      | False    | Show a help message and exit                                                                                                                                                                                                            |

`--size` takes the same number-plus-suffix format as `--cache` in [`diskplot`](#diskplot) (`TB`, `PiB` and so on).

<details><summary>Example</summary>

Run 100 challenges against a compressed plot, using the CPU for decompression. The plot must be compressed; `simulate` stops with an error on an uncompressed plot:

````mdx-code-block
```bash
bladebit simulate -n 100 --no-cuda <plot_file_path>
```
````

</details>

---

## `drplotter`

Functionality: Use the DrPlotter plotter

Usage: drplotter [plot | verify] [OPTIONS]

### `plot`

Functionality: Plot with the DrPlotter plotter

Usage: drplotter plot [OPTIONS]

Options:

| Short Command | Long Command                                                 | Type    | Required | Description                                                                                                                                                                                                                             |
| :------------ | :----------------------------------------------------------- | :------ | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -h            | --help                                                       | None    | False    | Show a help message and exit                                                                                                                                                                                                            |
| -f            | --farmerkey                                                  | TEXT    | True     | Farmer Public Key (48 bytes, hex encoded)                                                                                                                                                                            |
| -c            | --contractkey                                                | TEXT    | True     | Pool Contract Address (64 chars, hex encoded)                                                                                                                                                                        |
| -d            | --outputDirectory                                            | TEXT    | True     | Final directory after plot has been created                                                                                                                                                                                             |
|               | --compression                                                | TEXT    | False    | Set compression mode. Choose between eco3x (68 bits per proof), or pro4x (49 bits per proof) [Default: eco3x] |
| -i            | --gpu_id                                | INTEGER | False    | GPU ID to use [Default: 0]                                                                                                                                          |
| -n            | --n_to_plot        | INTEGER | False    | Number of plots to create [Default: 0, fills directory]                                                                                                             |
| -L            | --gpu_memory_limit | INTEGER | False    | GPU memory limit in MB [Default: 0 (disabled)]                                                                                                   |
|               | --min_gpu_ram      | None    | False    | Use min gpu ram                                                                                                                                                                                                                         |

### `verify`

Functionality: Verify plots with the DrPlotter plotter

Usage: drplotter verify [OPTIONS]

Options:

| Short Command | Long Command | Type | Required | Description                  |
| :------------ | :----------- | :--- | :------- | :--------------------------- |
| -h            | --help       | None | False    | Show a help message and exit |
| -f            | --file       | TEXT | False    | File to read from            |
| -d            | --directory  | TEXT | False    | Check all files in directory |

---

## `drsolver`

Functionality: Use the DrSolver harvester

Usage: drsolver [OPTIONS]

Options:

| Short Command | Long Command     | Type    | Required | Description                                                                                                                                                          |
| :------------ | :--------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| -h            | --help           | None    | False    | Show a help message and exit                                                                                                                                         |
| -g            | --gpu            | INTEGER | True     | GPU ID to use for solving                                                                                                                                            |
| -v            | --verbose        | None    | False    | Verbose output                                                                                                                                                       |
| -t            | --token          | TEXT    | True     | Client token to use for registration                                                                                                                                 |
|               | --generate-token | None    | False    | Generate a client token                                                                                                                                              |
|               | --drserver-ip    | TEXT    | True     | Your own DrServer, at IP:PORT, e.g. 192.168.0.1:8080 |
|               | --ssl            | BOOLEAN | False    | Use SSL for your solver server [Default: false]                                                  |

---

## `drserver`

Functionality: Use the DrServer harvester

Usage: drserver [OPTIONS]

Options:

| Short Command | Long Command | Type    | Required | Description                  |
| :------------ | :----------- | :------ | :------- | :--------------------------- |
| -h            | --help       | None    | False    | Show a help message and exit |
| -p            | --port       | INTEGER | True     | Server port                  |
| -t            | --token      | TEXT    | True     | Server token                 |
