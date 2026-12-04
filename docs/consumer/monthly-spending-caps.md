# Monthly spending caps

A monthly spending cap lets you set a dollar limit on how much a single API key can spend in one month. It is a simple way to control costs if you share a key across apps, run experiments, or want a safety net on top of your account balance.

## Where to set it

1. Open **Usage** in the dashboard.
2. Select the API key you want to limit.
3. Go to the **Settings** tab.
4. Turn on **Monthly Price Cap**, enter an amount, and click **Save cap**.

You can turn the cap off at any time with the same toggle. Your saved amount stays in place if you turn it back on later.

## How your spend is counted

We track spend **per API key**, not across your whole account.

Each time a request finishes and you are charged, that cost is added to the key’s total for the current month. A request that is still running counts too, at the most it could cost (what it [holds](using-the-api.md#what-a-request-holds)), until it is charged. The Settings tab shows how much that key has used so far, for example **$42.00 / $100.00 spent this month**.

The month resets on the **first day of each calendar month** (UTC). After that, counting starts again from zero for that key.

## What happens when you reach the cap

When a key has used its full monthly limit, **new requests with that key are blocked**. Your app gets HTTP **402** with `spending_cap_exceeded`.

Requests that are **already in progress** are allowed to finish. The cap stops new usage; it does not cut off a response that has already started.

Requests that are running count against the cap, so sending many at once cannot get them all in under it. A request that starts just under the cap can still take your total for the month **slightly above** it, by at most that request's own cost. After that, further requests with that key are blocked until the next month (or until you raise the cap).

## Things to keep in mind

**Each key has its own cap.** If you use several API keys, set a cap on each one you want to limit. There is no single account-wide cap in the dashboard today.

**You still need balance in your account.** The monthly cap is an extra limit on top of your wallet. A new request needs at least **$1.00** available, or the most it could cost if that is more ([what a request holds](using-the-api.md#what-a-request-holds)). Below that you get HTTP **402** `Insufficient funds` even when you are under the cap. You can also turn on a [low balance email](../email-notifications.md) in Account Settings.

**Uncapped keys are unchanged.** Keys with the cap turned off behave as before; only keys with the cap enabled are limited.

**The Settings tab matches the cap.** The "spent this month" figure next to your cap is the same total we check, running requests included. The spending charts show what you have been charged.

## Example

For example, you set a **$100** monthly cap on your production API key.

- On March 15, the key has spent **$97** — requests still work.
- By March 28, spend reaches **$100** — new requests with that key are blocked.
- On April 1, the counter resets — the key can spend up to **$100** again in April.

If you need a higher limit mid-month, raise the cap in Settings and click **Save cap**.

## Related

- [Using the API](using-the-api.md)
- [Adding credits](adding-credits.md)
- [Email notifications](../email-notifications.md)
- [Overview](../index.md)
