# Adding credits

Credits are the balance in your Flockadoo wallet, in US dollars. They pay for your API requests and for [flock addresses](../provider/flock-addresses.md). You buy them in the dashboard and pay through Stripe.

## What credits are

- **Prepaid.** You buy credits before you use them. A request is paid from your balance when it finishes ([what a request holds](using-the-api.md#what-a-request-holds)).
- **In US dollars.** A credit of $25 is $25 of balance, whatever currency you paid in.
- **For use on Flockadoo.** Credits pay for inference and flock addresses. They cannot be moved to another account or exchanged for cash. Refunds are covered by the [Terms](https://flockadoo.ai/terms#payment).

Credits you buy are spent before any earnings you have as a provider. They can't be withdrawn. Only earnings can: see [Withdrawing earnings](../provider/withdrawing-earnings.md).

## Add credits

1. Open **Wallet** in the dashboard.
2. Click **Add credits**.
3. Choose **$10**, **$25**, **$50** or **$100**, or type your own amount in dollars and cents.
4. Check the **Credit**, **Fee** and **Total**, and click **Pay**.
5. Stripe's checkout page opens. Pay with one of the methods it offers, such as a card, Apple Pay, Google Pay or Link.
6. Stripe sends you back to **Wallet**. When Stripe confirms the payment, the page says **Payment received** and your balance goes up. This usually takes a few seconds.

The dialog tells you when an amount is below the smallest or above the largest top-up. If it says **Top-ups are not available yet.**, adding credits is not turned on yet.

## The fee

You pay a small fee on top of the credit, so your wallet gets the whole amount you chose. For example, if you choose **$25**, your wallet gets **$25.00** and you pay $25.00 plus the fee.

The fee is a percentage of the credit, rounded down to the cent, plus a fixed amount per top-up. The dialog shows the fee and the total before you pay, and checkout charges exactly that total.

If the fee changes between opening the dialog and clicking **Pay**, nothing is charged. The dialog says **The price changed since it was quoted.** Check the new total and click **Pay** again.

## Paying in your own currency

Stripe may show the price in your local currency, for example in rand or euros, and charge your card in that currency. Your wallet still gets the credit in US dollars that you chose.

## If something goes wrong

| What you see | What it means |
|---|---|
| **Checkout was cancelled. Nothing was charged and no credit was added.** | You left the checkout page without paying. Start again from **Add credits** when you are ready. |
| **Waiting for Stripe to confirm your payment…** | Stripe has not told us about the payment yet. Leave the page open. |
| **Your payment has not been confirmed yet.** | Confirmation is taking longer than usual. The credit appears on its own once Stripe confirms the payment, usually within a few minutes. You do not need to pay again. |
| **This top-up is already paid.** | That top-up went through. Check your balance and **History**. |
| Your card is declined on the checkout page | Nothing was charged. Try another card, or leave checkout. |

Clicking **Pay** again in the same dialog opens the same checkout page, so you cannot pay twice by accident.

## Your history

**Wallet** shows your balance, and above it a bar of what is in it: credits you bought, and any earnings. Below are what you made, spent, added and withdrawn this month, last month or this year, and **History**, every change, newest first. You can show only one kind.

| Line | What it is |
|---|---|
| **Credits added** | Credits you bought, with the top-up fee you paid by card |
| **Requests you made** | What your requests cost that day, and how many there were |
| **Flock address bought** | A flock address you bought |
| **Top-up refunded** | Credits removed because a payment was refunded |
| **Refund reversed** | A refund that failed, so the credits came back |
| **Payment disputed** | Credits removed because the payment was disputed with your bank |
| **Dispute reversed** | A dispute decided in Flockadoo's favour, so the credits came back |

If you are also a provider, the same wallet shows your earnings and withdrawals: see [Withdrawing earnings](../provider/withdrawing-earnings.md).

## Refunds and disputes

**A refund** from Flockadoo goes back to the card or account you paid with. The credits from that payment are removed in proportion: a refund of half the payment removes half its credit, and a full refund removes all of it.

**A dispute**, or chargeback, is when you ask your bank to reverse a payment. While it is open, the credits from that payment are removed. If the dispute is decided in Flockadoo's favour, they come back.

If you had already spent those credits, your balance can go below zero. Until you add credits to bring it back to at least **$1.00**, new requests get HTTP **402** `Insufficient funds`.

## Related

- [Using the API](using-the-api.md)
- [Monthly spending caps](monthly-spending-caps.md)
- [Email notifications](../email-notifications.md): a low balance email reminds you to add credits
