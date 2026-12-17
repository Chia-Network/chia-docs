---
title: Buy XCH
slug: /cloud-wallet/buy-xch
---

Buying XCH takes a few minutes to set up the first time. After that, most purchases take less than a minute to place. You pay from a US bank account or a card through Stripe, and the XCH is delivered to a vault you control.

:::info

You need a Cloud Wallet account and at least one vault. If you have not created a vault yet, follow the [Getting Started Guide](/cloud-wallet/getting-started) first.

Stripe processes the payment, whether you pay by US bank account (ACH debit) or by card. Chia never stores your bank login credentials or your card details.

:::

<!-- Legacy anchors preserved for external links -->

<span id="prerequisites"></span>

## Create your Chia Cloud Wallet account

1. Go to [vault.chia.net](https://vault.chia.net/) and log in. If you do not have an account and a vault yet, follow [Getting Started](/cloud-wallet/getting-started) first.
2. Open the **Buy XCH** tab (the \$ icon). The Buy page opens with a short form: **You Buy** shows Chia, and you enter the dollar amount under **You Pay** (it starts at \$100) and click **Buy Chia**. Under the amount, a line reads **You get about N XCH at today's price.** Below the minimum, that line reads **The minimum purchase is \$25.00.** instead and **Buy Chia** stays off. Your past orders are listed below the form under **Purchase Activity**, where you can search them by order number, address, date or amount, filter them by **Status**, and sort them.

**Buy Chia** opens the checkout at `/buy-xch?asset=chia` with the amount you entered filled in. The breadcrumb reads **Buy XCH** > **Chia**, and the **Back to Buy XCH** button under it takes you back to the Buy page. The checkout is headed **Buy XCH** with the line "Buy XCH directly from Chia Network Inc. with a US bank account or card." It has three numbered steps on the left (**Identity**, **Payment Method**, **Amount and Vault**) and an **Order Summary** card on the right. Each step opens when the one before it is done, and a done step collapses to a one-line summary.

## Verify your identity

First-time buyers only. This is a one-time step, and it is step 1 of the checkout, **Identity**. Stripe hosts the identity check itself.

1. The step opens with a note under its title that identity verification is required once before purchasing XCH, and that it may include providing identification and/or a selfie. Click **Verify My Identity**.
2. Follow Stripe's prompts. You may be asked for a photo of a valid government ID and a selfie.
3. When you finish, the step shows **Verification In Progress** until Stripe reports the result. You do not need to do anything, and the page updates on its own. Stripe checks most people instantly.
4. If Stripe could not verify you, the step shows **Verification Failed**. Check that your documents are clear and valid, then click **Try Again**.
5. After too many failed attempts, the step shows **Verification Attempts Exceeded** and buying XCH is unavailable on your account. Click **Contact Support** to open a [support ticket](/cloud-wallet/in-app-support) and ask for manual verification (accounts that cannot open tickets email verification@chia.net instead).

Once you are verified, the step collapses to **Verified with Chia Network** and the checkout moves on to the payment method. You will not see this step again on later purchases.

<span id="buying-xch"></span>

## Buy XCH

Once you are verified, or on any return visit, the checkout opens at its second step, **Payment Method**. Placing a purchase from there takes four actions. The list below counts those actions, not the checkout's numbered steps: the first action is checkout step 2 and the second is checkout step 3.

1. Complete checkout step 2, **Payment Method**. The step says **Select or add a payment method to continue.** and shows Stripe's payment form. Pick a payment method, fill in the billing address (the form asks for it on every purchase, even when you pick a saved payment method), and click **Use This Payment Method**. The step then collapses to the bank name or card brand and the last four digits of the account or card. Click **Edit** to pick a different payment method. You can pay with:
   - A bank account or card you saved on an earlier purchase.
   - A new US bank account. Pick your bank and sign in to it (Stripe handles that login), or enter your routing and account numbers when bank login is not available for your bank. Manual entry can take 1 to 2 business days to verify by microdeposit.
   - A card.
2. Complete checkout step 3, **Amount and Vault**. Enter the **Amount** and pick the **Currency**, USD or XCH. Under the amount, a line shows what you get at the current price (for example, **About 10 XCH at 1 XCH = \$25.00**), and a second line shows your **Purchase tier** and **Purchase limit** for the payment method you chose. Under **Deposit to**, choose the vault that should receive the XCH (the field reads **Select Vault** until you do; if you have one vault, it is selected for you). If you have no vault yet, the step shows a **No Vaults Found** notice with a **Create Vault** button instead.
   <span id="purchase-limits"></span>
   - Minimum purchase: **\$25**. Below it, the amount field reports **Minimum is \$25** (or the equivalent XCH amount when you enter XCH).
   - Maximum purchase: varies by user and payment method, and your limit increases as you complete more successful purchases. The checkout shows your current limit under the amount.
3. Check the **Order Summary** card beside the steps. It lists **Payment Method**, **Vault**, **Price** (1 XCH in USD), **You Receive**, **Fees** (always **None**), **Expected Settlement** (the date your payment is expected to clear) and the **Total** you pay. Under the rows, **Price expires at** shows how long the quoted price is good for. Quotes last 5 minutes, and the page fetches a new one when the old one runs out. If the card reads **Not current market price** instead, the price it shows is still the price you pay, and the same note appears after the price line under the amount. Click **Buy XCH**. The form locks while the app validates the amount against your limits.
4. On the **Purchase Confirmation** dialog that opens, read the hold notice. It says that after you submit your order, Chia sends a clawback payment within a few minutes, and that you will not be able to spend the XCH until Chia receives the USD payment from your bank. It adds that funds are usually debited from your account on the next business day, but it can take up to four business days for that payment to fully clear and reach Chia. The dialog shows this same wording whether you pay by bank account or by card. Check the boxes below, then click **Next** to place the order. If the quoted price ran out while the dialog was open, it shows **This price expired. Cancel and press Buy XCH to get a new price.** and **Next** stays disabled.
   - **I have read and understand the information presented in this dialog.**
   - An ACH debit authorization, which allows Chia Network Inc. to debit the bank account you chose. This box appears only when you pay from a new US bank account, or from a saved one that has no active authorization yet. Card payments never show it. Later purchases from a saved bank account you already authorized skip it and reuse your authorization. If that authorization can no longer be used, the app reports **Please authorize the debit from your bank account again.** when you click **Next**. Click **Buy XCH** again, and the dialog shows the box once more.

A purchase is placed at most once. The app and Chia's servers both guard against a second charge, and what you see depends on what went wrong:

- If you press **Buy XCH** again after an earlier press already placed an order (for example in a second tab, or after the answer to the first press was lost), the app says **An order was placed since this page loaded, so this purchase was not placed. Check this order before buying again.** and opens that order. When it cannot tell which order that was, the message ends with **Check your orders before buying again.** instead, and **Buy XCH** stays off until the page shows the order.
- If the connection drops before the app learns whether your order went through, the page reloads your orders and opens the new order if it finds one. Otherwise it says **We couldn't confirm your XCH order. Reload the page to see whether it went through before you buy again.** and keeps **Buy XCH** off.
- If Stripe took the payment but the order could not be saved, the app says **We couldn't confirm your payment.** and asks you to contact support before trying again. Do not retry, and let support sort out the order.

## What happens after you buy

As soon as the order is placed, the checkout is replaced by the order itself, with a **Buy More XCH** button above it. The same order page opens later from **Purchase Activity** on the Buy page, with the breadcrumb **Buy XCH** > **Order #N**. A notice at the top tells you where the payment stands:

- **Payment Initiated!**: the notice reads "Your payment is now processing. The XCH will be added to your vault once the payment fully clears, usually within 4-5 business days."
- **Payment Received**: the notice reads "Your payment cleared. The XCH is on its way to your vault, and you can spend it once the transfer is final."
- **Verification Required**: you paid from a bank account that Stripe could not verify instantly. The notice says a microdeposit will be sent to your bank account within 1-2 business days, and that you need to enter the code from it before your payment can be processed. When the deposit shows on your bank statement, click **Verify Micro Deposit** on the **Payment Requires Action** step of the **Order Timeline** and enter the code. Once the deposit is verified, your payment proceeds, and it usually clears within 4-5 business days.
- **Payment Failed**: Stripe declined the payment. The notice reads "Your payment didn't go through, so you weren't charged. Buy again with another payment method."

The first two notices describe when you get full access to the XCH. The clawback payment itself reaches your vault within minutes of the order, under the hold described below.

Below the notice, the order card shows the XCH amount, the order number and status, the payment method, and the fields **Total Cost**, **Rate**, **Created**, **Clawback Expiry** (the latest date your hold lifts) and **Est. Settlement**, then the **Receiving Address** of the vault. The **Order Timeline** card lists each step of the order as it happens, from **Order Created** to **Order Completed**.

While an earlier order is still going through, the checkout shows an **Order in Progress** notice (or **Orders in Progress** when there are several) with a **View order** link (**View orders** when there are several). You can still place another order.

Your XCH shows up right away, but you get full access only after your payment clears. The XCH and your payment move on two separate timelines:

<ol className="purchase-timeline">
  <li>
    <span className="purchase-timeline__when">Right away</span>
    <span className="purchase-timeline__event"><span className="badge badge--primary">XCH</span>Appears in your vault with a safety hold.</span>
    <span className="purchase-timeline__event"><span className="badge badge--secondary">Bank</span>Your payment starts.</span>
  </li>
  <li>
    <span className="purchase-timeline__when">3 to 5 business days</span>
    <span className="purchase-timeline__event"><span className="badge badge--secondary">Bank</span>Your payment settles.</span>
  </li>
  <li>
    <span className="purchase-timeline__when">1 to 3 days later</span>
    <span className="purchase-timeline__event"><span className="badge badge--primary">XCH</span>The hold lifts and you have full access. This is what usually happens.</span>
  </li>
  <li className="purchase-timeline__limit">
    <span className="purchase-timeline__when">14 days at the latest</span>
    <span className="purchase-timeline__event"><span className="badge badge--primary">XCH</span>The hold always ends by this date.</span>
  </li>
</ol>

The safety hold is called a clawback. It protects against payment reversals, such as a bank transfer that fails after the XCH is delivered. The app shows the latest date your hold will lift. The 14-day limit leaves room for weekends and bank holidays. Card payments usually settle faster, within about 2 business days.

## Quick reference

| Step                 | What you need                                                         | Time required                                                    |
| -------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Create account       | Email                                                                 | 1 to 2 minutes                                                   |
| Verify identity      | Government ID + selfie                                                | Instant for most users                                           |
| Add a payment method | US bank account (bank login, or routing and account number) or a card | Instant; manual bank entry can take 1 to 2 business days         |
| Buy XCH              | Minimum \$25                                                          | Under a minute to place                                          |
| Full access to funds | Nothing                                                               | Usually within a few days; hold expires at 14 days at the latest |

## Troubleshooting

If you run into a problem while buying XCH:

- Confirm the vault is fully created and has an address. The **Deposit to** list only offers vaults that do.
- Confirm the purchase amount is at least \$25 and within the **Purchase limit** shown under the amount. Below the minimum, the amount field reports **Minimum is \$25**; over the limit, it reports **Amount exceeds your current payment method limit.**
- Confirm the bank account has sufficient funds, or that your card issuer did not decline the charge.
- If the app reports **Please authorize the debit from your bank account again.** after you click **Next**, your saved authorization for that bank account can no longer be used. Click **Buy XCH** again, check the ACH authorization box in the confirmation dialog, and click **Next**.
- If the app says **An order was placed since this page loaded, so this purchase was not placed.**, an earlier press or another tab already placed the order. You were not charged twice. Check that order (the app opens it when it can) before buying again.
- If the app says **We couldn't confirm your XCH order.**, the connection dropped before the app learned the outcome. Reload the page: if the order went through, it is listed under **Purchase Activity**. Buy again only if it is not.
- If the app says **We couldn't confirm your payment.** and asks you to contact support before trying again, do not retry. Stripe may have taken the payment, and support will sort out the order.
- If the order page shows **Payment Failed**, Stripe declined the payment and you were not charged. You can place a new order.
- For anything else, use [In App Support](/cloud-wallet/in-app-support)
