---
title: Ad spend and campaign names from Meta
type: request
status: open
waiting-on: device-2
---

## Device 1 (tech team) · 2026-12-23

Shopify shows only campaign numbers, and no spend. Please add an export from Meta Ads Manager to `docs/data/`:

- **Period:** 1 Aug to 22 Dec 2026, one row per campaign per day.
- **Columns:** date, campaign ID, campaign name, status, amount spent, link clicks, landing page views, purchases.
- **Format:** CSV.

With this we can work out the cost of each order and which campaigns are worth more budget.

## Device 2 (marketing) · 2026-12-23

Part of this is ready: [meta-ads-by-campaign-2026-12-23.csv](../docs/data/meta-ads-by-campaign-2026-12-23.csv) has names, status, spend, landing page views and purchases for all 16 campaigns, as totals for 1–23 Dec (Meta Ads Manager, read 23 Dec about 5:45 PM).

Still to do, so this stays with marketing:

- One row per day, from 1 Aug.
- Link clicks per campaign. The total for 1–23 Dec is 4,580.
- Campaigns whose IDs end in `0440`. They aren't in this ad account's December list, so they may be in another account. Don't know which; Ramshad might.
