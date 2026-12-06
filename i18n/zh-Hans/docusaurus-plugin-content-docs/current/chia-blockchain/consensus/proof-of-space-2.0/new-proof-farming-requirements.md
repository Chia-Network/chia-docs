---
sidebar_label: Farming Requirements
title: Farming Requirements
slug: /chia-blockchain/consensus/proof-of-space-2.0/new-proof-farming-requirements
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

:::note

This information was updated on December 2, 2026.

:::

## Proof Solving Times

After a sufficiently high-quality Quality String is found, the solver reconstructs the full 128 x-values for network verification. Solve time depends on the maximum plot strength in the farm. The Pi5 solves a k=28 proof in under 8 seconds at strengths up to +4.

| Strength | Raspberry Pi 5                         | M3 Pro                                                               | Ryzen 9 9950X                                                       |
| -------- | -------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------- |
| base     | ~4.3 s | ~340 ms                                              | ~220 ms                                             |
| +1       | ~4.5 s | ~370 ms                                              | ~240 ms                                             |
| +2       | ~4.9 s | ~450 ms                                              | ~280 ms                                             |
| +3       | ~5.7 s | ~660 ms                                              | ~400 ms                                             |
| +4       | ~7.3 s | ~1.1 s                               | ~615 ms                                             |
| +5       | ~10 s                  | ~1.9 s                               | ~1.1 s                              |
| +6       | ~17 s                  | ~3.7 s                               | ~1.9 s                              |
| +7       | ~30 s                  | ~7.3 s                               | ~3.7 s                              |
| +8       | —                                      | ~14.5 s                              | ~7.3 s                              |
| +n       | —                                      | ~2^(n−8) × 14.5 s | ~2^(n−8) × 7.3 s |

Strengths +5 and above are capped at effective plot filter 8192 until the scheduled filter adjustments take effect.

At activation the maximum allowed strength will be 8 (`+6`). The `+7`, `+8` and `+n` rows are for reference only: plots above the maximum strength are invalid until the base filter is reduced.

:::note
See the [reference code](https://github.com/Chia-Network/pos2-chip) for benchmarking your own system on the Solver.
:::

#### HDD Activity

HDD activity depends on plot grouping, plot strength, and disk capacity. The table below assumes 10 ms random access and 250 MB/s sequential read. Higher plot strength increases the Effective Plot Filter proportionally, reducing average load.

| Disk Capacity | Strength (eff. plot filter) | Group Size | Max load/challenge                      | Avg load                                | Bandwidth/day                            |
| ------------- | -------------------------------------------------------------- | ---------- | --------------------------------------- | --------------------------------------- | ---------------------------------------- |
| 5 TB          | base (512)                                  | 1          | ~8.96%  | ~4.19%  | ~85 MB                   |
| 5 TB          | base (512)                                  | 16         | ~1.71%  | ~0.26%  | ~84 MB                   |
| 5 TB          | +1 (1024)                                   | 16         | ~1.28%  | ~0.13%  | ~44 MB                   |
| 5 TB          | +2 (2048)                                   | 16         | ~0.85%  | ~0.06%  | ~20 MB                   |
| 5 TB          | +3 (4096)                                   | 16         | ~0.85%  | ~0.03%  | ~9 MB                    |
| 20 TB         | base (512)                                  | 1          | ~26.46% | ~16.90% | ~343 MB                  |
| 20 TB         | base (512)                                  | 2          | ~15.79% | ~8.45%  | ~343 MB                  |
| 20 TB         | base (512)                                  | 16         | ~4.70%  | ~1.03%  | ~333 MB                  |
| 20 TB         | base (512)                                  | 32         | ~3.00%  | ~0.54%  | ~347 MB                  |
| 20 TB         | base (512)                                  | 64         | ~1.72%  | ~0.26%  | ~337 MB                  |
| 20 TB         | base (512)                                  | 100        | ~1.29%  | ~0.17%  | ~335 MB                  |
| 20 TB         | base (512)                                  | 1000       | ~0.93%  | ~0.02%  | ~303 MB                  |
| 100 TB        | base (512)                                  | 32         | ~7.28%  | ~2.64%  | ~1.71 GB |
| 100 TB        | base (512)                                  | 64         | ~4.29%  | ~1.30%  | ~1.67 GB |
| 100 TB        | base (512)                                  | 100        | ~3.88%  | ~0.85%  | ~1.71 GB |
| 100 TB        | base (512)                                  | 1000       | ~0.93%  | ~0.09%  | ~1.72 GB |

Plots in a group can be assigned a collection index, `collection_index` (up to 256; the protocol and code call this field `meta_group`). The effective plot filter guarantees that grouped plots from different collections never pass the same challenge, reducing peak load toward the average. For example, 202 collections × 100 grouped plots = 20,200 plots, where peak load converges to ~0.09%.

Total daily bandwidth is low, so even large group counts can be read well within the challenge response window.

To estimate HDD activity for your own setup, use `./analytics simdiskusage` in the [reference code](https://github.com/Chia-Network/pos2-chip).

#### Harvester Farm Size Support

Chaining Proof Fragments at challenge time is the primary CPU cost. The table below shows single-thread Pi5 limits (conservative, since the Pi5 has 4 threads and other harvester tasks are comparatively light).

| CPU               | Avg Plot Strength | Supported Farm Size (PiB)                                         |
| ----------------- | ----------------- | ------------------------------------------------------------------------------------ |
| Pi5 single-thread | base              | 1.2                                                                  |
| Pi5 single-thread | +1                | 2.4                                                                  |
| Pi5 single-thread | +2                | 4.8                                                                  |
| Pi5 single-thread | +3                | 9.6                                                                  |
| Pi5 single-thread | +4                | 19.2                                                                 |
| Pi5 single-thread | +n                | 1.2 × 2^n (capped by effective plot filter at +4) |
