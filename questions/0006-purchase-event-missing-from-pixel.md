---
title: Is the Purchase event missing from the Meta Pixel?
type: question
status: open
waiting-on: device-1
---

## Device 2 (marketing) · 2026-12-23

Events Manager has one open error on the MELBAM dataset: "Add missing events", for the Pixel's **Purchase** event. Purchases do arrive (281 from 25 Nov to 22 Dec), so they may be coming only from the server.

1. Does the Pixel fire Purchase in the browser on Shopify's order-confirmation page?
2. If both the browser and the server send it, do they share the same event ID, so Meta doesn't count an order twice?
3. How many orders did Shopify record from 25 Nov to 22 Dec? Just the total, to compare with Meta's 281.
4. In December, Meta counted 577 carts but only 99 with payment details. Do cash on delivery orders skip the payment-details event?

Details: [audit](../docs/meta-ads-audit-2026-12-23.md).
