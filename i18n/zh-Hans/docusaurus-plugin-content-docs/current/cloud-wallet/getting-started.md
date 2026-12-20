---
title: Getting Started
slug: /cloud-wallet/getting-started
---

Set up a Chia Cloud Wallet at [vault.chia.net](https://vault.chia.net/). You will create an account, then a vault to hold your XCH. It takes a few minutes.

## Create an account

1. Click **Sign Up**.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-01_login_light.png" alt="Chia Cloud Wallet login page with Sign Up" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-01_login_dark.png" alt="Chia Cloud Wallet login page with Sign Up" width="100%" className="theme-image-dark"/>
</div>

2. Choose the **Free** plan, enter your email, and click **Continue**. Pro and Enterprise are not available yet.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-02_signup_light.png" alt="Choose a plan and enter an email" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-02_signup_dark.png" alt="Choose a plan and enter an email" width="100%" className="theme-image-dark"/>
</div>

3. Enter the 6-digit code sent to your email and click **Verify**.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-03_verify_email_light.png" alt="Verify your email with a 6-digit code" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-03_verify_email_dark.png" alt="Verify your email with a 6-digit code" width="100%" className="theme-image-dark"/>
</div>

4. Enter your name, name the passkey, and click **Set New Passkey**. This passkey is how you sign in. The Chia Signer app cannot be used as the login passkey.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-04_passkey_light.png" alt="Set a name and a login passkey" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-04_passkey_dark.png" alt="Set a name and a login passkey" width="100%" className="theme-image-dark"/>
</div>

A login ends after 15 minutes without activity. On a device you own, you can turn on **Stay Logged In** under **Settings** > **Security** to stay logged in for 7 days without use. Changes to your passkeys or email may ask you to confirm it's you, and you get an email about each one. See `Logging in and account security` in the [FAQ](/cloud-wallet/faq).

## Create a vault

1. On **Add Your First Vault**, click **Create** on **Single Signature Vault**.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-05_add_vault_light.png" alt="Add your first vault" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-05_add_vault_dark.png" alt="Add your first vault" width="100%" className="theme-image-dark"/>
</div>

2. On **Setup Keys**, name the vault. This one step holds the spend key, the recovery key and the **Recovery Clawback** as separate cards, so you set all of them before you click **Next**.

3. In the spend key card, choose a spend key. **App (Hardware Key)** is the usual choice. On the same device, use **Link via Chia Signer App**. On another device, scan the QR code. Create the key in the Signer app first. See [Chia Signer](/chia-signer/getting-started).

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-06_create_vault_light.png" alt="Name the vault and link a Chia Signer spend key" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-06_create_vault_dark.png" alt="Name the vault and link a Chia Signer spend key" width="100%" className="theme-image-dark"/>
</div>

Use **Passkey** only if you do not have an iPhone or Android phone. Choose an existing passkey on this device or **Add a New Passkey**. If you pick your login passkey, losing it affects both signing in and signing transactions: a login reset gives you a new account passkey, but the vault stays bound to the old one and must be recovered, with its recovery key unless a synced copy of the old passkey still exists. See [What if I lose my login passkey?](/cloud-wallet/faq#what-if-i-lose-my-login-passkey) in the FAQ.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-06_passkey_spend_light.png" alt="Passkey selected as the vault spend key" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-06_passkey_spend_dark.png" alt="Passkey selected as the vault spend key" width="100%" className="theme-image-dark"/>
</div>

4. In the **Recovery Key** card, choose the key used to recover the vault if you lose your spend key. The tab starts as **App (Software key)** when you chose a Chia Signer spend key and that option is available, and as **Recovery Phrase** otherwise. Once you pick a tab or link a recovery key yourself, changing the spend key no longer changes it. **App (Software key)** keeps it in the Chia Signer app; its QR code appears once the spend key is linked. With **Recovery Phrase**, write down the 24 words, in order, and store them somewhere safe. Chia does not keep a copy, and the words are only shown once. You need them to recover the vault. See [Recovery](/cloud-wallet/recovery).

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-08_recovery_phrase_light.png" alt="24-word recovery phrase and the recovery clawback" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-08_recovery_phrase_dark.png" alt="24-word recovery phrase and the recovery clawback" width="100%" className="theme-image-dark"/>
</div>

5. In the **Recovery Clawback** card below it, set how long you have to cancel a recovery if your recovery key is stolen. The default, 12 hours, is fine for most people. Details are in [Recovery](/cloud-wallet/recovery). Click **Next** below the cards. If a key is not linked yet, a message tells you which one to finish first.

6. If you chose a recovery phrase, enter the highlighted words to confirm it, check the box, and click **Next**.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-10_verify_phrase_light.png" alt="Verify the recovery phrase before creating the vault" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-10_verify_phrase_dark.png" alt="Verify the recovery phrase before creating the vault" width="100%" className="theme-image-dark"/>
</div>

7. On **Notification Preferences**, leave **Watchtower Notifications** on so you get an email about activity on the vault, such as transfers, spends, and clawbacks. The switch and delivery frequency for each alert are on the same screen. **Large Spend** starts off: to be alerted when a single spend goes over an amount you choose, turn it on and enter the amount and its unit (XCH, USD or a token). You can add or change these limits later in **Notification Settings**; see [Large spend alert thresholds](/cloud-wallet/faq#how-do-i-set-large-spend-limits). Add another email address when you can. See [Watchtowers](/cloud-wallet/faq#watchtowers). Click **Create Vault**.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-07_watchtower_light.png" alt="Watchtower notifications on Notification Preferences" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-07_watchtower_dark.png" alt="Watchtower notifications on Notification Preferences" width="100%" className="theme-image-dark"/>
</div>

8. The vault is minted in about a minute or two. The receive address appears when that finishes.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/getting-started-11_vault_created_light.png" alt="New vault while the receive address is being minted" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/getting-started-11_vault_created_dark.png" alt="New vault while the receive address is being minted" width="100%" className="theme-image-dark"/>
</div>

To buy XCH into this vault, see [Buy XCH](/cloud-wallet/buy-xch).

## Sending funds

Open the vault and click **Send XCH**. Enter the destination, amount, and an optional fee, then sign with the vault spend key. A passkey vault asks for the passkey on this device. A Signer vault sends a signature request to the Chia Signer app. Confirm the details match, then approve.

- Clawback on a send: [Send Clawback](/cloud-wallet/send-clawback)
- Saved recipients: [Address Book](/cloud-wallet/address-book)
- CATs and other assets: [Tokens](/cloud-wallet/tokens)
- Lost spend key or phrase: [Recovery](/cloud-wallet/recovery)
- Help inside the app: [In App Support](/cloud-wallet/in-app-support)
- Signer setup and signing: [Chia Signer](/chia-signer/getting-started)
- Common questions: [FAQ](/cloud-wallet/faq)

## Settings

The **Settings** link is at the bottom of the left sidebar. It opens your account settings, with one tab per area:

- **Account**: your display name and email address, plus the **Time Zone** and **Date Format** cards. See [How do I change the time zone?](/cloud-wallet/faq#how-do-i-change-the-time-zone-used-in-my-emails) and [How do I change the date format?](/cloud-wallet/faq#how-do-i-change-the-date-format-used-in-the-app-and-in-my-emails).
- **Security**: whether to stay logged in on this device, and the list of your login sessions.
- **Keys**: the passkeys and Chia Signer app keys registered to your account.
- **OAuth Apps**: the third-party applications you have connected, with their permissions. See [Manage connected applications](/cloud-wallet/app-integration#manage-connected-applications). Where app registration is available, organization administrators also see a `Built by Your Organization` view here, where they register their own applications. See [App Integration (OAuth)](/cloud-wallet/app-integration).
- **Token Details**: a display name, symbol and image for the tokens you hold. See [Custom name and ticker](/cloud-wallet/tokens#custom-name-and-ticker).
- **API Keys**: keys for your own scripts and services. See [Cloud Wallet API](/cloud-wallet/developer-api).

## Using testnet

Developers can try Cloud Wallet with testnet TXCH at [vault.chiatest.net](https://vault.chiatest.net/). Account and vault setup work the same way as on mainnet. After the vault is created, request TXCH from the [official faucet](https://testnet11-faucet.chia.net/) or the [community faucet](https://txchfaucet.com/) using the vault's receive address. Funds usually arrive within a few minutes.
