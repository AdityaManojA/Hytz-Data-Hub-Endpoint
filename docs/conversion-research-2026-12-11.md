# Conversion research: Indian D2C nightwear store on Shopify

Researched 11 Dec 2026, read-only. "Vendor claim" means a number published by whoever sells the product, not checked independently. "Unverified" means no source gave a number.

## 0. What the goal needs (store's own funnel)

25,098 sessions → 1,137 add to cart (4.5%) → 573 checkout (50.4%) → 160 orders (27.9%). A 12% relative lift means about +19 orders on the same traffic. Either change alone gets there:
- **Checkout completion 28% → 31%:** 573 × 0.31 = 178 orders.
- **Add to cart 4.5% → 5.0%:** about 176 orders.

Checkout is the biggest leak, and it is the step GoKwik targets.

## 1. GoKwik and alternatives

**What GoKwik does** (Shopify App Store, "Kwik COD & Checkout"):
- OTP login, then a prefilled address.
- COD controls: block COD by pincode, COD fees, partial COD, OTP or confirmation calls, "RTO Intelligence" risk scoring.
- Discounts for paying online, upsells, cart recovery, WhatsApp order updates.
- GoKwik Payments for UPI and cards.

Rated 4.7 from 392 reviews. Some 1-star reviews cite slow support, and one says enabling the checkout broke the store's checkout until it was disabled.

**Cost:** the listing shows "Emerging" at about Rs 3,237/month (billed in USD), plus "3.5% applicable on transactions by payment aggregator". Other versions of the listing say "plans from $9.99" and "flat 2.5%", so pricing has changed. At an AOV of Rs 1,038, 3.5% is about Rs 36 per prepaid order. Get a written quote that says whether COD orders are charged too.

**How it installs; plan question:** Shopify's docs say apps that customize the information, shipping and payment checkout pages need **Shopify Plus**. Lower plans can only customize the thank-you and order-status pages. So on non-Plus stores, Indian checkout apps run **their own checkout layer**: a theme app embed takes over the Checkout or Buy Now button, and orders are pushed into Shopify through the API. That description comes from Shopify community threads, so it is secondary. GoKwik publishes no Plus requirement.

Before signing, get these confirmed in writing:
- that it works on the current plan;
- whether Shopify's third-party transaction fee applies (debated in community threads, unresolved);
- that bundle apps still work (merchants report that bundles built on Cart Transform Functions fail in these checkouts).

**Vendor claims** (GoKwik case studies):
- Snitch: +40% checkout conversion.
- Ek by Ekta Kapoor: about +28%; prepaid 43.75% → 51.78%.
- A fashion "legacy brand": RTO 40% → 21%.

These are larger brands. Expect less, and measure it yourself.

**Alternatives:**
- **Razorpay Magic Checkout:**
  - Offers prefill ("200M+ addresses", vendor claim), COD risk nudges, partial COD and RTO protection.
  - Razorpay's page lists a 0.75% / 0.65%* add-on per transaction.
  - Its Shopify app is rated **1.8 from 38 reviews**, mostly support complaints.
  - "Up to 40% uplift" is a vendor claim.
- **Shiprocket Checkout (Fastrr):**
  - Offers OTP-less/Truecaller login, prefill and a discount engine.
  - Checkout pricing is not public. Shiprocket's separate Address Prefill app costs $7.99/month.
  - Most sensible if shipping already runs through Shiprocket.
- **Native Shopify checkout:**
  - Shop Pay prefill, no extra fee, no conflicts with other apps.
  - No COD risk scoring.

**Why RTO decides the choice:** ClickPost FY2026 data puts RTO at 37.5% for COD vs 5.3% for prepaid, and fashion COD RTO at 21–32%. Judge any checkout by **delivered** orders, not orders placed.

## 2. Checkout drop-off causes and fixes

**Baymard abandonment reasons** (excluding "just browsing"; mostly US shoppers):

| Reason | % |
|---|---|
| Extra costs | 40% |
| Slow delivery | 20% |
| Distrust | 19% |
| Forced account | 18% |
| Long or complex checkout | 17% |
| Errors | 17% |
| Returns policy | 13% |
| Total cost not shown up front | 12% |
| Card declined | 10% |
| Too few payment methods | 9% |

Baymard estimates large sites could gain 35% in conversion from fixing checkout usability.

**India-specific drivers and fixes:**
- **COD:** offer it. Use a small COD fee or partial COD plus a prepaid discount instead of blocking COD.
- **Shipping-fee surprise:** show "Free delivery" or the exact fee on the product page and in the cart.
- **OTP and address-form friction:** one OTP, then prefill. Offer a fallback if the SMS doesn't arrive.
- **UPI failures:** use UPI intent (it opens the UPI app directly) and offer retry. Failure rates are unverified.
- **Trust:** show the brand, a WhatsApp contact, the returns line and payment badges in checkout.
- **Accounts:** keep guest checkout.

## 3. Product page fixes (mobile)

- **Size guidance:** 87% of mobile apparel sites don't give enough sizing information. Users who can't find the guide guess or abandon (Baymard, 2022). Put a size-guide link beside the selector, give cm and inches, the model's size worn, and a fit note.
- **Delivery date:** users want a date, not "3–5 days" (Baymard guideline 543). Add a pincode check that shows "Delivered by Mon 15 Dec" and whether COD is available.
- **Return/exchange line under the button:** 13% abandon over returns policy (Baymard).
- **Sticky add-to-cart:** common practice, but no primary Baymard figure was found (unverified). It must not hide the size selection.
- **Customer-photo reviews about fit and fabric:** impact unverified.
- **Bundles ("any 2 for Rs X"):** mainly lift AOV. Check they work in the new checkout.
- **Speed:** Instagram's in-app browser is the main browser here, so compress images and remove unused apps.

