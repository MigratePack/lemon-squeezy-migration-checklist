# Leaving Lemon Squeezy: what moves and what stays behind

Lemon Squeezy stops processing payments, renewals included, on **March 31, 2027**. It says there will be no extension, that a move can take up to 8 weeks, and that you should start by mid-January. ([Lemon Squeezy](https://docs.lemonsqueezy.com/migration))

This page lists what each provider's own documentation says it brings over. The Kelviq column was read on **January 1, 2027**, the other five on **December 30, 2026**. Providers change these pages often, so open the link before you decide.

> **Who wrote this:** [MigratePack](https://migratepack.com). Our $29 kit is sold through Polar, which keeps a fee from each sale. No provider pays us for this page, and no link here earns us a commission. You don't need the kit to use this page. It is based on the linked documentation, and we have not run these migrations on a live store.

## What moves, by provider

| | Polar | Paddle | Stripe Managed Payments | Dodo Payments | Creem | Kelviq |
|---|---|---|---|---|---|---|
| **Card subscriptions** | Yes, with a card copy you request in Lemon Squeezy | Yes for eligible stores, through a Paddle-assisted migration. Otherwise customers subscribe again | Yes, most without customers entering the card again | Yes, assisted by their team | Customers enter their card once. Moving saved cards is in development | Yes, with a card copy you request in Lemon Squeezy. Write to Kelviq first: its team then moves the subscriptions with you |
| **PayPal subscriptions** | The subscription switches, the PayPal payment method doesn't | Customers subscribe again | No. Customers buy a new subscription | No. Customers add a card | Customers pay by card | No. Customers subscribe again. Kelviq doesn't take PayPal |
| **Cards issued in India** | The card moves, the approval for recurring charges doesn't | The card moves, but renewals are declined. Customers subscribe again | Customers approve the payment method again | Skipped. Customers subscribe again with another card | Customers enter their card once | Not stated |
| **License keys** | Yes, with activated devices | No. Build your own or use a licensing service | No | Yes, but customers activate their devices again | Yes, with the same key codes, through Creem's agent skill | Yes, with activated devices |
| **Files** | Yes | No | No | Not listed as something the tool moves | Yes, by API or CLI | Yes |
| **Source** | [Guide](https://polar.sh/docs/migrate-lemon-squeezy) | [Overview](https://developer.paddle.com/migrate/other-platforms/lemon-squeezy.md), [checklist](https://developer.paddle.com/migrate/other-platforms/lemon-squeezy/migration-checklist.md) | [Overview](https://docs.lemonsqueezy.com/migration), [fulfillment](https://docs.lemonsqueezy.com/migration/digital-fulfillment) | [Tool](https://docs.dodopayments.com/migrate-to-dodo), [subscriptions](https://docs.dodopayments.com/miscellaneous/subscription-migration) | [Overview](https://docs.creem.io/getting-started/migrate), [technical guide](https://docs.creem.io/getting-started/migrate/lemon-squeezy/technical-guide) | [Guide](https://docs.kelviq.com/guides/migrate-from-lemon-squeezy) |

**Will they accept you?** Each provider refuses some countries and some products. [Their rules side by side](https://migratepack.com/guides/which-provider-accepts-your-product/), read on January 1, 2027.

## Easy to miss

**Whichever provider you choose**

- [ ] **Links attached to products.** The Lemon Squeezy API doesn't return them. Copy them by hand from each variant in your dashboard. ([source](https://docs.lemonsqueezy.com/migration/digital-fulfillment))
- [ ] **Keys, files and links hosted on Lemon Squeezy** become inaccessible after March 31, 2027. Export what your customers still need. ([source](https://docs.lemonsqueezy.com/migration/digital-fulfillment))
- [ ] **Nothing redirects by itself**: website buttons, checkout links, emails, webhooks, in-app purchase links. List every place Lemon Squeezy appears. ([source](https://docs.lemonsqueezy.com/migration))
- [ ] **New PayPal subscribers.** Lemon Squeezy suggests removing PayPal from your checkout now, so that fewer subscriptions get stuck. ([source](https://docs.lemonsqueezy.com/migration))
- [ ] **Tax documents and financial records.** Download them before access ends on March 31, 2027. ([source](https://docs.lemonsqueezy.com/migration/faq))

**If your app reacts to Lemon Squeezy webhooks**

- [ ] A subscription that moves to Stripe arrives as `subscription_migrated` with the status `expired` and `cancelled: true`, although the customer still pays. An app that removes access on that status locks out paying customers. ([payload](https://docs.lemonsqueezy.com/help/webhooks/example-payloads), [what it means](https://docs.lemonsqueezy.com/migration/digital-fulfillment))
- [ ] Save the Stripe IDs from `meta.migration` in that event. They are `null` in simulated events, so a simulation can't show that your app saves real ones. ([source](https://docs.lemonsqueezy.com/help/webhooks/example-payloads))
- [ ] After the move, read from Stripe whether the customer still has access. Lemon Squeezy "sends no other webhooks for the move", so your copy of the old subscription can stay active even after the customer cancels on Stripe. ([source](https://docs.lemonsqueezy.com/migration/digital-fulfillment), in the prompt for coding agents)
- [ ] Write the handler so that events can arrive twice or in any order. [Example code and a test list](https://migratepack.com/guides/lemon-squeezy-webhook-subscription-cancelled-trap/)

**If you move to Polar** ([source](https://polar.sh/docs/migrate-lemon-squeezy))

- [ ] A customer who bought the same product more than once keeps **one** license key. The others stay on Lemon Squeezy only.
- [ ] Turn off Lemon Squeezy's cancellation email first. It treats each switch as a cancellation, so every customer you switch could get one.
- [ ] Check that your handlers for `subscription_cancelled` and `subscription_expired` don't remove access for people who switched.
- [ ] Subscriptions that renew within 24 hours of the switch are skipped and not retried. Start the switch again for them after the renewal.
- [ ] If your app checks license keys, ship an update that asks Polar first, before you switch anyone.

**If you move to Stripe Managed Payments**

- [ ] When you start the subscription migration, Lemon Squeezy blocks API requests that create new orders, and this **can't be undone**. Send new sales to Stripe first. ([source](https://docs.lemonsqueezy.com/migration/guide/subscriptions))
- [ ] Customers get 14 days' notice and can opt out. If they do, their subscription ends with the current billing period. ([source](https://docs.lemonsqueezy.com/migration/guide/subscriptions))
- [ ] Usage-based subscriptions can't move. ([source](https://docs.lemonsqueezy.com/migration/guide/eligibility))
- [ ] Past-due and unpaid subscriptions can't move until the payment is settled. ([source](https://docs.lemonsqueezy.com/migration/guide/eligibility))

**If you move to Dodo Payments** ([source](https://docs.dodopayments.com/miscellaneous/subscription-migration))

- [ ] The subscription import charges the full product price and ignores coupons. For customers on a lower price, create a product at that exact price.

**If you move to Creem** ([source](https://docs.creem.io/getting-started/migrate/lemon-squeezy/technical-guide))

- [ ] Prices are in USD or EUR only.
- [ ] Checks without an API key are off by default, also on imported products. Turn them on for each product if your app calls the license API directly.

**If you move to Kelviq** ([source](https://docs.kelviq.com/guides/migrate-from-lemon-squeezy))

- [ ] Write to hi@kelviq.com **before** you send Lemon Squeezy's migration form. It asks for a Stripe account ID that only Kelviq can give you.
- [ ] The import alone doesn't move the billing. Subscriptions arrive as history and keep renewing on Lemon Squeezy until the cards are copied and Kelviq moves them.
- [ ] Imported plans and discount codes go live at once. Add `--no-publish-plans` and `--no-publish-discounts` if you want to check them first.
- [ ] A license key is imported only if its order was. Run the import again shortly before you switch, for keys sold and devices activated since.
- [ ] Turn off Lemon Squeezy's customer emails, and stop your webhook handler from removing access, before the subscriptions move.
- [ ] If your app checks license keys, ship an update that asks Kelviq first. It has its own API.

We know less about Kelviq than about the other five. [What we could check about it](https://migratepack.com/guides/where-to-move-from-lemon-squeezy/#kelviq).

## Two free scripts

- **[Export your license keys and activated devices](https://migratepack.com/guides/lemon-squeezy-license-keys-shutdown-2027/).** Lemon Squeezy has no CSV export for keys, so this one uses its API.
- **[List your PayPal subscribers by renewal date](https://migratepack.com/guides/lemon-squeezy-paypal-subscriptions-migration/).** The API marks each subscription as `stripe` or `paypal`. ([source](https://docs.lemonsqueezy.com/api/subscriptions/the-subscription-object))

Both run on your computer. We tested them against a simulated API, not a live store.

## Something wrong or missing?

[Open an issue](https://github.com/MigratePack/lemon-squeezy-migration-checklist/issues) with a link to the provider's page. Questions are welcome too. Please don't post customer data, API keys or exports.

## Find repeat buyers and past PayPal income

The [free MigratePack check](https://migratepack.com) reads your Lemon Squeezy orders export in your browser, without uploading it. It lists repeat buyers whose license keys need a look and estimates past income outside cards. An orders export shows past orders, not who is subscribed today.
