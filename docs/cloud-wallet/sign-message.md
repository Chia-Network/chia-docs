---
title: Sign and Verify Messages
slug: /cloud-wallet/sign-message
---

This guide shows how to have a Chia Cloud Wallet vault sign a message, share the proof, and verify a proof from another vault.

A vault signs a message off-chain with its spend key, the same way it signs a transaction. The result is a proof that shows the vault signed that exact text. Whoever you share it with can check it on the Cloud Wallet `Verify Message` page with their own Cloud Wallet account. They do not need access to your vault. Nothing is sent to the blockchain, and it costs no fee.

## Prerequisites

- An active [Chia Cloud Wallet](https://vault.chia.net/) account with a vault
- Access to your vault spend key to approve the request: a passkey, or the Chia Signer app on a version that supports message signing (see the note under [Approve the request](#approve-the-request))

## Request a signature

1. Log in to your [Chia Cloud Wallet](https://vault.chia.net/) account and open the vault that should sign.

2. Click the vault's more actions button (`⋯`), then click `Sign Message`:

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/sign-message-01_menu_light.png" alt="Sign Message in the vault's more actions menu" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/sign-message-01_menu_dark.png" alt="Sign Message in the vault's more actions menu" width="100%" className="theme-image-dark"/>
</div>

3. Under `Messages`, enter the text to sign. Your vault signs it exactly as written. To sign more than one message in the same request, click `Add Message`. To drop one, click the trash button next to it.

   Each message must be 1 to 1,024 bytes, and a request holds at most 16 messages.

4. Click `Request Signatures`.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/sign-message-02_form_light.png" alt="Sign Message form with a message entered" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/sign-message-02_form_dark.png" alt="Sign Message form with a message entered" width="100%" className="theme-image-dark"/>
</div>

:::tip

A proof is valid for anyone you share it with, and it has no date. To keep someone from reusing it, include who it is for, a unique code, and an expiration date in the message text.

:::

## Approve the request

The request page, titled `Message Signature`, lists your messages and a `Proof` section. Until you approve, it shows `Waiting for enough of your vault's signers to approve.`

1. Click `Review Request` and approve it with your spend key, the same way you approve a transaction. A passkey vault asks for the passkey on this device. A Signer vault sends the request to the Chia Signer app.

2. The page checks for your approval automatically. Once you approve, the proof appears in the `Proof` section.

To cancel a pending request, click `Delete Request` and confirm. It can no longer be signed. A signed request cannot be deleted, because it is your vault's record of a signature it gave.

The request also shows in the vault's activity while it waits and after it is signed.

:::note

A Chia Signer app version without message signing cannot show the messages in a message request and offers to sign it blind instead. If you approve there anyway, Cloud Wallet rejects the approval with the error `This version of the Chia Signer app does not support message signing. Update the app to sign this request.` The request stays pending, so update the app and approve it again.

:::

## Share the proof

When the proof is ready, the `Proof` section shows it as text that starts with `vaultsig1`. Use the buttons below it:

- `Copy Proof` copies the proof to your clipboard.
- `Download Proof` saves it as a text file named `vault-message-proof-<request ID>.txt`.
- `Verify a Proof` opens the verification page.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/sign-message-03_proof_light.png" alt="Message Signature page with the finished proof" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/sign-message-03_proof_dark.png" alt="Message Signature page with the finished proof" width="100%" className="theme-image-dark"/>
</div>

Send the proof to whoever asked for the signature.

## Verify a proof

Checking a proof needs a Cloud Wallet account, but not access to the vault that signed it. Any account can check a proof from any vault.

1. Log in to your [Chia Cloud Wallet](https://vault.chia.net/) account and open [vault.chia.net/verify-message](https://vault.chia.net/verify-message). The `Verify Message` page has no menu entry. From one of your own request pages, `Verify a Proof` opens it too.

2. Paste the proof under `Proof` and click `Verify`.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/sign-message-04_verify_light.png" alt="Verify Message page with the result of a proof" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/sign-message-04_verify_dark.png" alt="Verify Message page with the result of a proof" width="100%" className="theme-image-dark"/>
</div>

The `Result` section shows the vault's `Vault Launcher ID`, the signed messages, and one of these messages:

- `The vault signed these messages with its current signers.` The proof is valid and the vault's keys have not changed since. You can rely on it.
- `These signatures are from signers the vault has since replaced.` The proof is valid, but nothing in it shows when it was made. A key the vault no longer uses could still make one like it, so it does not prove the vault signed.
- `The signatures are valid, but the signers they belong to were never seen for this vault.` Do not trust the proof. Anyone can make a valid proof for a vault they invented.
- `This proof is not valid:` followed by a reason. The proof is damaged, incomplete, or was not signed by the custody it reveals.

Treat a proof as signed by the vault only when the result says it was signed with its current signers. While a timelocked recovery of a vault is in progress, its earlier proofs show as signed by replaced signers until that recovery is canceled. See [Recovery](/cloud-wallet/recovery).
