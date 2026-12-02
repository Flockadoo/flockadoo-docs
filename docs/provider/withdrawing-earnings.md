# Withdrawing earnings

Your flock earnings go into your Flockadoo wallet, in US dollars. You can withdraw them to your bank account through Stripe: open **Wallet** in the dashboard and click **Withdraw**, which opens the **Payouts** page. **Wallet** also shows what you have made and spent, and each day's earnings in **History**.

## You can earn without Stripe

All legally eligible providers can earn, whatever their payout country, and whether or not payouts are available to them or they have set up Stripe. You set up Stripe only when you first withdraw.

Existing fraud, suspension, security and applicable legal restrictions continue to apply.

## Where payouts are available

| Where you live and bank | Payouts |
| --- | --- |
| United States, United Kingdom, Canada, Switzerland | Available |
| The European Economic Area (the EU, Iceland, Liechtenstein and Norway) | Available |
| Everywhere else | Global payouts are coming soon |

Where payouts aren't available yet, you keep earning. Your earnings stay in your wallet, and you can spend them on inference.

## What you can withdraw

**Available to withdraw** on the **Payouts** page is what you can take out now. It can be less than your wallet balance:

- **Only earnings.** Credits you bought can't be withdrawn.
- **Only cleared earnings.** Earnings wait for a clearance period first, and are shown as **Pending clearance** until then. The page shows how many days yours take. A new payout account can have a longer wait.
- **Only earnings you haven't spent.** Spending uses the credits you bought first, then your oldest earnings. If your balance is below zero, new earnings repay that first.

For example, you have **$20** of credits you bought and **$50** of cleared earnings. You spend **$30** on inference. That uses the $20 of credits and $10 of your earnings, so you can withdraw **$40**.

Withdrawals are in whole cents. There is a minimum for each withdrawal and a limit for each day (UTC), and the **Payouts** page shows both.

## Set up payouts

You do this once, the first time you withdraw.

1. Open **Wallet** in the dashboard, and click **Withdraw**. The **Payouts** page opens.
2. Click **Withdraw**.
3. Under **Payout country**, choose where you live and bank. Click **Continue**.
4. Under **Your details**, fill in Stripe's form. Stripe asks for your details, sometimes for documents, and for your bank account. It opens its own window for you to sign in, so allow pop-ups. The form can take up to a minute to load.
5. Wait for **Stripe's check**. The page updates when it is done.

You can leave and come back. **Payouts** opens at the step you are on.

We also [email you](../email-notifications.md#payouts-ready) the first time your payouts are ready.

!!! warning
    You can't change your payout country yourself later. Choose the country where you live and where your bank account is.

## Withdraw

1. Open **Wallet** and click **Withdraw**.
2. Enter an amount, or click **Minimum** or **Withdraw all**. **Withdraw all** is never more than you can still withdraw today.
3. Check **You withdraw**, the **Fees** and **You'll receive**, then **Left available** and **Left of today's limit (UTC)**.
4. Click **Confirm withdrawal**.

The amount leaves your wallet straight away.

## Fees

The fees for paying you out come out of the withdrawal. Before you confirm, the page shows each fee, the total, and what you'll receive. **Confirm withdrawal** works only once they are shown.

If the fees change before you confirm, the page says **The fees have changed**, shows the new ones, and asks you to confirm again. Nothing was taken the first time.

If a withdrawal isn't sent, it comes back to your wallet in full, fees included.

!!! warning
    If the page says **We couldn't confirm this withdrawal, and it may have been made**, stay on the page and confirm the **same amount** again. It can't be taken twice. If you have already left or reloaded the page, or changed the amount, look under **Withdrawals** before you try again. Otherwise you could make a second withdrawal.

## After you withdraw

**A withdrawal reaches your Stripe account first. We then pay it into your bank**, as one bank payout for that withdrawal. If your bank account is in another currency, Stripe converts the money. The time that takes, and the rate, are Stripe's.

**Withdrawals** on the **Payouts** page lists your latest withdrawals:

| Status | What it means |
| --- | --- |
| **Processing** | Stripe hasn't confirmed it yet. Most are sent within a minute; if something needs checking, it can take longer. You don't need to withdraw again. |
| **Sent** | It reached your Stripe account. The line then says **On its way to your bank**, then **Paid to your bank**. It also shows any fees it paid. |
| **Bank payout failed** | It reached your Stripe account, but your bank didn't take it. The line gives Stripe's reason. See [A bank payout failed](#a-bank-payout-failed). |
| **Returned** | The money is back in your wallet. The line says whether it was not sent, was cancelled, or was returned after it was sent. |
| **Partly returned** | It was sent, and part of it came back. The line says how much. |

Returned money repays a balance below zero first.

**Bank payouts**, below your withdrawals, is Stripe's list of what it has paid into your bank. Each withdrawal has its own bank payout, in your bank's currency, so its amount can differ from the withdrawal's. Withdrawals from before December 2026 could share one.

### Change your bank account

Click **Open the Express Dashboard** on the **Payouts** page. It opens Stripe's own site, where you can change the bank account that Stripe pays.

### A bank payout failed

This usually means that something is wrong with the bank account. The money is in your Stripe account, so your Flockadoo balance doesn't change, and nothing is paid again on its own.

1. Update your bank account in the notice Stripe shows on the **Payouts** page, or in the Express Dashboard.
2. Under **Withdrawals**, click **Try again** on the withdrawal. The same amount is paid into your bank again.

## If you can't withdraw

| What you see | What it means |
| --- | --- |
| **Payouts aren't available in … yet.** | Global payouts are coming soon. Your earnings stay in your wallet, and you can spend them on inference. |
| **Withdrawals are off for now. You keep earning.** | Withdrawals are turned off for everyone. Try again later. |
| **Your payouts are on hold. Contact support. You keep earning.** | We are checking something on your account. The page shows how much is frozen. |
| **Your payout account is being checked. Support will contact you.** | We are checking your payout account. Wait for support to contact you. |
| **Stripe is checking your details** | You have nothing to do. The page updates when Stripe is done. |
| **Stripe needs more details before you can withdraw.** | Fill in Stripe's form on the **Payouts** page. |
| **Payout setup isn't available yet.** | Setting up payouts isn't turned on yet. You keep earning. |
| **The minimum is …** or **You have … left today.** | The amount is below the minimum, or above what you can still withdraw today. |
| **The fees would take all of it.** | Withdraw a larger amount. |
| **We couldn't work out the fees.** | Try again in a moment. You can't confirm until the fees are shown. |

## Related

- [Flock earnings](flock-earnings.md)
- [Adding credits](../consumer/adding-credits.md)
- [Email notifications](../email-notifications.md)
- [Terms](https://flockadoo.ai/terms)
