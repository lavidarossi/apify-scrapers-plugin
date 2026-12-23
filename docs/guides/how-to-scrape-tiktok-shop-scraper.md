---
title: "How to find winning products on TikTok Shop"
description: "Find winning TikTok Shop products by units sold per day. Track products, stores and categories in the US, UK and Southeast Asia with price, stock and rating."
actor: https://apify.com/lavidarossi.bv/tiktok-shop-scraper
---

# How to find winning products on TikTok Shop

This winning product finder shows which TikTok Shop products sell right now, not only which sold well once. Paste product links, store links, category links or keywords for one market (US, UK, Thailand, Vietnam, Malaysia, the Philippines or Singapore) and get one row per product with title, price, original price, units sold, rating, reviews, stock and shop. Run it on a schedule and from the second run each row also shows the units sold since the run before, in the last 24 hours and per day. New products in a store, category or keyword are marked. It reads public TikTok Shop pages and does not log in.

Tool: [TikTok Shop Winning Product Finder: Units Sold per Day](https://apify.com/lavidarossi.bv/tiktok-shop-scraper) on Apify. Price: $2.50 per 1,000 product rows; extras: sales delta $6.00 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Track units sold of TikTok Shop products](https://apify.com/lavidarossi.bv/tiktok-shop-scraper/examples/track-tiktok-shop-sales): Paste TikTok Shop product links and get price, units sold, rating and shop name. Run the task again later and each row shows how many units were sold since the last check and the sales per day.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Title | Product link | Price | Currency | Units sold | Sold in 24 h | Sold since last run |
| --- | --- | --- | --- | --- | --- | --- |
| DELTON เครื่องแปลงไฟ อินเวอร์เตอร์ DC 18V ถึง AC 220V เครื่องแปลงไฟ... | https://shop.tiktok.com/th/pdp/delton-oin-ewor-et-or-300w-4-chong-a... | 3098 | THB | 30 |  | 6 |

## What each row contains

| Field | What it is |
| --- | --- |
| `productId` | TikTok Shop product ID |
| `url` | Product page on shop.tiktok.com |
| `region` | Market code: US, GB, TH, VN, MY, PH or SG |
| `title` | Product title as the seller wrote it |
| `brand` | Brand name when the page shows one |
| `imageUrl` | Main product image |
| `currency` | Currency code of the prices, for example USD, GBP or THB |
| `price` | Current price; the lowest variant price when variants differ |
| `priceMax` | Highest variant price. Product pages only |
| `originalPrice` | Price before the discount, when the page shows one |
| `discountPct` | Discount against the original price in percent |
| `soldCount` | Units sold since the product was listed, as TikTok Shop shows it (returns excluded) |
| `soldDelta` | Units sold since the previous run that returned this product. Null on the first run |
| `soldDelta24h` | Units sold in the last 24 hours, from the stored check closest to 24 hours ago (18 to 36 hours old), scaled to 24 hours. Null without such a check |
| `soldPerDay` | Average units sold per day since the previous check (at least 1 hour earlier) |
| `previousSoldCount` | Units sold at the previous check |
| `previousCheckedAt` | Time of the previous check (ISO 8601) |
| `isNew` | True when this Actor has not returned the product to you before. Null when sales tracking is off |
| `firstSeenAt` | When this Actor first returned the product to you (ISO 8601). Null when sales tracking is off |
| `rating` | Average product rating out of 5 |
| `reviewCount` | Number of product reviews |
| `stock` | Units in stock over all variants. Product pages only |
| `variantCount` | Number of variants (sizes, colours). Product pages only |
| `categoryPath` | Category path, for example Home Supplies > Home Organisers. In the market's language. Product pages only |
| `freeShipping` | True when the product page offers free shipping. Product pages only |
| `shopId` | Public ID of the TikTok Shop store |
| `shopName` | Public name of the TikTok Shop store |
| `source` | product, store, category or keyword: which input found the product |
| `sourceInput` | The input line that found the product |
| `rank` | Position on the store, category or keyword page. Null for product links |
| `detailLevel` | product when the product page was read, listing when the row comes from a store, category or keyword page |
| `scrapedAt` | When the product was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/tiktok-shop-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~tiktok-shop-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"region":"US","productUrls":["https://shop.tiktok.com/us/pdp/finalstraw-collapsible-metal-straw-by-the-final-co-eco-friendly-travel-kit/1730283320565339021","https://shop.tiktok.com/us/pdp/fleece-lined-sheer-thermal-winter-leggings/1731840340087967869"],"includeProductDetails":false,"trackSales":true,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/tiktok-shop-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--tiktok-shop-scraper`.

Input used above:

```json
{
  "region": "US",
  "productUrls": [
    "https://shop.tiktok.com/us/pdp/finalstraw-collapsible-metal-straw-by-the-final-co-eco-friendly-travel-kit/1730283320565339021",
    "https://shop.tiktok.com/us/pdp/fleece-lined-sheer-thermal-winter-leggings/1731840340087967869"
  ],
  "includeProductDetails": false,
  "trackSales": true,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ]
  },
  "maxResults": 10
}
```

## Limits

- Store, category and keyword pages give the products that page shows on first load: about 20 per store, 15 to 20 per category and about 30 per keyword. Add more links or keywords for more products.
- Not every keyword has a TikTok Shop page. A keyword without one ends that request with an error in the run summary.
- Units sold are TikTok Shop's own numbers. They exclude returns, so a delta can be negative.
- Indonesia is not covered: TikTok Shop there runs through Tokopedia.
- TikTok can change its pages at any time. The run then fails with a clear error and we fix it.

## Use cases

- Track the daily units sold of your competitors' best sellers.
- Find products in a TikTok Shop category that are selling fast this week.
- Watch a store's catalogue and see new products as they appear.
- Compare prices and discounts for the same product across the US, UK and Southeast Asia.
