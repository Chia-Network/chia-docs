---
title: FAQ
slug: /cloud-wallet/faq
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Cloud Wallet

### What is the Chia Cloud Wallet?

The Cloud Wallet is a platform for interacting with the Chia blockchain. Assets are stored in vaults, in an app that is always synced with the blockchain. This makes it easy for newcomers to get started with Chia; it also provides a secure custody solution. Developers can build on it with the [Cloud Wallet API](/cloud-wallet/developer-api).

### Is the Chia Cloud Wallet available for mainnet?

Yes, the Chia Cloud Wallet was released on 10/29/2025 and can be accessed [here](https://vault.chia.net).
The testnet version of the Chia Cloud Wallet can be accessed [here](https://vault.chiatest.net/).

### How can I obtain some TXCH for testnet11?

Visit either our [official faucet site](https://testnet11-faucet.chia.net) or a [community-run faucet](https://txchfaucet.com), and enter your txch address. You should receive some funds for testing within a few minutes.

### How do I get started with the Cloud Wallet?

For mainnet visit the [Mainnet Cloud Wallet website](https://vault.chia.net) and sign up for a free account.
For testnet visit the [Testnet Cloud Wallet website](https://vault.chiatest.net) and sign up for a free account.
You can refer to our [Getting Started Guide](/cloud-wallet/getting-started) for help setting up your account.

### How is the Cloud Wallet different from other wallets?

The Cloud Wallet comes with several advantages versus existing wallets that support Chia assets:

- CNI runs several dedicated nodes to support the wallet. This means that the wallet is always synced.

- Cloud Wallet assets are secured in a vault instead of with a single BLS key. Vaults are described in detail below, but their primary advantage is that they use multiple keys, which makes them more secure than single-key wallets.

- Cloud Wallet vaults can be secured with either a passkey or with the Chia Signer app, which is described in detail below.

### Will the Cloud Wallet replace the reference wallet?

It depends on your use case. The Cloud Wallet will not be used for Chia farming, so farmers will continue to use the reference wallet for creating plots, as well as for farming. Other users might want to migrate to the Cloud Wallet at some point.

### What if I don't want my Cloud Wallet to connect to Chia's nodes?

For maximum trustless usage, we will eventually support syncing your Cloud Wallet against a node of your choosing. However, we haven't implemented this feature yet.

### What is a passkey?

A passkey provides a way to log onto websites and apps without a username and password. It also can be used for signing digital transactions. There are many locations and devices where you can save a passkey, for example in a hardware key such as a [Yubico](https://www.yubico.com) Yubikey, in a password manager such as [1Password](https://1password.com), or in your OS keychain. [This article](https://www.pcmag.com/explainers/passwordless-authentication-what-it-is-and-why-you-need-it-asap) gives a good overview of what passkeys are and how you can use them.

### How does the Cloud Wallet use passkeys?

Two ways: as a replacement for logging in with your email and password, and as a vault signer.

### What if I lose my login passkey?

Click `Trouble logging in?` on the login page. The first screen, `Lost your passkey?`, asks you to try a few things before you reset anything, because the passkey is often still on another device:

1. **Check your other devices.** A passkey made on an iPhone, iPad or Mac is usually on every device signed in to the same Apple Account. One made in Android or Chrome follows your Google Account. One made with Windows Hello stays on the Windows PC where you made it.
2. **Check your password managers.** Any password manager you use, such as 1Password, Bitwarden or Dashlane, may hold it.
3. **Log in on that device.** Open the Cloud Wallet there and choose `Log in`.

If you cannot find it anywhere, click `I can't find it on any device`. The `Before you reset` screen explains what a reset does: once you set a new account passkey, every passkey you have now stops working for login. Select the checkbox that starts `I understand`, enter your email and click `Send reset code`. Enter the 6-digit code from the email (use `Resend` if it did not arrive or has expired), then click `Set new passkey` and save the new passkey somewhere you will find it again, such as iCloud Keychain, Google Password Manager, Windows Hello or 1Password. If the password manager you pick already holds one of your passkeys, the browser refuses to save another one and the app offers `Log in` (try the passkey it found first) or `Save somewhere else`. Nothing is reset until the new passkey is saved.

If you think someone else has your passkey, use the `Think someone else has your passkey? Reset now` link on the first screen to go straight to the reset.

**If a vault used that passkey as its spend key**, read the warning on the `Before you reset` screen carefully. A new login passkey only gets you back into your account. It cannot approve transactions from a vault that used the old passkey, because the vault is bound to the old key on the blockchain. After the reset, the old passkey is kept in your account as archived rather than deleted: it appears under `Settings` > `Keys` with a `Login Removed` label, and the vault's recovery settings still name it as the spend key. If a synced copy of it still exists in a password manager or on another device, that copy can still sign for the vault, and you can use it for [Instant Recovery](/cloud-wallet/recovery/#instant-recovery) to move the vault to a new spend key. If the old passkey is gone for good, use [Timelocked Recovery](/cloud-wallet/recovery/#timelocked-recovery) with the vault's recovery key, then wait out the vault's recovery clawback before completing it. If you have lost both the passkey and the recovery key, the vault cannot be recovered.

A login passkey that no vault uses is archived too, with an `Archived` label. It is hidden from `Settings` > `Keys` until you turn on `Show archived`.

### What is a vault?

A vault is a new way to custody your assets on Chia's blockchain. Instead of securing your XCH, CATs, NFTs, etc with a single key, a vault uses multiple keys and more advanced custody rules. The current iteration of Chia vaults have two keys, one for signing transactions (either a passkey or a hardware key from the Chia Signer app), and one for recovery purposes (a BLS key).

### What is the advantage of using a vault instead of a wallet?

The Chia reference wallet currently only uses a single key. If this key is lost or stolen, then all of the funds custodied in the wallet will also be lost or stolen. By using Chia vaults, users can feel confident that their funds will remain secure even if one of their keys is lost, and often (as discussed below) if it is stolen.

### Why do I see “Your vault is being minted, the address will be available soon.” after I create a vault?

A vault needs to be created on the blockchain after you click the “Create” button. We have set up a faucet to handle this automatically. However, it does take a few minutes for the on-chain transaction to be processed. You should receive an address within five minutes.

### Can I import an existing wallet into the Cloud Wallet by entering a seed phrase?

Not at the moment. Currently the Cloud Wallet only supports vaults. We may add support for BLS wallets, but we haven't made that decision yet.

### How is signing different with the Chia vault than with the reference wallet?

In the reference wallet, the key used for signing transactions is located on the same device as the wallet. While this setup is still possible when using vaults, it is also possible to keep your signer on a separate device. By separating your vault from its signer, the Cloud Wallet presents a more secure self-custody solution than existing Chia-based wallets.

### What plans will exist for the Cloud Wallet, and how much will they cost?

We plan to release three tiers with the Cloud Wallet:

- Free Tier (currently available, albeit in beta form). It includes vaults with a single key for spending and a single key for recovery. The free tier will provide easy onboarding for new users, and will offer a more secure solution than what exists in most of the industry.
- Pro Tier (coming soon). It will include support for multisig vaults, as well as some advanced trading tools. This will be the perfect solution for individuals and small groups who want to share custody, as well as for high-frequency traders. It will be available for a monthly fee.
- Enterprise Tier (coming soon). It will provide custody, management, and support solutions for large enterprises.

### Are you planning to improve upon the existing vault technology?

Yes. With the current setup, the `Free` tier's single-signature vaults use the same underlying Chialisp as the multisig vaults from the `Pro` and `Enterprise` tiers. The only difference is that the Cloud Wallet GUI enforces single-signature signing and recovery for `Free` tier vaults. Longer term, we plan to introduce vaults with significantly more flexibility, which will be useful for end users and large enterprises alike. Stay tuned…

### Where can I go for support?

Open your account menu and choose `Support` to create and track tickets in the Cloud Wallet. See the [In App Support](/cloud-wallet/in-app-support) guide for details.

### Where can I report a bug?

Create a ticket with the `Bug Report` type from the Support screen. See [In App Support](/cloud-wallet/in-app-support).

If you discover any security issues, you can file a report on our [bug bounty site](https://hackerone.com/chia_network). Thanks for your help!

### Why is the `Add Vault` button disabled? {#why-is-the-add-vault-button-disabled-after-i-create-my-first-vault}

The `Free` plan lets you create more than one vault, up to its vault limit. Once your organization reaches that limit, the `Add Vault` button is disabled and shows the tooltip `Upgrade your plan to create more vaults`. The `Pro` and `Enterprise` plans are coming soon. Contact [hello@chia.net](mailto:hello@chia.net) to learn more.

### Why did my vault balance change before my transaction confirmed?

Your vault's total balance already reflects transactions you have submitted from the Cloud Wallet that are still waiting in the mempool. When you send XCH or tokens, the total drops right away, and a payment to your vault from another Cloud Wallet vault is added as soon as it is submitted, unless it was sent with a clawback, which is added once the clawback window ends or the sender finalizes it early. Payments from wallets outside the Cloud Wallet are added once they confirm on-chain. Offers are the exception: the total does not change for an offer until the offer settles on-chain.

The `Spendable` balance below the total counts only confirmed coins that are not locked by a pending transaction or reserved by an open offer, so it can be lower than the total until those transactions confirm. See [Coin Management](/cloud-wallet/coin-management) to inspect the coins behind both numbers.

### Can I restore a vault from its configuration file?

Yes. On the vaults page, open `Create Vault` and choose `Restore Vault from Config` (if you have no vaults yet, click `Restore` on the `Restore Vault from Config` card instead), give the vault a name, upload the vault's configuration file, click `Continue`, and sign a one-time challenge with one of the vault's keys. This works for a vault from an account you deleted, or one created in another account that no longer holds it. Restoring does not change the vault's keys, so without the spend key you can restore the vault but cannot send funds until you complete a [recovery](/cloud-wallet/recovery). See [Restore Vault](/cloud-wallet/tooltips#restore-vault).

### What is a Launcher ID?

The permanent on-chain ID of your vault, shown as `0x` plus 64 hexadecimal characters. It never changes, even after a recovery or an upgrade, and you should not send funds to it. See [Launcher ID](/cloud-wallet/tooltips#launcher-id).

### What is the vault configuration file?

A JSON backup of your vault's setup (public keys, launcher ID and recovery settings), named `vault-config-<vault name>.json`, that you need to restore the vault. It holds no private keys, so it cannot move funds on its own. Download a new copy after each recovery. See [Vault Config](/cloud-wallet/tooltips#vault-config).

### How do I change the time zone used in the app and in my emails? {#how-do-i-change-the-time-zone-used-in-my-emails}

Open your account settings and use the `Time Zone` card. Choose `Automatic` to follow the time zone of the device you are using (the card shows that zone, for example `Madrid (UTC+01:00)`), or choose `Choose a Time Zone` and pick a specific one to keep the same zone on every device. Then press `Save`; `Time zone saved` confirms it.

Dates and times shown in the app, including transaction and activity lists and the date filters and date pickers (which count days in this zone), and in your emails, including watchtower alert and digest emails, use this zone. A saved change applies right away, without reloading the page.

With `Automatic`, the app saves the zone of the browser you are using whenever it changes. If a saved zone is not known to your browser, the app shows times in the browser's zone instead.

### How do I change the date format used in the app and in my emails?

Open your account settings and use the `Date Format` card, below the `Time Zone` card. Choose `Automatic` to follow the date format of the browser you are using (the card shows an example, such as `8/19/2026` for a US English browser), or choose `Choose a Date Format` and pick one of nine formats to keep the same format on every device. Each format is shown as 19 August of the current year: `19/08/2026`, `19/8/26`, `8/19/26`, `8/19/2026`, `19.08.2026`, `19-08-2026`, `2026/8/19`, `2026.08.19` and `2026-08-19`. Then press `Save`; `Date format saved` confirms it.

Dates in the app and in your emails use this format. A chosen format replaces every date in the app, including ones that would otherwise spell out the month; times keep your browser's style. With `Automatic`, emails use the date format of the browser you last used the app in.

## Recovery

For a conceptual overview of Instant Recovery and timelocked recovery, see the [Recovery](/cloud-wallet/recovery) guide.

### What happens if I lose my spend key?

You can use your recovery key to swap out the lost key for a new one.

### What happens if my spend key is stolen? Will all of my funds be stolen?

It depends. For example, the Chia Signer app recommends using biometric authentication such as a fingerprint or face ID. With this setup, if a thief steals your phone, they will not be able to access the Chia Signer app, and thus your funds will remain secure. You can procure a new smartphone and initiate the recovery process in order to restore your funds.

However, the current setup is not secure against wrench attacks, where the thief forces you to use your biometrics to sign a transaction to steal all of your funds. Our upcoming multisig solution will be secure against such attacks, as will our longer-term custody solution.

### What happens if I lose my recovery key?

If you still have your spend key, use [Instant Recovery](/cloud-wallet/recovery/#instant-recovery) to set a new recovery key in a single on-chain step. You confirm the change and sign with your current spend key, with no recovery clawback wait. See the [Recovery](/cloud-wallet/recovery) guide for context. If you have lost both your spend key and any usable backup of your recovery phrase, you cannot regain access to the vault.

### What happens if my recovery key is stolen? Will all of my funds be stolen?

A recovery key can only be used for recovering a vault. If this key is stolen, the thief will not immediately be able to steal your funds. However, they will likely attempt to recover your vault. In this case, the watchtower will send you an email notifying you that your vault is now in recovery mode. The recovery can only be completed after a preset timer has expired. Until then, you can cancel the recovery with your spend key during the clawback window. After you cancel, use [Instant Recovery](/cloud-wallet/recovery/#instant-recovery) to rotate your compromised recovery key to a new one so the stolen material no longer works. (You can still move funds to a new vault if you prefer, but Instant Recovery is the direct way to fix the keys on your existing vault.)

### If I initiate a recovery, and wait for the clawback timer to expire, and then someone steals my recovery key, can the thief swap my keys for theirs without having to re-initiate a recovery?

No. When you initiate the recovery, you lock in the new keys. The only way to change them is to cancel the recovery and re-initiate it. After the timer expires, the only two options are 1) complete the recovery with exactly the keys you entered, or 2) cancel the recovery and start over. If the thief only has your recovery key, then there is no option to change the keys without waiting for the recovery clawback timer to expire.

### What is Instant Recovery?

Instant Recovery lets you rekey your vault immediately using your current spend key: you can change your spend key, recovery key, recovery timelock, or any combination of those, in one confirmed transaction, without waiting for the recovery clawback timer. Common reasons include getting a new phone (Chia Signer keys cannot be copied off the old device), replacing a lost recovery phrase while you still can sign, or rotating a compromised recovery key after you cancel a malicious timelocked recovery. Details: [Recovery](/cloud-wallet/recovery).

### Can I recover an upgraded vault without the Cloud Wallet?

Yes, after the vault upgrade has confirmed. The upgrade keeps your keys and publishes an on-chain recovery hint. [Chia Vault Recover](https://github.com/Chia-Network/chia-vault-recover) or another compatible wallet can read that hint and recover the vault from your 24-word recovery phrase. A vault can be restored into the Cloud Wallet from its configuration file; see [Restore Vault](/cloud-wallet/tooltips#restore-vault). Importing a vault into a different wallet, or using a different tool to perform wallet operations, can remove your access to that vault in the Cloud Wallet.

### When should I use Instant Recovery vs Timelocked Recovery?

If you still have your spend key, use Instant Recovery. If you cannot use your spend key anymore but you do have your recovery phrase (recovery key), use Timelocked Recovery and wait for the clawback period before completing recovery. See [Recovery](/cloud-wallet/recovery).

### Can I use Instant Recovery to change just my recovery key (or just my timelock) without changing my spend key?

Yes. During Instant Recovery you can update any combination of spend key, recovery key, and recovery timelock. You are not required to rotate everything at once.

### What happens if someone initiates a malicious recovery on my vault?

You receive an email alert. If you still have your spend key and the malicious actor is using timelocked recovery, log into the Chia Cloud Wallet to cancel recovery during the clawback window using your spend key, then use [Instant Recovery](/cloud-wallet/recovery/#instant-recovery) to set a new recovery key so the attacker’s copy of the old recovery material cannot be used again. Note - if the attacker has gained access to your spend key they can use instant recovery to rekey both the spend and recovery key in which there is nothing you nor we at Chia Network, Inc. can do to recover the vault or stop the attacker. See [Recovery](/cloud-wallet/recovery).

## Watchtowers

### What is a watchtower?

In a Web3 context, a watchtower is a program that monitors a blockchain for events, and takes action when they occur. The first Chia watchtower looks for attempted vault recoveries. When such a recovery is initiated, the watchtower emails the owner of the vault that is being recovered. If the recovery attempt is legitimate, the owner doesn't need to take any action. However, if the recovery is malicious, then the owner can cancel it.

### Which events does the watchtower email me about? {#what-other-types-of-watchtower-will-you-develop}

Recovery alerts (recovery initiated, completed, aborted or rolled back, and recovery clawback timelocks expiring) are always sent. In addition, the watchtower can tell you about these events on your vault, by email and in the app's notification inbox:

- Transfers received
- Farming rewards
- Clawbacks received or finalized
- Offers accepted, canceled or expired
- Outgoing spends from the vault
- NFT royalties received
- Tokens revoked
- Large spend: a spend from the vault that goes over a limit you set

For a large spend alert, you set one or more limits (up to 20). Each limit is an amount above zero in XCH, USD or a token. The alert stays off until you save at least one valid limit. It is always sent immediately, never in a digest you choose; only the hourly email limit described below can hold it for the daily digest. See [Large spend alert thresholds](#how-do-i-set-large-spend-limits) for where to set the limits and the rules they follow.

The vault setup wizard turns on every activity alert on its **Notification Preferences** step, with immediate delivery, except for large spend, which starts off. Until you choose otherwise in **Notification Settings**, your vault's **Email** column follows those wizard settings, so a vault that kept the defaults is emailed right away about everything but large spends. Under **All Vaults**, where the wizard's settings do not apply, only tokens revoked starts on and the other alerts are off. In the app's inbox, every alert starts on except farming rewards and NFT royalties. Recovery alerts read **Always** in both columns: they reach every vault, including one with no saved notification settings. You change them in **Notification Settings**, where related alerts share a row: for example, **Outgoing Spend** covers funds sent, large spends and tokens revoked, so those three are set together. See [How do I choose which alerts I get, and whether by email or in the app?](#how-do-i-choose-which-alerts-i-get-and-whether-by-email-or-in-the-app). Transfers received, outgoing spends, clawbacks finalized, NFT royalties received, farming rewards received, and offers accepted, canceled or expired can be sent as they happen, or batched into a daily, weekly or monthly digest email. Recovery alerts, received clawbacks, large spend alerts and tokens revoked alerts are always sent as they happen, subject only to the hourly limit below.

Emails go to your account's email address and to any verified additional email addresses on your account. If more than five immediate emails about the same kind of alert on one vault are sent within an hour, the rest wait for the daily digest. This limit applies to every alert, including recovery alerts, received clawbacks, large spends and tokens revoked, which are otherwise always sent as they happen.

A digest email lists the activity for each vault in the period. The vault's name appears in the email body, and in the subject when the digest covers a single vault, so you can tell which vault an alert is about if you have more than one.

Digests are sent at 9:00 AM in your time zone (daily every day, weekly on Mondays, monthly on the 1st). If your account has no usable time zone, they are sent at 9:00 AM Pacific Time (America/Los_Angeles). See [How do I change the time zone used in my emails?](#how-do-i-change-the-time-zone-used-in-my-emails).

We plan to deploy watchtowers to notify users of transactions that were affected by a blockchain re-org. We may implement watchtowers for further events in the future.

### How do I choose which alerts I get, and whether by email or in the app?

Open **Notifications** and choose the **Settings** tab, or open your vault, click the more actions button (`⋯`) and choose **Notification Settings**. The vault's **Settings** page keeps a **Watchtower Notifications** card; its notice, **Alerts Moved to Notification Settings**, has an **Open Notification Settings** link.

The page, **What Shows Up in Your Inbox and Email**, lists each kind of notification in a row with two columns:

- **In-App**: a switch for the notification inbox in the app.
- **Email**: a menu with **Off**, **Immediate**, **Daily**, **Weekly** and **Monthly**. Alerts that cannot be batched into a digest offer only Off and Immediate.

Vault alerts sit under a **Watchtower** heading, grouped as Security, Outbound and Inbound. **Account Security** and **Vault Recovery** read **Always** in both columns and cannot be turned off.

Some rows combine related alerts. **Outgoing Spend** covers funds sent, large spends and tokens revoked. **Clawback Received or Finalized** covers both clawback alerts, and **Farming Rewards and NFT Royalties** covers both of those. Choosing **Off** for a row's email turns off every email in the row, including the alerts that are always sent right away (large spends, revoked tokens and clawbacks received). Choosing a digest batches the alerts that allow it; the right-away alerts in the row are still emailed immediately, and the row says so. The menu reflects the alerts that can be batched, so a row can read **Off** while a right-away alert in it is still emailed; the row then notes it, for example "Revoked tokens are emailed right away", and choosing **Off** turns that off too.

The **Vault** menu at the top of the page shows **All Vaults** and your vault. Choices made under **All Vaults** are your defaults. Pick your vault to set a row differently for it: the row then shows a **Set for** badge with the vault's name, and **Same as All Vaults** goes back to the default. With your vault picked, the Outgoing Spend row also shows the vault's large spend limits, with **Add Limits** or **Edit Limits** to change them.

Changes are saved as you make them.

### Large spend alert thresholds {#how-do-i-set-large-spend-limits}

Each large spend limit is a threshold for the alert: a spend above it still goes through, and you are told about it. Limits do not block or cap spending. They belong to the vault rather than to your account, so everyone who gets the vault's alerts shares them. They stay saved if you set the **Outgoing Spend** row's email to **Off** in **Notification Settings**: the emails stop, and start again with the same limits once you choose another option.

You can set the limits when you create the vault, or at any time afterwards:

- **When creating the vault.** On the **Notification Preferences** step, turn on the **Large Spend** switch. The **Alert When a Spend Is More Than** rows appear below it, with one empty row to start. Fill in a row, click **Add Threshold** for another, and click a row's trash icon to remove it; the step keeps at least one row while the switch is on. The limits are saved with the vault when you click **Create Vault**. Leaving the switch off creates the vault without the alert.
- **On an existing vault.** Open **Notification Settings** (see [How do I choose which alerts I get, and whether by email or in the app?](#how-do-i-choose-which-alerts-i-get-and-whether-by-email-or-in-the-app) for where to find it) and pick your vault in the **Vault** menu. The **Outgoing Spend** row then shows the vault's limits in a line, such as `A spend counts as large over 100 XCH or $5,000 in XCH`, or `No large spend limits set`, with an **Add Limits** or **Edit Limits** link if you can change the vault. The link opens the **Large Spend Limits** dialog, which lists the current limits as rows: **Add Threshold** adds a row, and a row's trash icon removes it; here every row can be removed. Unlike the rest of the page, nothing in the dialog is saved until you click **Save**, and **Cancel** discards your changes. Saving the first limit turns the large spend alert on, and saving with no rows left turns it off. The limits are not shown under **All Vaults**.

Each row is an amount and a unit, and follows these rules:

- The unit is `XCH` (`TXCH` on testnet), `USD (XCH only)`, or a token from your token list, shown by its ticker. The token list is the one on your account **Settings** page, on its **Token Details** tab. It holds a set of common Chia tokens, every token you have [issued](/cloud-wallet/tokens#create-a-token) with the symbol you gave it, and every other token you have received, which that page looks for each time it opens. So a token you were sent that is not a common one joins the unit list only after you have opened that tab once. A received token with no ticker appears in the unit list with an empty name until you give it one; see [Custom name and ticker](/cloud-wallet/tokens#custom-name-and-ticker) in the Tokens guide for adding a token's name and ticker by hand. A USD limit applies to XCH spends only and is compared with the value of the XCH in US dollars.
- Each unit can be used once, so a unit that is already in a row cannot be chosen for another. There can be up to 20 rows.
- An amount must be above zero. A row that is empty or zero shows `Enter an amount above zero.`
- Decimal places are capped per unit: 2 for USD, 12 for XCH and 3 for a token. Over the cap, the row shows `Use at most N decimal places.`
- Only the assets you list are checked. A spend of any other asset never counts as large.
- A row with an error blocks saving until you fix or remove it. In the dialog, **Save** then shows `Fix the amounts marked above.`

### Will I be told if an issuer revokes my tokens?

Yes. If the issuer of a revocable token revokes tokens held in your vault, the watchtower emails you right away. The email names the vault, the asset and amount, the issuer's address, the time, and the reason the issuer gave, if any. Contact the issuer for more information about the revocation.

This alert is on unless you turn it off: the vault setup wizard turns it on, and under **All Vaults** it is on with no choice saved. It is part of the **Outgoing Spend** row in **Notification Settings**: setting that row's email to **Off** stops these emails, even when the row already reads **Off** for the alerts it can batch, and choosing any other option turns them back on, sent right away. It is always sent immediately, never in a digest you choose; only the hourly email limit can hold it for the daily digest (see [Which events does the watchtower email me about?](#what-other-types-of-watchtower-will-you-develop)). See [Tokens](/cloud-wallet/tokens) for how revocable tokens work.

### Can I develop my own watchtower?

Yes! The Chia blockchain is a public ledger, so anyone can build software to monitor it. We may open-source some of our watchtower code as well, which would make it easier for community members to create custom watchtowers for their own needs.

## Logging in and account security

You log in to the Cloud Wallet with a passkey. This section covers how long a login lasts, the `Confirm It's You` prompt that protects changes to your account, the `Sessions` list that shows where you are logged in, and the emails you get about logins and changes to your account.

### Why does the Cloud Wallet ask me to Confirm It's You?

Changes to how you log in, or to what your account can do, need a login within the last 15 minutes. This includes your passkeys, your login email and additional email addresses, the `Session Duration` setting, deleting your account, linking the Chia Signer app, connected applications and OAuth app registrations, API keys, logging out sessions, and turning `Stay Logged In` on. If your last login or confirmation is older than that, the `Confirm It's You` dialog opens with the text `To continue, confirm it's you.` and a `Use Passkey` button.

Confirm with the passkey you log in with. Closing the dialog cancels the change, and nothing is saved. After you confirm, the app sends the change you started again by itself, so you do not need to repeat it. The one exception is adding a passkey in a browser that needs a fresh click: the app shows `Add the passkey again to finish`, and you choose `Add a Passkey` again.

If the dialog says this account has no passkey that can confirm it's you, log out and choose `Trouble logging in?` on the login page to set up a new passkey, as described in [What if I lose my login passkey?](#what-if-i-lose-my-login-passkey). If your passkey is not on the device you are using, the dialog tells you to log out and log back in to continue.

Applications connected through OAuth never see this prompt. Their sessions are refused these operations instead. See [App Integration (OAuth)](/cloud-wallet/app-integration).

### How long do I stay logged in?

A login ends after 15 minutes without activity. To change this, open your account settings and use the `Session Duration` card; the minimum is 5 minutes.

To stay logged in on a device you own, open `Settings`, select the `Security` tab and turn on the `Stay Logged In` switch. Its description reads `Keeps you logged in on this device, so you won't need to log in each time. Turn off on a shared computer.` A remembered login lasts 7 days without use and survives closing the browser. Turning the switch on asks you to confirm it's you; turning it off does not.

After you log in on the same device more than once in a week, the `Stay Logged In on This Device?` dialog also offers this, on the vaults screen or after you approve a signature request. Choose `Stay Logged In` to remember the login, or `Not Now`. `Not Now` stops the offer on this device for a week. Each later `Not Now` stops it for twice as long as the one before, up to 180 days.

The login page has no keep-me-signed-in checkbox. The switch and the dialog are the only way to stay logged in.

### How do I see where I'm logged in and log out other devices?

Open `Settings`, select the `Security` tab and find the `Sessions` card. It lists every browser and device logged in to your account, with these columns:

- `Device`: the browser and operating system. A `Remembered` badge marks a login kept by `Stay Logged In`.
- `Signed In From`: the IP address the login came from.
- `Logged In`: when the login happened.
- `Last Active`: when the session was last used. A session used in the last hour shows `Within the hour`.
- `Actions`: a `This Device` badge marks the session you are using. Every other row has a `Log Out` button.

`Log Out` on a row opens the `Log Out Session` confirmation; the device will need to log in again. `Log Out Other Sessions` at the bottom of the card logs out every session except this one. Both ask you to confirm it's you if your last login is older than 15 minutes. Logging out a session also disconnects the applications connected from it, so they need to reconnect. To log out the device you are using, log out from your account menu.

If you do not recognize a session, log it out, then reset your login from `Trouble logging in?` on the login page and contact support. A login reset also signs out every other session on your account.

### Which emails will I get about changes to my account?

The Cloud Wallet emails you when your passkeys, login email or additional email addresses change, and when someone logs in from a new device. These emails go to your login email and to each verified additional email address on your account. They are always sent and cannot be turned off, and they are not part of your watchtower notification settings. The time in each email uses your account's time zone (see [How do I change the time zone used in my emails?](#how-do-i-change-the-time-zone-used-in-my-emails)).

- `New device login to your account`: someone logged in from a browser or device you have not used before. The email lists the browser, the operating system, the login method, an approximate location when one is known, the IP address and the time. A device is recognized by a browser cookie, so a browser that cleared its cookies or a private window counts as a new device. Your first login ever, before any device is on record, sends no email. If you do not recognize the login, open the `Sessions` card under `Settings` > `Security` and log that device out, then follow the steps in the next question.
- `New passkey added to your account`: a passkey was added, with its name, its provider when known, and the time. If the passkey came from a login reset, the email says it replaced every other passkey on your account.
- `Passkey Removed from Your Account`: a passkey was removed and can no longer be used to log in, with its name, its provider when known, and the time.
- `Your Login Email Was Changed`: your login email changed, with the old and new address and the time. It goes to both addresses. You now log in with the new address.

You also get `Additional email address added`, `Additional email address changed` or `Additional email address removed` when an additional email address on your account changes (a removed or replaced address gets it too).

### What should I do if I get a security email I did not expect?

1. Reset your login from `Trouble logging in?` on the login page. Verify your email, then set up a new passkey. The new passkey replaces every other passkey on the account, and the reset signs you out everywhere else.
2. Log in and review your passkeys under `Settings` > `Keys`. Remove any you do not recognize.
3. Check the `Sessions` card under `Settings` > `Security` and use `Log Out Other Sessions`.
4. Contact support from the account menu. See [In App Support](/cloud-wallet/in-app-support).

## Chia Signer

### What is the Chia Signer app?

The Chia Signer app turns your smartphone into a hardware wallet. The app uses **hardware-protected storage** on your phone (Secure Enclave on iOS; hardware-backed keystore / StrongBox on supported Android devices, the Android app is in **beta**) to create a vault spend key. This key cannot be removed from the device, so a thief would need to gain physical access to your phone in order to steal it.

Download **iOS** from the [App Store](https://apps.apple.com/app/chia-signer/id6504493785). **Android** is in **beta** on [Google Play](https://play.google.com/store/apps/details?id=net.chia.android.signer).

:::info

Currently, in order to use the Chia Signer app, you will need two separate devices:

1. A computer or phone to access your vault
2. A smartphone (iOS, or Android in beta) with the Chia Signer app installed

You cannot use both the Cloud Wallet and the Chia Signer app on the same device yet. However, we do intend to enable this functionality in a future release.

:::

### Is the Chia Signer app available for both Android and iOS?

Yes.

**iOS:** [App Store](https://apps.apple.com/app/chia-signer/id6504493785).

**Android** (beta): [Google Play](https://play.google.com/store/apps/details?id=net.chia.android.signer).

### On which iOS devices is the Chia Signer app supported?

See the [App Store listing](https://apps.apple.com/app/chia-signer/id6504493785) for the current minimum OS version and device compatibility. In general, the app targets **iOS 15 or later** on devices with a **Secure Enclave**.

### On which Android devices is the Chia Signer app supported?

The Android app is in **beta**. Supported devices and OS requirements are shown on the [Google Play listing](https://play.google.com/store/apps/details?id=net.chia.android.signer). The Play Store is the most up-to-date source for compatibility.

### Is it safe to install the Chia Signer app on a second-hand device?

Yes -- just be sure to **factory reset** the device first so any prior owner's data and keys are wiped. For **iOS**, see [Apple's support site](https://support.apple.com/guide/iphone/iph7a2a9399b/ios). For **Android**, see [Google's guide to resetting your device](https://support.google.com/android/answer/6088915).

### Does the Chia Signer app use blind signing?

No, but it doesn't use clear signing yet, either. The user is shown the details of the transaction before signing it. This info is significantly more detailed than what can be seen on the small screens of most hardware wallets. However, the end user needs to trust that CNI's servers have not been compromised, so it also isn't clear signing. The light amount of trust required should be sufficient for most users. However, for users who want to sign large transfers with the Chia Signer app, we plan to develop true clear signing in the future.

### Can I use the Chia Signer app to sign into my Cloud Wallet account?

No, the Chia Signer app is only for signing transactions. You will need to use either a password or a passkey to sign into your Cloud Wallet account.

### Can I use the same phone as a signer for multiple vaults or accounts?

Yes. The Chia Signer app is quite flexible. It supports multiple hardware keys within the app, as well as using a hardware key as a signer for multiple Cloud Wallet accounts and vaults.

However, you should still consider your security posture before reusing a hardware key. For example, if you want to use a single key for two separate accounts, both of which you control, then this is generally safe. On the other hand, if you want to share one Chia Signer device between multiple people, then this requires a high degree of trust between all parties.

In general, as more vaults, Cloud Wallet accounts, hardware keys, and software keys are being added to the same Chia Signer device, the security of that device decreases. Always consider the risk of your phone being lost or stolen, along with the consequences if that were to happen.

## Security and privacy

### Does Chia Network have access to my vault keys, or can CNI recover my vault if I lose them?

**No.** Chia Network, Inc. (CNI) does **not** have access to your vault’s **spend keys** or **recovery keys**. Those credentials stay with you—on your devices, with your passkey provider, or wherever you stored your recovery material—and are not held by CNI in a form that would let us sign transactions or recovery on your behalf.

If you permanently lose access to **both** your spend key and your recovery key (including any usable backup of your recovery phrase), **CNI cannot recover your keys or restore access to your vault**. Self-custody means there is no master key or back door; only someone who holds the required keys can spend or complete recovery.

### Will CNI be able to freeze and/or confiscate my assets?

No. CNI won't custody any of your assets, so it won't have the ability to freeze or confiscate them. If the Cloud Wallet website were forcibly shut down, you would still have the ability to spend your assets because you would still be in control of the keys associated with your vault. However, the infrastructure to accomplish this would need to be rebuilt.

### What risks do end users take regarding CNI's control of the Cloud Wallet website?

One of the advantages of using vaults is that their spend keys are not directly accessible to the website or its APIs.

The two risks for Cloud Wallet end users are:

1. CNI can be forced to turn over metadata to various law enforcement. However, we don't save much metadata beyond what is already available on the blockchain.
2. An attacker could set up a man-in-the-middle attack when you are signing a transaction. The amount of trust required when using the Signer app is already minimal. In the future, we will enable full clear signing, as well as the ability to run the Cloud Wallet against your own full node in order to mitigate this attack vector.

### Do vaults always use the same address?

Currently, yes. This is a departure from the reference wallet, which uses a new address for each transaction. The reason vaults always use the same address is because they are singletons -- the vault itself authorizes the spend of coins under its control. This is a different approach from the reference wallet, which uses a BLS key to derive its addresses.

Users must carefully consider the privacy (and therefore security) implications of reusing an address. When the address doesn't change, it becomes easier to put together a historical record of transactions. Vaults that hold significant value could therefore be targeted with physical attacks, as explained in [a Bitcoin wiki](https://en.bitcoin.it/wiki/Address_reuse).

Future versions of vaults will have additional security such as multisigs and time locks to mitigate the risk of physical attacks.

In addition, in the future we plan to support vaults with multiple receive addresses. Stay tuned for more info on that topic.

### Will the Chia Signer app be open source?

Yes

## Buy XCH

### Who can use Buy XCH?

Buy XCH is currently available for users with US based, ACH-enabled bank accounts compatible with Stripe's payment system. We are working to expand to other regions.

### How does the Buy XCH Process work?

Securely link your bank account and complete a purchase in the Cloud Wallet. A clawback transaction appears in your vault immediately for the purchased XCH. A day or so after the payment is initiated, the funds will leave your bank. Once your payment settles (usually within seven business days) the clawback transaction is finalized and your XCH is ready to spend.

### Why do I see a “pending” transaction in my vault?

XCH purchase transactions use Chia’s Clawback 2.0 feature ensuring that if your bank payment does not clear, the transaction can be safely reversed. Unlike a send you submit from the Cloud Wallet, which your total balance reflects right away, the purchased XCH is not added to your vault's balance until the clawback is finalized or its window ends.

### What does “Finalizing“ a Clawback Transaction mean?

Unlike the original implementation of Clawbacks, Clawback 2.0 lets the sender finalize a transaction early, immediately releasing the funds to the recipient. This is used in Buy XCH when your bank payment clears, and you can also finalize early on an XCH send that used clawback. See [Send Clawback](/cloud-wallet/send-clawback).

### What are the purchase limits for Buy XCH?

Users currently have a minimum purchase limit of \$25. Limits help keep the system stable and secure during rollout.

## Transaction export

### How do I export my transaction history?

Open the transaction list of a vault or of a single token and select `Export` next to the filters.

In the `Export Transactions` dialog:

1. If the list has a filter other than its time range, or is the list of one token, choose `What to Export`: `Current View` (the transactions that match your filters) or `All Transactions` (every transaction in the vault).
2. Choose a `Period`: `All Time`, `Last 7 Days`, `Last 30 Days`, `Last 90 Days`, `Last 12 Months`, `This Year (2026)`, `Last Year (2025)` (the current and previous calendar years), or `Custom Range` with a `From` and `To` date. The period is preset to your list's time range. Days and years in the period count in [the time zone the app uses](#how-do-i-change-the-time-zone-used-in-my-emails), while the timestamps in the file are in UTC.
3. Select `Export CSV`.

The file is prepared in the background, whatever the size of the vault. A message tells you when it's ready, and you can download it from `Recent Exports` in the same dialog. A file stays available for 7 days, and only the person who requested an export can download it.

### What does the exported file contain?

The file holds the transactions the list would show for the filters you chose, with one row for each asset that changed, so a swap has a row for each asset. Pinned transactions appear in date order instead of at the top, and transactions created after you requested the export are left out. The columns are `Transaction ID`, `Created (UTC)`, `Confirmed (UTC)`, `Type`, `Status`, `Direction`, `Asset`, `Asset ID`, `Amount` and `Fee (XCH)`. The fee is on a transaction's first row only. Amounts are signed, and a CAT amount is in token units, not mojos.

### Why can't I start another export?

To keep the service responsive, each vault allows one export in progress per user. Asking again for the same filters within an hour returns the file you already exported, and you can make up to 10 exports per vault in any 24 hours. If you reach the limit, the message says when you can try again.
