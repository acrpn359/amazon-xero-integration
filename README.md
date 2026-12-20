# Amazon Xero integration: what actually connects the two, what Link My Books posts to your ledger, and what it costs at your order volume

Amazon and Xero don't talk to each other on their own. Neither company builds a connector, so every Amazon Xero integration you've read about is a third-party app sitting in the Xero App Store, and Xero's Amazon collection currently lists 13 of them. The one built specifically around VAT is Link My Books. It posts each Amazon payout into Xero as a summary split into sales, refunds, fees and taxes, and it handles mixed VAT rates and Pan-EU registrations.

Below: how these connectors actually work, how Link My Books prices by order volume and channel count, the point where it stops, and how it stacks up against A2X, Taxomate, Synder and Webgility.

> **The short version:** if you sell on Amazon's European marketplaces and VAT is the part of your bookkeeping that eats the time, Link My Books is the connector to price first. Budget from its calculator rather than any headline number, because the bill follows your order band and channel count. The trial runs 14 days and doesn't ask for a card.
>
> 👉 See what Link My Books costs at your order volume

## What connects Amazon to Xero, and what doesn't

Nothing native. Xero's Amazon integrations page describes apps that pull transactions, expenses, stock and supplier data out of Amazon and sync it into Xero, and the collection itself holds 13 third-party apps, among them A2X, Link My Books, Taxomate, Synder, Dext Commerce, Cin7 Core, PayTraQer, Expandly and Weava.

The settlement-focused ones work the same way. A connector reads each Amazon settlement, splits it into gross sales, refunds, Amazon fees and taxes, then posts a summary invoice or journal to Xero with those amounts landing on separate accounts. Your payout figure ends up matching the deposit in the bank feed. That matching is the whole point. A deposit of $6,904.62 matches no single order and no invoice, and somebody has to break it apart before the bank reconciliation closes.

Xero reviews each app in its store but says outright that it can't guarantee any of them, and that judging performance, quality and suitability is down to you. Take that literally. A connector mapped to the wrong nominal codes produces a tidy ledger that's wrong, and you find out at year end.

Two costs sit around the connector. Xero's own plans start at $27 a month, which is your accounting subscription and has nothing to do with the app fee. And the collection mixes tool types: settlement posters, order-level syncers, and inventory apps such as Cin7 Core that keep stock quantities in step.

## Link My Books pricing: what the page actually shows

Link My Books doesn't publish a rate card. Its pricing page is an interactive calculator. You enter order volume, channel count and currency, and it returns a monthly total, across 31 order bands and in GBP, USD or AUD.

That explains why every comparison article quotes a different number. You'll see roughly $20 a month for a single channel at the lowest volume, $24 for up to 200 orders, $47 for 1,000 orders, and £26 excluding VAT for 500 orders elsewhere. Those are different bands, different currencies, and different snapshot dates. None of them is your price.

What is fixed is the structure:

