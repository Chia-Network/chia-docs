---
sidebar_label: ASICs
title: ASICs HW VDF
slug: /reference-client/cli-reference/asic-hwvdf-cli
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

This page documents the command line options of `hw_vdf_client`, the software that drives a Chia VDF ASIC and feeds its proofs to a timelord. The program ships with [chiavdf](https://github.com/Chia-Network/chiavdf); the timelord does not start it, so you start it yourself. See [Timelord Install](/reference-client/install-and-setup/timelord-install) for the setup steps and where starting it fits in.

## Reference

### `hw_vdf_client`

Functionality: Run the ASIC HW VDF software and connect it to a timelord

Usage: `hw_vdf_client [OPTIONS] PORT [N_VDFS]`

`PORT` is required: the port the timelord's `vdf_server` listens on. It has no default of its own; `8000` is the timelord's default port, set by `timelord.vdf_server.port` in `config.yaml`. `N_VDFS` is optional: the number of VDF engines to run, from `1` to `3`, and `3` when omitted. The program has no help option. `--version` prints its version and exits. The program prints its usage text, with the default and the allowed range of most options, when it is started without a port or with an option it does not recognize.

Options:

| Short Command | Long Command             | Type    | Required | Description                                                                                                                                                    |
| :------------ | :----------------------- | :------ | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|               | `--freq`                 | FLOAT   | False    | Set the ASIC frequency in MHz [1100, 200 - 2200]                                                           |
|               | `--voltage`              | FLOAT   | False    | Set the board voltage in volts [0.88, 0.7 - 1.0]           |
|               | `--ip`                   | TEXT    | False    | IP address of the timelord [localhost]                                                                     |
|               | `--device-loc`           | INTEGER | False    | FTDI board location, as printed by `--list` [0: first available]                           |
|               | `--expected-serial`      | TEXT    | False    | Confirm the opened board's identity before configuring it; 1 to 15 printable non-space characters                                                              |
|               | `--vdfs-mask`            | INTEGER | False    | Bit mask of the VDF engines to enable [7, 1 - 7]                                                           |
|               | `--vdf-threads`          | INTEGER | False    | Number of software threads per VDF engine [4, 2 - 64]                                                      |
|               | `--proof-threads`        | INTEGER | False    | Number of proof threads per VDF engine. Must be lower than `--vdf-threads`                                                                     |
|               | `--retain-asic-values`   | None    | False    | Use recent ASIC samples for off-grid proof endpoints                                                                                                           |
|               | `--checkpoint-threshold` | INTEGER | False    | Keep each segment at most N iterations when that fits in 61 checkpoints [1000000, 8000 - 4294967295]       |
|               | `--segment-threads`      | INTEGER | False    | Number of threads that share each proof segment [2, 1 - 8]                                                 |
|               | `--auto-freq-period`     | INTEGER | False    | Auto-adjust the frequency every N seconds [0, 10 - inf]. Off unless given; N is 10 or more |
|               | `--max-freq`             | FLOAT   | False    | Highest frequency in MHz that auto-adjustment may reach. Defaults to the top PLL frequency                                                     |
|               | `--engine-identity`      | None    | False    | Identify physical engines on local client connections. Added in chiavdf 1.2.4                                  |
|               | `--raw-speed`            | None    | False    | Report recent per-engine counter rates on stderr                                                                                                               |
|               | `--live-control`         | None    | False    | Accept TLSET commands over inherited stdin/stdout pipes; enables `--raw-speed`                                                                                 |
|               | `--control-version`      | None    | False    | Print the live-control protocol version and exit                                                                                                               |
|               | `--control-frequencies`  | None    | False    | Print the supported live-control frequencies and exit                                                                                                          |
|               | `--version`              | None    | False    | Print the version and exit                                                                                                                                     |
|               | `--list`                 | None    | False    | List the available devices and exit                                                                                                                            |

Where a description ends in square brackets, they hold the option's default and allowed range as the program's own usage text prints them.

<details><summary>Example</summary>

Run the ASIC software with the default settings against a local timelord on port 8000, using all three VDF engines:

````mdx-code-block
```bash
hw_vdf_client 8000 3
```
````

Response:

````mdx-code-block
```text
2024-04-12T10:32:05.898 Setting frequency to 1100.000000 MHz
2024-04-12T10:32:06.016 Frequency is 1100.000000 MHz
2024-04-12T10:32:06.020 Board voltage is 0.875 V
2024-04-12T10:32:06.020 Setting voltage to 0.880 V
2024-04-12T10:32:06.021 Board voltage is now 0.875 V
2024-04-12T10:32:06.032 Board current is 0.698 A
2024-04-12T10:32:06.043 Board power is 0.610 W
2024-04-12T10:32:06.049 Connecting to 127.0.0.1:8000
2024-04-12T10:32:06.049 VDF 0: Connected to timelord, waiting for challenge
```
````

Run the ASIC software with an initial frequency of 1500 MHz, auto-adjust the frequency every 60 seconds, and connect to a timelord on another machine:

````mdx-code-block
```bash
hw_vdf_client --freq 1500 --auto-freq-period 60 --ip 192.168.0.122 8000 3
```
````

Response:

````mdx-code-block
```text
2024-04-12T10:32:05.898 Setting frequency to 1500.000000 MHz
2024-04-12T10:32:06.016 Frequency is 1500.000000 MHz
2024-04-12T10:32:06.020 Board voltage is 0.875 V
2024-04-12T10:32:06.020 Setting voltage to 0.880 V
2024-04-12T10:32:06.021 Board voltage is now 0.875 V
2024-04-12T10:32:06.032 Board current is 0.698 A
2024-04-12T10:32:06.043 Board power is 0.610 W
2024-04-12T10:32:06.049 Connecting to 192.168.0.122:8000
2024-04-12T10:32:06.049 VDF 0: Connected to timelord, waiting for challenge
```
````

Run the ASIC software against a remote timelord with only one VDF engine, the usual setup for a timelord cluster:

````mdx-code-block
```bash
hw_vdf_client --ip 192.168.0.122 8000 1
```
````

Response:

````mdx-code-block
```text
2024-04-12T10:32:05.898 Setting frequency to 1100.000000 MHz
2024-04-12T10:32:06.016 Frequency is 1100.000000 MHz
2024-04-12T10:32:06.020 Board voltage is 0.875 V
2024-04-12T10:32:06.020 Setting voltage to 0.880 V
2024-04-12T10:32:06.021 Board voltage is now 0.875 V
2024-04-12T10:32:06.032 Board current is 0.698 A
2024-04-12T10:32:06.043 Board power is 0.610 W
2024-04-12T10:32:06.049 Connecting to 192.168.0.122:8000
2024-04-12T10:32:06.049 VDF 0: Connected to timelord, waiting for challenge
```
````

</details>

---

## Troubleshooting a Timelord

For troubleshooting steps please refer to the documentation [here](/reference-client/troubleshooting/timelords).

---

## Timelord support

Join Our [Discord](https://discord.gg/chia) and jump into the #support channel for support

---

## Timelord FAQ

For FAQ please refer to the documentation [here](/reference-client/install-and-setup/timelord-install#timelord-faq).

---
