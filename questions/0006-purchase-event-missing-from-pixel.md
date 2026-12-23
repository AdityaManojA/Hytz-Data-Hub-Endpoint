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
