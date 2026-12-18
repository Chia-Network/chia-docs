---
title: Recovery
slug: /cloud-wallet/recovery
---

In the Cloud Wallet, recovery means rekeying your vault: you change one or more of the vault’s spend key, recovery key, and/or recovery timelock. Recovery does not move your coins to a different vault by itself; it updates which keys and recovery timelock/clawback rules control the vault you already have.

There are two ways to recover a vault: Instant Recovery and Timelocked Recovery. They address different situations depending on whether you still have your spend key.

After you [upgrade your vault](/cloud-wallet/vault-upgrade), the same recovery paths stay available in the Cloud Wallet. The upgrade also publishes an on-chain recovery hint, so you can run timelocked recovery without the Cloud Wallet. See [Recover without the Cloud Wallet](/cloud-wallet/vault-upgrade#recover-without-the-cloud-wallet).

## Instant Recovery

Instant Recovery (also called Instant Rekey) lets you rotate your vault’s spend key, recovery key, and/or recovery timelock immediately, in a single transaction, with no waiting period. You prove you still control the vault by signing with your current spend key. The app asks you to confirm explicitly; nothing runs automatically.

### When to use it

Use Instant Recovery when you still have your spend key and you need to change keys or the timelock without going through timelocked recovery.

Primary use cases:

1. New device. If you use the Chia Signer app, your spend key lives in hardware-backed storage on your phone and cannot be copied to another device. When you get a new phone, you migrate by rekeying. As long as you still have the old device, you can use Instant Recovery to point the vault at keys on the new device.

2. Emergency or compromised recovery key. If someone else gets your recovery material (for example your 24-word phrase) and starts a timelocked recovery, they must wait for the recovery clawback timer to expire. You will receive an email alert for the attempted recovery. You cancel that recovery with your spend key during the clawback window, then use Instant Recovery to set a new recovery key so the compromised recovery key is no longer valid.

3. Lost recovery key. If you still have your spend key but never backed up your recovery phrase (or lost it), you are not stuck forever: use Instant Recovery to install a new recovery key without waiting.

### Requirements

You must still possess the vault’s current spend key. Instant Recovery is not available if the spend key is lost, stolen in a way you cannot use, or otherwise inaccessible. In those cases you use Timelocked Recovery with your recovery key (if you have it).

### How it works (high level)

You choose the new spend key, recovery key, and/or timelock values the vault should use next. You confirm the action in the app. You sign the rekey transaction with your existing spend key. After the transaction confirms on-chain, the vault is updated immediately. There is no clawback wait for this path.

## Timelocked Recovery

Timelocked Recovery is for when you no longer have access to your spend key, for example if your phone is lost or damaged and you cannot sign with the Signer key anymore.

### What you need

Your recovery key (for example your 24-word recovery phrase for a BLS recovery key).

### What to expect

You initiate recovery with the recovery key and propose the new keys/timelock. The vault enforces a recovery clawback period before the recovery can be completed. During that window, anyone who still has the old spend key can cancel the recovery. After the timer expires, you complete recovery with the keys you locked in when you started (you cannot silently swap to different keys mid-flight without going through the rules described in the [FAQ](/cloud-wallet/faq#recovery)).

:::warning

If you lose both your spend key and your recovery key (with no usable backup), no recovery path can restore the vault. Chia Network does not hold copies of your keys.

:::

## Start a recovery in the Cloud Wallet

1. Open the vault, click the more actions button (`⋯`), then click `Recover Vault`.

2. The first step, `Setup New Keys`, starts by asking only for the recovery type: click `Choose Instant Recovery` or `Choose Timelocked Recovery`. The recovery clawback and reason cards appear below the key cards once you have chosen. Both `Choose` buttons stay disabled while the vault has a pending transaction (one that is waiting for a signature or waiting in the mempool), with the reason `This vault currently has a pending transaction. Please wait for it to settle before initiating a recovery.` Wait for it to settle, or cancel the unsigned transaction or offer, then try again.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/recovery-01_options_light.png" alt="Recover Vault page with Instant Recovery and Timelocked Recovery" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/recovery-01_options_dark.png" alt="Recover Vault page with Instant Recovery and Timelocked Recovery" width="100%" className="theme-image-dark"/>
</div>

If you choose Timelocked Recovery and your recovery key is a passkey or a Chia Signer key, the app first checks that key on a card titled `Passkey Recovery`, `App (Hardware Key) Recovery` or `App (Software Key) Recovery`, still within the `Setup New Keys` step. This check only concerns the key: it does not ask for the clawback or the reason. Instant Recovery, and a Timelocked Recovery with a recovery phrase key, skip this check and go straight to the key cards. Use `Change` on the card at the top to pick the other recovery type instead.

3. Still on `Setup New Keys`, choose for the `Spend Key` and the `Recovery Key` whether to keep the current one or turn on `Create new`. Below the key cards, set the `New Recovery Clawback` (days, hours, minutes; the app recommends at least 12 hours) and, optionally, a `Recovery Reason` of up to 500 characters. If you click `Change` to switch the type, the app keeps the clawback and reason you entered.

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/recovery-02_instant_light.png" alt="Instant Recovery: Setup New Keys with spend key, recovery key, recovery clawback, and reason" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/recovery-02_instant_dark.png" alt="Instant Recovery: Setup New Keys with spend key, recovery key, recovery clawback, and reason" width="100%" className="theme-image-dark"/>
</div>

Timelocked Recovery uses the same `Setup New Keys` step:

<div style={{ textAlign: 'left', marginBottom: '1rem' }}>
  <img src="/img/cloud-wallet/recovery-03_timelocked_light.png" alt="Timelocked Recovery: Setup New Keys" width="100%" className="theme-image-light"/>
  <img src="/img/cloud-wallet/recovery-03_timelocked_dark.png" alt="Timelocked Recovery: Setup New Keys" width="100%" className="theme-image-dark"/>
</div>

4. Click `Next`, check `Review & Start Recovery`, and sign: Instant Recovery with your current spend key, Timelocked Recovery with your recovery key.

## Activity during a recovery

While a recovery is pending (an Instant Recovery waiting to confirm, or a Timelocked Recovery in its clawback window or waiting to complete), the vault is read-only. Opening the vault takes you to its recovery page, which shows `Vault in Recovery` and warns that the vault can continue to receive funds but cannot send them until the recovery is completed or canceled. On the vault's asset pages, `Send` and `Create Offer` are disabled with `Action not available while in recovery`, and any new transaction or offer from the vault is rejected with `This vault has a recovery in progress. Wait for it to settle, or cancel it, before creating another transaction.`

Two actions are still allowed:

- Cancelling the recovery with `Cancel Recovery` during the recovery clawback window.
- Clawing back a transfer you sent earlier with a clawback window, so the window is not missed while the recovery runs. See [Send Clawback](/cloud-wallet/send-clawback#when-a-clawback-has-to-wait).

The block lifts when the recovery completes or its cancellation settles. The vault's first transaction after a recovery must then settle before it can run another transaction or offer; see [Pending transactions and open offers](/cloud-wallet/offers#pending-transactions-and-open-offers).

## Which should I use?

| Situation                                                                          | Path                                                                                                                                                                                                                                                   |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| You still have your spend key                                                      | Instant Recovery: fast rekey, no clawback wait for the rekey itself.                                                                                                                                                                                   |
| You lost your spend key (or cannot use it)                                         | Timelocked Recovery: use your recovery phrase and wait for the clawback period before completing recovery.                                                                                                                                             |
| Your recovery key is compromised                                                   | Cancel any pending timelocked recovery with your spend key during the clawback window, then Instant Recovery to rotate to a new recovery key.                                                                                                          |
| You cannot or do not want to use the Cloud Wallet, and the vault has been upgraded | Recovery with [Chia Vault Recover](https://github.com/Chia-Network/chia-vault-recover) or another compatible wallet, using your recovery phrase. See [Recover without the Cloud Wallet](/cloud-wallet/vault-upgrade#recover-without-the-cloud-wallet). |
| The vault is no longer in your account, but its keys are unchanged                 | Not a recovery: [restore the vault](/cloud-wallet/tooltips#restore-vault) from its configuration file and sign with one of its keys.                                                                                                                   |

## Recovery clawback

When a vault is created, you set a recovery clawback duration (a waiting period). If someone starts a timelocked recovery, that timer must elapse before the recovery can finish. The delay gives the legitimate owner, who may still have the spend key, time to see an alert (for example by email) and cancel a malicious attempt. Instant Recovery does not replace this mechanism for the timelocked path; it is the fast path when the spend key is still yours.
