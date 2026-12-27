---
title: Vault Upgrade
slug: /cloud-wallet/vault-upgrade
---

As of September 24, 2026, every new Cloud Wallet vault is created with the current vault protections already applied and does not need this upgrade. If your vault was created before then, open it and follow the **Upgrade Your Vault** prompt on the vault balance screen.

Upgrade as soon as you see that prompt. Until you do, the vault is still on an older version. It does not publish the on-chain recovery hint, so another wallet cannot recover it if you cannot use the Cloud Wallet. The upgrade keeps your spend key, recovery key, and recovery clawback. You sign once with your current spend key, the Cloud Wallet covers the fee, and the vault updates as soon as the transaction confirms.

## What the upgrade changes

The Cloud Wallet builds the upgrade as a single transaction from your vault's current configuration. It uses the same on-chain path as [Instant Recovery](/cloud-wallet/recovery#instant-recovery): your spend key signs it and the recovery timelock is not applied. Your spend key, recovery key, and recovery clawback cannot change in this transaction. The vault is locked while the transaction settles, like a normal recovery, and unlocks fully upgraded.

The upgraded vault must recreate its singleton on every spend. A spend cannot melt the vault or replace it with a different coin.

The same transaction publishes a [CHIP-0043](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0043.md) recovery hint on the vault singleton. The hint contains the public custody key, the public recovery key, and the clawback duration. It does not contain your recovery phrase, and it does not contain Cloud Wallet account or user identifiers. That hint is what lets you recover the vault outside the Cloud Wallet.

## Who sees the prompt

The **Upgrade Your Vault** banner appears at the top of the vault balance screen when the vault is still on an older version and you can recover it. It appears whether the spend key is a passkey or a Chia Signer key and whether the recovery key is a recovery phrase or a Chia Signer key. Vaults created on the current version never show it.

Only someone who can recover the vault sees the banner, because the upgrade is a recovery transaction. If the vault's more actions menu (`⋯`) does not offer **Recover Vault**, the banner is not shown to you either, even when the vault is on an older version.

If you have more than one vault, each vault that is still on an older version shows its own banner. Upgrade each vault separately; upgrading one does not change the others.

The banner is not shown while a recovery is in progress, and it disappears once the vault is on the current version.

## Upgrade your vault

1. Log in to the [Cloud Wallet](https://vault.chia.net/) and open the vault.
2. On the vault balance screen, select **Upgrade Your Vault**. The **Upgrade Vault** page opens.
3. Read **What to Expect** on the **Upgrade Your Vault** card: **Sign with Your Spend Key**, **Transaction Settlement**, and **You're All Set**. There is nothing to review or change. Your spend key, recovery key, and recovery clawback stay as they are.

:::warning

If your recovery key is in the Chia Signer app, the page shows **Update Chia Signer Before You Upgrade**. Upgraded vaults need the latest version of Chia Signer to sign recoveries. If automatic updates are turned off on your phone, or you have not updated Chia Signer recently, update it from the [App Store](https://apps.apple.com/us/app/chia-signer/id6504493785) or [Google Play](https://play.google.com/store/apps/details?id=net.chia.android.signer) before you continue.

:::

4. Select **Initiate Vault Upgrade**. The Cloud Wallet creates the upgrade transaction and asks you to sign it with your spend key: a passkey signs in the browser, and a Chia Signer key receives a signature request in the app. The Cloud Wallet covers the transaction fee.
5. Wait for the transaction to confirm. The vault is locked while it settles. After confirmation, the vault unlocks on the current version and the banner no longer appears.

## Recover without the Cloud Wallet

:::warning

Importing vaults into the Cloud Wallet is not supported at this time. Importing a vault into a different wallet, or using a different tool to perform wallet operations, can remove your access to that vault in the Cloud Wallet. Save both new phrases when the app shows them. Chia Network does not store them.

:::

After the upgrade confirms, you can still recover in the Cloud Wallet with [Instant Recovery or Timelocked Recovery](/cloud-wallet/recovery). You can also recover without the Cloud Wallet, using [Chia Vault Recover](https://github.com/Chia-Network/chia-vault-recover) or another compatible wallet. Chia Vault Recover signs with a recovery phrase, so it works for vaults whose recovery key is a recovery phrase, not a Chia Signer key.

Download the app from that repository. The README covers install, the command-line flags, and the macOS Gatekeeper prompt for unsigned binaries.

You need:

- The vault **Receive address** (`xch1…` on mainnet, `txch1…` on testnet11)
- Your **24-word recovery phrase**
- A **new custody mnemonic** (24 words by default). The app can generate a second mnemonic for the new recovery key.

The Chia Vault Recover GUI is three steps: **Look up**, **Start**, and **Finish**.

1. **Look up** pastes the Receive address and reads the on-chain hint. This step does not ask for the recovery phrase.
2. **Start** signs with the recovery phrase and proposes the new custody mnemonic. The vault enters recovery. Anyone who still has the old spend key can cancel during the clawback window.
3. **Finish**, after the clawback window, rekeys the vault to the new custody mnemonic.

You can close the app after Look up or Start. The next launch returns to the step you left.

If Look up cannot find a hint, the vault has not yet been spent with one. When you can still open the vault, send any amount from the vault back to its own Receive address and wait for confirmation, then look up the same address again. The upgrade transaction itself publishes the hint, so a separate self-send is only needed when that spend has not confirmed.
