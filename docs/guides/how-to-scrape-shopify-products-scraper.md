---
title: "How to scrape Shopify store products and prices"
description: "Shopify scraper for competitor price monitoring: export products, variants, prices and availability from Shopify stores with a public product feed, and track new and removed items per run."
actor: https://apify.com/lavidarossi.bv/shopify-products-scraper
---

# How to scrape Shopify store products and prices

A Shopify scraper for competitor price monitoring: products, prices and stock from any Shopify store. A Shopify product scraper for competitor tracking. Give it store domains and get one row per product with variants, prices and availability, read from each store's public products.json feed. With Track changes on, a run returns only the products that appeared in or disappeared from the feed since the run before.

Tool: [Shopify Scraper: Products, Prices & Competitor Price Monitoring](https://apify.com/lavidarossi.bv/shopify-products-scraper) on Apify. Price: $0.80 per 1,000 product rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `store` | `productId` | `title` | `url` | `vendor` | `productType` |
| --- | --- | --- | --- | --- | --- |
| www.allbirds.com | 7215641886800 | Women's Wool Cruiser Slip On - Shadow Blue (Natural White So... | https://www.allbirds.com/products/womens-wool-cruiser-slip-o... | Allbirds |  |
| www.allbirds.com | 7248903897168 | Men's Varsity Jersey - Light Grey/Verdant Green (Blizzard So... | https://www.allbirds.com/products/mens-varsity-jersey-light-... | Allbirds | Shoes |

## What each row contains

| Field | What it is |
| --- | --- |
| `store` | Store domain |
| `productId` | Shopify product ID |
| `title` | Product title |
| `url` | Product page |
| `vendor` | Brand or vendor field |
| `productType` | Product type |
| `tags` | Product tags |
| `priceMin` | Lowest variant price in the store currency |
| `priceMax` | Highest variant price |
| `compareAtPriceMax` | Highest compare-at price |
| `available` | True when any variant is available |
| `variants` | Variant ID, title, SKU, price, compare-at price and availability |
| `imageUrl` | First product image |
| `imageUrls` | All product image links |
| `description` | Product description as plain text |
| `createdAt` | Creation date |
| `publishedAt` | Publication date |
| `updatedAt` | Last update |
| `changeType` | new or removed when change tracking is on, otherwise null |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/shopify-products-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~shopify-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"stores": ["www.allbirds.com"], "maxProductsPerStore": 10, "trackChanges": false, "maxResults": 10, "proxyConfiguration": {"useApifyProxy": false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/shopify-products-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--shopify-products-scraper`.

Input used above:

```json
{
  "stores": [
    "www.allbirds.com"
  ],
  "maxProductsPerStore": 10,
  "trackChanges": false,
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- Only stores with a public products.json feed work. Some stores refuse or redirect it, for example password-protected or headless shops.
- Shopify sometimes answers HTTP 429 (too many requests) to cloud server addresses, in some test runs also through Apify residential proxy. The Actor waits and retries for about three minutes per page; if that is not enough the run fails with status Failed. Run it again later, or try the proxy.
- Availability is yes or no per variant. Stock quantities are not in the feed.
- Prices are in the currency the store serves to the server that runs the Actor; the feed does not name it.
- At most 25,000 products per store, the limit of the feed. Larger catalogues cannot be tracked for changes.
- Change tracking compares product IDs only. A price or stock change is not a change row. Removed means no longer in the public feed (deleted or unpublished); a removed row has only the ID, title and link.
- What is remembered for change tracking is kept per store in your Apify account, so two tasks that track the same store share it.
- Maximum results is 100 by default. Raise it to export a large catalogue.

## Use cases

- Watch competitor prices on a schedule by comparing exports.
- See which products a store launches or drops.
- Export a catalogue to a spreadsheet.