| What you choose | Options on the pricing page | Effect on the bill | Price it |
| --- | --- | --- | --- |
| Sales channels | One channel, or several. The Pro plan covers 3–5 channels | Channel count and order volume together set your tier | [ Check your channel band](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Order volume | 31 bands, starting at the lowest volume | The band you land in sets the monthly rate | [ Find your order band](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Currency | GBP, USD or AUD | Same plans, quoted in the currency you pick | [ See the USD rates](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Billing cycle | Monthly or annual | Annual is invoiced once for the year | [ Compare monthly and annual](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Add-ons | Amazon Deferred Transactions (billed per Amazon account), a one-off historical data bundle | Invoiced separately from the subscription | [ See what add-ons cost](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |

Three billing behaviours matter more than the rate itself, and they come from Link My Books' own help documentation. Your 30-day order count sits on the Plans tab, so you can check your band whenever you like. Upgrades are automatic: outgrow your plan on volume or channel count and you get moved up, with notice before the new rate applies. Downgrades never happen by themselves. If your orders fall, or you disconnect a sales channel, you keep paying the old rate until you go into the Plans tab and pick a lower plan manually. Mid-cycle plan changes are pro-rated.

That asymmetry is worth a calendar reminder. Sellers who peak in Q4 and drop in February routinely pay a Q4 band all year.

## How the Amazon to Xero connection actually runs

Setup is five steps, and only the last one affects whether your books are right.

1. In Link My Books, select **Amazon** as the sales channel. Multiple channels are supported, but you connect them one at a time.
2. Name the account something you'll recognise later ("Amazon UK Sales") and pick the Amazon region from the dropdown.
3. Click **Connect to Amazon**, which sends you to Seller Central to authorise the connection.
4. Choose **Xero**, sign in, and authorise. You come back to a confirmation screen showing both connections live.
5. Complete the **Accounts & Taxes Setup Wizard**.

Step two hides the detail most sellers don't know until they're deep in it. Each Amazon region covers several marketplaces. Connecting the Europe region authorises Amazon.co.uk, Amazon.de, Amazon.fr and the rest of that region in one go, so there's no per-marketplace approval and no half-connected account where Germany posts but France doesn't.

Step five is the one people rush. The wizard maps Amazon sales, refunds and fees onto the specific accounts in your Xero Chart of Accounts. Skip it or guess your way through and the connector will still post, just to the wrong places. Have your chart of accounts open before you start.

> 👉 Start the 14-day free trial and connect your first Amazon region

## What it costs at your order volume

Every settlement connector prices by monthly order volume, so comparing headline prices tells you almost nothing. Compare the bands instead, and run the count from your busiest month.

| App | Cheapest published band | What it posts to Xero | Stock sync |
| --- | --- | --- | --- |
| Link My Books | Calculator bands, from the lowest volume; Pro covers 3–5 channels | Settlement summary split into sales, refunds, fees, taxes, with a VAT wizard | No |
| A2X | $29 a month for up to 200 orders | Settlement summary; can separate FBA from merchant-fulfilled sales and post cost of goods sold | No |
| Taxomate | $19 a month, or $190 a year, for 200 orders on one channel | Payout as one summarized invoice matching the bank deposit | No |
| Synder | $52 a month billed yearly | Sales, fees, refunds and marketplace facilitator tax recorded separately, across 35+ platforms | No |
| Webgility | $69 a month billed yearly | Every order individually, not summarized | Plans list inventory sync |

A few practical readings of that table.

A2X is the strongest option if you sell both FBA and merchant-fulfilled and need cost of goods sold posted, since it splits those and Link My Books doesn't advertise that split. It's also the app Xero users have reviewed most heavily, with 955 reviews on its App Store listing against Link My Books' 614.

Taxomate is the cheapest way to get settlements into Xero, at $19 a month for 200 orders on one channel, dropping to $190 for the year if you pay upfront. Its limit is scope: one summarized invoice per payout, no VAT grouping, no cost of goods.

Synder makes sense when Amazon is one of several channels and you want every payout matched in one Xero organisation. It costs more at low volume than the settlement-only apps.

Webgility posts order by order rather than summarizing, which creates far more entries in Xero, and its Xero integration page lists support for US-based Xero organisations only. Check that before you go further if you're outside the US.

For Link My Books, the relevant number is whichever band the calculator returns for your channel count and order volume. If your busiest month is December, enter December.

## Where Link My Books stops

It doesn't sync inventory. Sell on Amazon and hold stock in Xero, and the quantities won't move when an order comes in. That's true of A2X and Taxomate as well, and it's the split most buyers miss: settlement apps keep the ledger right, inventory apps keep quantities right, and some sellers run one of each. Cin7 Core is the inventory app Xero points Amazon sellers at, with a 14-day free trial of its own.

It also posts summaries rather than individual orders. That's usually the right call, because 4,000 order-level invoices a year is a mess to reconcile, but if you need line-by-line detail inside Xero, look at order-level tools such as Webgility or Dext Commerce, which pulls itemized Amazon transactions for reconciliation.

It pairs with Xero or QuickBooks Online. If you're on a different ledger, this isn't your tool.

And it's probably unnecessary at very low volume. Below a few hundred orders a month, splitting settlements by hand straight from the bank feed is tedious but survivable. The fee starts making sense when that splitting turns into a monthly chore you keep postponing.

## Which one fits your situation

Selling on Amazon's European marketplaces, VAT registrations in more than one country, and you only need settlements in Xero: Link My Books, priced on your own order band.

Single channel, simple tax position, and you want the lowest monthly fee for settlement posting: Taxomate at $19 a month or $190 a year for 200 orders.

FBA and merchant-fulfilled sales mixed together, with cost of goods sold posted: A2X from $29 a month.

Amazon alongside Shopify, eBay or Walmart, with every payout matched in one Xero file: Synder.

You hold stock in Xero: any of the above plus an inventory app, because none of the settlement tools move quantities.

Before you sign up for anything, do three things. Count orders from your busiest month rather than your average, since that's the band you'll be billed on. Confirm which Amazon region you're connecting, because one authorisation covers every marketplace inside it. And open your Xero Chart of Accounts so the Setup Wizard has somewhere sensible to map sales, refunds and fees.

> 👉 Run your busiest month through the Link My Books pricing calculator and see the actual monthly figure
