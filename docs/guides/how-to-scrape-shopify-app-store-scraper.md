---
title: "How to track Shopify app rankings, pricing and ratings"
description: "Track Shopify apps: category rankings, pricing plans, ratings and new apps from the Shopify App Store. Get only what changed since the last run."
actor: https://apify.com/lavidarossi.bv/shopify-app-store-scraper
---

# How to track Shopify app rankings, pricing and ratings

This Shopify app tracker reads the public Shopify App Store (apps.shopify.com) and gives you one row per app: its position in the category, every pricing plan with price, period, trial and features, the rating with the number of reviews per star, the developer, the Built for Shopify badge, launch date, languages, integrations and categories. Give it app links, category links, or all apps in the store's sitemap. With Track changes on, a scheduled run saves only new apps and apps that changed, with a list of what changed: a new price, an extra plan, a rating drop or a lost badge. No Shopify account is needed, and no review texts or reviewer names are collected.

Tool: [Shopify App Tracker: App Store Rankings, Pricing & Ratings](https://apify.com/lavidarossi.bv/shopify-app-store-scraper) on Apify. Price: $2.00 per 1,000 app rows; extras: change detected $1.00 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Compare Shopify product review apps](https://apify.com/lavidarossi.bv/shopify-app-store-scraper/examples/product-review-apps): Reads Judge.me and the top apps in the product reviews category of the Shopify App Store with rating, number of reviews, price, free plan and rank in the category.
- [Compare pricing plans of Shopify apps](https://apify.com/lavidarossi.bv/shopify-app-store-scraper/examples/shopify-app-pricing-plans): Gets every pricing plan of a list of Shopify apps with plan name, monthly price, free plan and free trial. The example compares Judge.me, Loox and Okendo.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| App | Developer | Rating | Reviews | Lowest paid USD | Price currency | Free plan |
| --- | --- | --- | --- | --- | --- | --- |
| Judge.me Product Reviews App | Judge.me | 5 | 51145 | 14.99 | THB | true |
| EC ‑ Google Reviews | Entangle Commerce | 5 | 629 | 4.99 | THB | true |
| Reputon Google Reviews | Reputon | 5 | 1584 | 6.98 | THB | false |

## What each row contains

| Field | What it is |
| --- | --- |
| `appHandle` | App handle, the last part of the app link |
| `name` | App name |
| `url` | App page on apps.shopify.com |
| `priceCurrency` | Currency the paid plans were shown in (USD with the default US proxy); null when no plan has a price |
| `appId` | Public 32-character app key from the install button |
| `tagline` | Headline of the listing |
| `description` | Listing description as plain text |
| `highlights` | Feature bullet points of the listing |
| `developerName` | Developer (Shopify partner) name |
| `developerUrl` | Developer page on apps.shopify.com |
| `developerWebsite` | Website link the developer lists |
| `rating` | Average rating out of 5; null when the app has no reviews |
| `reviewCount` | Number of reviews |
| `ratingCounts` | Number of reviews per star: star5, star4, star3, star2, star1 |
| `pricingSummary` | Pricing line of the listing, for example Free plan available. Free trial available. |
| `hasFreePlan` | True when the listing offers a free plan |
| `hasFreeTrial` | True when the listing or a plan offers a free trial |
| `lowestPaidPriceUsd` | Lowest price of a paid plan in USD; null when no plan has a price |
| `plans` | Pricing plans: name, priceText, price, currency, period, priceUsd, priceUsdEstimated, trial, features |
| `builtForShopify` | True when the listing shows the Built for Shopify badge |
| `buildAward` | Build Award line with its year, for example 2025 Build Award winner |
| `launchedAt` | Launch date (YYYY-MM-DD) |
| `languages` | Languages the app supports |
| `worksWith` | Apps and Shopify features the listing says it works with |
| `categories` | Categories of the listing, each with name and slug |
| `iconUrl` | App icon |
| `foundVia` | url, category or sitemap |
| `sourceCategory` | Category slug the app was found in |
| `categoryRank` | Position of the app in that category (1 = first) |
| `sitemapLastmod` | Last change date from the sitemap, when found there |
| `changeType` | With Track changes on: first-seen, changed or unchanged; otherwise null |
| `changes` | With Track changes on: each changed field with its value before and after (first-seen: every tracked field, before null); otherwise null |
| `scrapedAt` | When the page was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/shopify-app-store-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~shopify-app-store-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"appUrls":["https://apps.shopify.com/judgeme"],"categories":["marketing-and-conversion-social-trust-product-reviews"],"maxAppsPerCategory":5,"maxResults":10,"proxyConfiguration":{"useApifyProxy":true}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/shopify-app-store-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--shopify-app-store-scraper`.

Input used above:

```json
{
  "appUrls": [
    "https://apps.shopify.com/judgeme"
  ],
  "categories": [
    "marketing-and-conversion-social-trust-product-reviews"
  ],
  "maxAppsPerCategory": 5,
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

## Limits

- Shopify shows plan prices in the currency of the reader's location, so prices depend on where the run reads from. The default input uses Apify Proxy with US addresses to get USD; USD from the platform was not yet confirmed in a run, so check priceCurrency. The example rows above were read from a Thai address without a proxy and show THB. When a page is not in USD, the run log warns once, priceUsd is computed with the exchange rate printed on the page and priceUsdEstimated is true. That rate has 4 decimals, so the estimate can be about 0.2% off the USD list price (509.83 THB gave 14.99 for a USD 15 plan).
- Only the plans shown on the listing are read. Some developers list more options on their own website (the listing links them as See all pricing options).
- A category link must be a category that lists apps. Top categories such as marketing-and-conversion have no app list (HTTP 404) and are skipped with a message.
- Category position is the order the store shows when the page is read. The store can change that order at any time.
- An app you give as a link and that is also in a category you give is read once and saved as a link row (foundVia url) without its category position. The other apps of the category keep their positions.
- All apps from the sitemap means about 26,700 app pages (26,688 on 2026-12-06). The Actor reads at most 120 pages per minute, so that takes at least 3.7 hours. Use Maximum results or Sitemap: updated since to keep runs short.
- Track changes keeps one record per app in your Apify account (key-value store shopify-app-store-seen), so tasks that read the same app share it. Review count changes are changes too, so popular apps change almost every day.
- Reviews themselves (texts, reviewer store names) are not exported.
- Shopify can change the page layout at any time. The run then fails with a clear parse error instead of saving empty rows.

## Use cases

- Map a category: every app in it with its position, price points, rating and review volume.
- Watch competitor apps for price changes, new plans, rating drops or a new Built for Shopify badge, on a schedule.
- Find gaps: categories where the top apps have few reviews, low ratings or no free plan.
- Build a list of app developers in a niche for partnership research.