## 4. Landing pages for ads

- **Match the ad:** the page should show the same product, image and offer as the ad. Meta weighs the post-click experience in ad quality. This comes from Jon Loomer's write-up, not a Meta page (unverified at the primary level).
- **Where to send traffic:** single-product ads go to the product page. Range ads go to a narrow collection whose first screen matches the ad.
- **/collections/women (2,976 sessions, 0 sales):** stop sending ads there. Then:
  - sort it best-sellers first;
  - add filters for size, fabric and price with Shopify's free Search & Discovery app (it hides filters that don't apply);
  - show price and sizes on product cards.

## 5. Recovery

- **Shopify native abandoned-checkout automation:** the default wait is 10 hours and it only sends to marketing subscribers. Shorten the wait in Flow.
- **WhatsApp** (standard in India): send through Interakt, Wati or Gupshup, or GoKwik's built-in recovery. Send at 30–60 min, then at 24 h with a small offer. Recovery claims (Wati "up to 11.7%", blogs "15–25%") are vendor or unsourced. Test against a holdout group that gets no message.
- **Meta retargeting:** target people who added to cart or started checkout in the last 7–14 days, with creative showing the product plus COD or free delivery. Impact unverified.

## 6. Ranked actions

| # | Action | Impact | Effort | Step fixed | Measure |
|---|---|---|---|---|---|
| 1 | GoKwik pilot (prefill, OTP, COD + prepaid discount) after confirming plan, fees and bundles in writing | High | Med | Checkout → order | Before/after checkout completion (28%) and delivered orders |
| 2 | Show shipping fee / free delivery and COD on product page and in cart | High | Low | Cart → checkout → order | Checkout-reached rate (50%) |
| 3 | Pincode check with "Delivered by [date]" + COD | High | Low–Med | Product → cart | Add-to-cart rate (4.5%) |
| 4 | Send ads to product pages or narrow matching collections, not /collections/women | High | Low | Landing → cart | Cart rate by landing page (Shopify reports) |
| 5 | Size guide beside selector, model size worn, fit note | Med–High | Low | Product → cart | Add-to-cart rate; size exchanges |
| 6 | WhatsApp abandoned-checkout flow | Med | Low | Recovery | Recovered orders vs holdout |
| 7 | Exchange line + WhatsApp contact under button | Med | Low | Product → cart | Add-to-cart rate |
| 8 | Prepaid discount + partial COD instead of hard COD blocks | Med | Low | Checkout; RTO | Prepaid share, RTO % |
| 9 | Sticky mobile add-to-cart | Med (unverified) | Low | Product → cart | A/B add-to-cart rate |
| 10 | Collection filters, best-seller sort, sizes on cards | Med | Low | Collection → product | Collection → product click-through |
| 11 | Customer-photo reviews | Med (unverified) | Med | Product → cart | Add-to-cart rate |
| 12 | Shorter email recovery wait; Meta add-to-cart retargeting | Low–Med | Low | Recovery | Recovered checkouts; ROAS |

**Testing note:** about 160 orders in 4.5 months is too few for quick A/B tests on final conversion. Measure add-to-cart and checkout-reached rates instead, which have more events. Change one thing at a time, with before/after windows of at least 3–4 weeks.

## Sources
- [GoKwik "Kwik COD & Checkout", Shopify App Store](https://apps.shopify.com/kwikcheckout)
- [GoKwik case studies (vendor)](https://www.casestudies.com/company/gokwik)
- [Shopify help: checkout extensibility](https://help.shopify.com/en/manual/checkout-settings/checkout-extensibility)
- [Shopify community: third-party checkout fees](https://community.shopify.dev/t/how-do-gokwik-razorpay-magic-checkout-shopflo-bypass-shopify-s-3p-transaction-fees/37241)
- [Shopify community: checkout architecture in India](https://community.shopify.com/t/i-m-trying-to-understand-the-technical-payment-architecture-behind-some-of-the-third-party-checkout-solutions-in-india/673270)
- [Shopify community: bundle apps vs quick checkouts](https://community.shopify.com/t/quick-checkout-apps-gokwik-shiprocket-razorpay-not-supporting-bundle-apps-any-workaround/420736)
- [Razorpay Magic Checkout](https://razorpay.com/magic)
- [Razorpay app, Shopify App Store](https://apps.shopify.com/razorpay-checkout)
- [Shiprocket Checkout features](https://checkout.shiprocket.in/blog/features-of-checkout/)
- [Shiprocket Address Prefill app](https://apps.shopify.com/shiprocket-smart-address)
- [Baymard: cart abandonment](https://baymard.com/blog/cart-abandonment-rate)
- [Baymard: apparel size information](https://baymard.com/blog/apparel-size-information)
- [Baymard: delivery date vs speed](https://baymard.com/blog/shipping-speed-vs-delivery-date)
- [ClickPost: RTO statistics India](https://www.clickpost.ai/blog/ecommerce-rto-statistics-india)
- [Shopify help: Search & Discovery filters](https://help.shopify.com/en/manual/online-store/search-and-discovery/filters)
- [Shopify help: abandoned checkouts](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/abandoned-checkouts)
- [Wati WhatsApp cart recovery (vendor)](https://apps.shopify.com/wati-abandonedcart-recovery)
- [Jon Loomer: landing page and ad quality](https://www.jonloomer.com/qvt/your-landing-page-hurts-results/)
