---
sidebar_label: Technical Details
title: Technical Details
slug: /chia-blockchain/consensus/proof-of-space-2.0/new-proof-technical-details
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

:::note

This information was updated on December 2, 2026. It summarizes the current draft of [CHIP-48](https://github.com/Chia-Network/chips/pull/160), which is still under review. Everything on this page is subject to change; refer to the CHIP for the latest information.

:::

## Plot size

Only k28 plots are supported. A plot stores only its sorted proof fragments, so each plot is about 0.92 GiB. Plots are created in groups of up to 65,536 plots; see [Plotting Requirements](/chia-blockchain/consensus/proof-of-space-2.0/new-proof-plotting-requirements).

## Proof layout

For a given 32-byte plot ID, a full proof is a chain of 16 sub-proofs of 8 x-values each:

```
Proof 1  = x1,  x2,  ..., x8       (x ∈ [0, 2^k))
Proof 2  = x9,  x10, ..., x16
...
Proof 16 = x121, x122, ..., x128
```

Together with the plot's parameters, a proof is made up of:

| Field            | Size                                      |
| :--------------- | :---------------------------------------- |
| x-values         | 128 values of 28 bits                     |
| Strength         | 8 bits                                    |
| Plot index       | 16 bits                                   |
| Collection index | 8 bits                                    |
| Total            | 3,616 bits (452 bytes) |

For the full specification, see the ProofValidator in the reference implementation, [pos2-chip](https://github.com/Chia-Network/pos2-chip).
