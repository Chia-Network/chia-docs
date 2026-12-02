---
sidebar_label: Technical Overview
title: Technical Overview
slug: /chia-blockchain/consensus/proof-of-space-2.0/new-proof-technical-overview
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

:::note

This information was updated on December 2, 2026. It summarizes the current draft of [CHIP-48](https://github.com/Chia-Network/chips/pull/160), which is still under review. Everything on this page is subject to change; refer to the CHIP for the latest information.

:::

The new Proof of Space (PoS2) is built around five innovations:

1. **Proof fragments and quality strings**: a plot stores bit-dropped, encrypted _proof fragments_. A challenge's quality string is built from a chain of these fragments, and the full proof is only reconstructed for winning proofs. This makes compression expensive while letting a Raspberry Pi 5-class CPU harvest.
2. **Single-table data access**: all of a plot's proof fragments are stored as one sorted table, so a challenge lookup needs four random reads, each followed by a sequential read.
3. **Grouped plot filter**: plots are grouped, and a whole group passes the plot filter together, with look-ahead so that disks have time to wake up.
4. **Tunable matching**: a compute- and memory-bound matching algorithm whose difficulty can be tuned, while proofs stay fast to validate.
5. **Effective plot filter based on plot strength**: each plot has a _strength_ that sets how much work it takes to create and how often it passes the filter.

## From challenge to proof

1. The challenge must pass the plot group's effective plot filter, which depends on the plot's strength, group ID and collection index.
2. For each passing group, the challenge selects four ranged sets of proof fragments.
3. The chaining filter builds chains of 16 proof fragments by rotating through the four sets. Each complete chain is a quality string; a challenge can have zero or more.
4. Each quality string is checked against the block difficulty (or the pool's partial difficulty).
5. For a winning quality string, the proof fragments are decrypted into a partial proof, and the solver reconstructs the full proof: 128 x-values of 28 bits each, plus a few parameters. The network can validate this proof quickly.

See [Technical Details](/chia-blockchain/consensus/proof-of-space-2.0/new-proof-technical-details) for the proof layout.
