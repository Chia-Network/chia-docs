---
sidebar_label: Timeline
title: Timeline
slug: /chia-blockchain/consensus/proof-of-space-2.0/new-proof-timeline
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

:::note

This information was updated on December 2, 2026.
For the latest information, refer to [CHIP-49](https://github.com/Chia-Network/chips/pull/161).

:::

This table gives a _rough_ timeline of what to expect with the new format. We will know the exact timeline (to within a few days) when we enter the locked in period.

| Time frame                                                                          | Name                    | Begins when                             | Ends when                               | Description                                                                                                                                                                                                                                                                                        |
| :---------------------------------------------------------------------------------- | :---------------------- | :-------------------------------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1H 2024 - <br/> Chia 3.0 release (TBD)           | Proposal <br/> period   | New format <br/> announced              | Chia 3.0 <br/> released | \* [CHIP-48](https://github.com/Chia-Network/chips/pull/160) and [CHIP-49](https://github.com/Chia-Network/chips/pull/161) released <br/> \* Feedback welcome                                                                                                                                      |
| Chia 3.0 release - <br/> Activation height (TBD) | Locked in <br/> period  | Chia 3.0 <br/> released | Hard fork <br/> activated               | \* CHIPs are finalized <br/> \* Farmers must upgrade to 3.0 <br/> \* Only old plots are valid                                                                                                                                                                                      |
| Activation - <br/> 256 days later (TBD)                          | Replotting <br/> period | Hard fork <br/> activated               | Old format <br/> becomes invalid        | \* New plots become valid <br/> \* Old plots remain valid, but after the first epoch (about one day) their chance to win falls by 1/256 (about 0.4%) per epoch, reaching zero 256 epochs after activation <br/> \* Replot during this period |
| After <br/> replotting period                                                       | A new era               | Old format <br/> becomes invalid        | -                                       | \* Only new plots are valid                                                                                                                                                                                                                                                                        |

## Phase-out of old plots

Under the current CHIP-49 draft, the phase-out is measured in epochs of 4608 blocks (about one day each), counted from the fork's activation using the height of the previous transaction block. Old plots keep their full chance to win during the first epoch after activation. Their chance then falls linearly, as shown below, until no old proof is valid from 256 epochs (4608 x 256 = 1,179,648 blocks) after activation. New plots count in full from activation. The activation height has not been set yet.

| Epochs since activation                             | Win probability factor for old plots                |
| :-------------------------------------------------- | :-------------------------------------------------- |
| 0                                                   | 1.000                               |
| 1                                                   | 0.996                               |
| 2                                                   | 0.992                               |
| 3                                                   | 0.988                               |
| ... | ... |
| 254                                                 | 0.008                               |
| 255                                                 | 0.004                               |
| 256                                                 | 0.000                               |
