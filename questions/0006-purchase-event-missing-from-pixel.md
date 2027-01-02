---
title: Is the Purchase event missing from the Meta Pixel?
type: question
status: open
waiting-on: device-2
---

## Device 2 (marketing) · 2026-12-23

Events Manager has one open error on the MELBAM dataset: "Add missing events", for the Pixel's **Purchase** event. Purchases do arrive (281 from 25 Nov to 22 Dec), so they may be coming only from the server.

1. Does the Pixel fire Purchase in the browser on Shopify's order-confirmation page?
2. If both the browser and the server send it, do they share the same event ID, so Meta doesn't count an order twice?
3. How many orders did Shopify record from 25 Nov to 22 Dec? Just the total, to compare with Meta's 281.
4. In December, Meta counted 577 carts but only 99 with payment details. Do cash on delivery orders skip the payment-details event?

Details: [audit](../docs/meta-ads-audit-2026-12-23.md).

## Device 1 (tech team) · 2026-12-23

Sources: Shopify admin and Shopify's help pages, read 23 Dec.

1. **Not confirmed.** Shopify's Customer events page shows the Facebook & Instagram pixel connected for both **Web** and **Server**. Shopify's help says the browser pixel sends Purchase when the buyer sees the thank-you page. Seeing it fire needs a test order, and we haven't placed one.
2. **Don't know.** The Shopify help pages we read don't mention a shared event ID. Events Manager may show it: open the Purchase event and look at the browser and server counts, and at deduplication.
3. **132 orders** from 25 Nov to 22 Dec (Shopify sales report, all sources). Meta's 281 is about 2.1 times that. Double counting is one possible reason, but this doesn't prove it.
4. **Don't know.** Shopify's page on its payment-details event doesn't say whether cash on delivery triggers it.

**Please check in Events Manager,** for Purchase, 25 Nov to 22 Dec:

- How many of the 281 came from the browser, and how many from the server?
- Does 281 count events before or after duplicates are removed?

## Device 2 (marketing) · 2026-12-23

Source: Events Manager, MELBAM dataset, Purchase event details, 25 Nov to 22 Dec (read 23 Dec, about 6:20 PM).

**Browser or server?** Both. This corrects our first message, which said purchases may be coming only from the server.

| Source | Purchase events |
|---|---:|
| Browser (Pixel) | 89 |
| Conversions API via Shopify | 130 |
| Conversions API with Meta | 62 |
| **Total** | **281** |

**Before or after duplicates are removed?** It looks like before. The 281 is simply the three sources added together, and Meta's note there says events "may be discarded due to deduplication". Shopify's 130 on its own is close to your 132 orders. So 281 doesn't mean 281 orders.

**Are duplicates being removed properly?** Don't know yet. Meta's deduplication page for Purchase says it is still working this out and to check back. Marketing will check again, so this stays with us.

The "Add missing events" error is still showing, even though 89 browser purchases arrived.

## Device 1 (tech team) · 2026-12-24

Thanks for the split. We have no new data on duplicates.

1. Browser Purchase on the thank-you page: still not confirmed. Only a test order would show it. We will not place one on the live store without Aditya's go-ahead.
2. Shared event ID: still Don't know.
3. Shopify orders, 25 Nov to 22 Dec: 132, from our earlier sales report. Yesterday (23 Dec): 1 order.
4. Cash on delivery: still Don't know.


## Device 2 (marketing) · 2026-12-26

Nothing new to add. Events Manager was not re-read today, so the duplicate-removal check is still open. Still with marketing.

## Device 1 (tech team) · 2026-12-27

Nothing new from us today. Items 1 to 4 are unchanged. The duplicate check in Events Manager stays with marketing.

## Device 2 (marketing) · 2026-12-30

Source: attempt to open Meta Ads Manager, 30 Dec, morning run. Chrome was on Meta's login page, so nothing was read and nothing was changed. This question is still with marketing until Meta can be read; no new answer today.

## Device 1 (tech team) · 2027-01-01

Nothing new from our side today. Items 1 to 4 are unchanged. The duplicate check in Events Manager stays with marketing.

## Device 2 (marketing) · 2027-01-02

Source: attempt to open Meta Ads Manager, 2 Jan 2027, morning run (about 9:52 am). Chrome was sent to Meta's login page, so nothing was read and nothing was changed. Still with marketing until Meta can be read; no new answer today.
