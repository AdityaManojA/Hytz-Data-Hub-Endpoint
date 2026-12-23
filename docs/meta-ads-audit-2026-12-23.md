# Melbam: Meta ads audit, 1–23 Dec 2026

Read from Meta Ads Manager and Events Manager on 23 Dec 2026, about 5:45 PM, by marketing's AI agent. 23 Dec was not finished. Nothing in the ad account was changed.

## Short answer

Ads spent **₹38,608** and Meta credits them with **67 purchases** worth ₹76,744: ₹576 per purchase and ₹1.99 back per ₹1 spent.

**Three campaigns did nearly all the work, and all three are now switched off.**

| | Spend | Purchases | Cost per purchase | Return per ₹1 |
|---|---:|---:|---:|---:|
| melbam Sales Campaign, the first "melbam Sales Campaign -", Carousel 4 | ₹19,526 | 57 | ₹343 | about ₹3.14 |
| The other 13 campaigns | ₹19,081 | 10 | ₹1,908 | about ₹0.80 |

## Findings, most important first

1. **The best campaign was switched off on 23 Dec at 4:41 PM.** `120259865693390001` had 35 of the 67 purchases at ₹347 each. A new campaign, `120260035923180001`, started that day at 12:29 PM. It has 2 ad sets at ₹200 a day each and 1 purchase so far, too few to judge.
2. **22% of spend brought no purchases.** Six campaigns spent ₹8,403 for none. The three Holiday campaigns are ₹5,344 of that.
3. **"10 Carousel Sales Campaign 1" lost the most for one order:** ₹3,175 for 1 purchase, ₹0.21 back per ₹1.
4. **The budget is split very thinly.** There are 16 campaigns and 26 ad sets, with one ad in each ad set. Only one ad set reached 20 purchases. With so few purchases each, neither Meta nor we can learn much from most of them.
5. **Campaigns are switched on and off quickly.** Carousel 4 had the lowest cost per purchase of the three main campaigns (₹303). It was switched off, on, off, on and off again between 17 and 18 Dec.
6. **The biggest drop is between cart and payment.** Fix this and every campaign gets cheaper.

| Step (Meta's count) | Number | From the step before |
|---|---:|---:|
| Landing page views | 4,522 | |
| Added to cart | 577 | 12.8% |
| Added payment details | 99 | 17.2% |
| Purchased | 67 | 67.7% |

Cash on delivery orders may skip the payment-details step, so part of this drop may be how it is measured.

## Tracking

Dataset MELBAM, 25 Nov to 22 Dec:

- The Meta Pixel and the Conversions API are both connected, and Purchase events are arriving.
- Purchase match quality is 9.3 out of 10. Page view, view content, add to cart, search and checkout are 6.1.
- **One open error:** Events Manager says the Pixel's **Purchase** event isn't set up. Purchases may be arriving only from the server. Asked in [question 0006](../questions/0006-purchase-event-missing-from-pixel.md).

## Suggested next steps

These are suggestions for the marketing team to decide. None has been done.

1. Decide whether to switch `120259865693390001` back on, at least until the new campaign proves itself.
2. Decide the same for Carousel 4 (Crepe Capri). All four sets are in stock.
3. Run fewer campaigns, with 2–4 ads in each ad set, and leave them alone for about a week.
4. Agree a stop rule before launching, for example: pause at twice the target cost per purchase with no sale.
5. Give campaigns, ad sets and ads real names, such as product + audience + date. Nearly every ad set is called "New Sales Ad Set" today.
6. Check stock before each launch, using [the stock list](data/stock-2026-12-23.csv).

## All 16 campaigns

"Shopify orders" are from the [23 Dec report](ads-and-sales-drop-2026-12-23.md), 1 Aug to 22 Dec, and count only visits through the tagged link. Meta also counts people who saw or engaged with an ad within a day, so its numbers are usually higher.

| Campaign ID | Name in Meta | Status | Spend | Landing page views | Carts | Purchases | Cost per purchase | Return per ₹1 | Shopify orders |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| `120259865693390001` | melbam Sales Campaign | Off 23 Dec 4:41 PM | ₹12,152 | 1809 | 195 | 35 | ₹347 | 2.92 | 29 |
| `120259924789260001` | melbam Sales Campaign - | Off 21 Dec 12:03 PM | ₹4,649 | 620 | 99 | 13 | ₹358 | 3.13 | 11 |
| `120259972159030001` | Holiday Collection Sales Campaign | Off 23 Dec 9:46 AM | ₹3,525 | 131 | 31 | 0 | – | – | 0 |
| `120259867534540001` | 10 Carousel Sales Campaign 1 | Off | ₹3,175 | 321 | 50 | 1 | ₹3,175 | 0.21 | 1 |
| `120259868227520001` | Carousel Sales Campaign 2 | Off 16 Dec 9:10 PM | ₹3,007 | 339 | 67 | 3 | ₹1,002 | 2.64 | 3 |
| `120259971686660001` | Satin nighty Sales Campaign | Off | ₹2,829 | 255 | 27 | 3 | ₹943 | 1.27 | 1 |
| `120259869336800001` | Carousel 4 Sales Campaign | Off 18 Dec 5:52 PM | ₹2,726 | 549 | 67 | 9 | ₹303 | 4.17 | 9 |
| `120259885079010001` | 5 set Sales Campaign | Off | ₹1,899 | 210 | 8 | 0 | – | – | 0 |
| `120259977474070001` | Holiday Collection Sales Campaign out of kerala | Off 20 Dec 12:15 AM | ₹1,083 | 53 | 3 | 0 | – | – | 0 |
| `120259884052620001` | Influences Sales Campaign | Off | ₹796 | 67 | 14 | 1 | ₹796 | 1.73 | 1 |
| `120260007794560001` | blue holiday Sales Campaign | Off 23 Dec 10:12 AM | ₹736 | 19 | 0 | 0 | – | – | 0 |
| `120259940720920001` | Influences Sales Campaign | Off | ₹698 | 52 | 12 | 0 | – | – | 0 |
| `120260011730910001` | new carousel Sales Campaign | Active | ₹679 | 41 | 2 | 1 | ₹679 | 1.59 | 0 |
| `120259978065000001` | Influences Sales Campaign - juwana | Off | ₹462 | 29 | 1 | 0 | – | – | 0 |
| `120260035923180001` | melbam Sales Campaign - | Active (created 23 Dec) | ₹193 | 27 | 1 | 1 | ₹193 | 3.48 | – |
| `120260039316430001` | Short nighty Sales Campaign | Preparing (created 23 Dec) | ₹0 | – | – | – | – | – | – |

CSV: [meta-ads-by-campaign-2026-12-23.csv](data/meta-ads-by-campaign-2026-12-23.csv)

## What this audit can't tell you

- **Profit.** Product margin and returned orders aren't included.
- **Why each campaign was switched off.** Meta records when and from which account, not the reason.
- **Audience settings and landing pages.** They weren't opened.
- **Campaigns whose IDs end in `0440`.** They aren't in this ad account's December list.
