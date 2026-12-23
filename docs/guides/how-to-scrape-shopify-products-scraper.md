---
title: "How to scrape a Shopify store with products.json"
description: "Export the products, prices, variants and SKUs of Shopify stores from their public products.json feed to CSV or JSON, or get only new and removed products."
actor: https://apify.com/lavidarossi.bv/shopify-products-scraper
---

# How to scrape a Shopify store with products.json

This Shopify products.json scraper reads the public product feed of a store and gives you the catalog as rows: title, link, vendor, type, tags, images, description, publish dates, and every variant with SKU, price, compare-at price and availability. Give it one or many store domains. With Track changes on, a scheduled run returns only the products a store added or removed since the run before, so you see the new products of a competitor. It reads robots.txt first and leaves alone a store that disallows the feed. A store without a public feed is skipped with the reason and costs nothing. Stock is yes or no per variant: quantities are not in the feed. No login, no browser.

Tool: [Shopify Products.json Scraper: Prices, Variants, New Products](https://apify.com/lavidarossi.bv/shopify-products-scraper) on Apify. Price: $0.80 per 1,000 product rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Export the product catalog of a Shopify store](https://apify.com/lavidarossi.bv/shopify-products-scraper/examples/allbirds-catalog): Reads the public products.json of a Shopify store and returns title, price, compare-at price, variants, availability and images. The example exports products of Allbirds.
- [Compare prices of two Shopify stores in one table](https://apify.com/lavidarossi.bv/shopify-products-scraper/examples/compare-two-shopify-stores): Reads the products of two or more Shopify stores and puts them in one table with store name, product type, price and discount. The example puts Allbirds next to ColourPop.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Store | Product ID | Title | Product link | Vendor | Type | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| www.allbirds.com | 7205165105232 | Anytime No Show Heel Grip Sock - Blizzard | https://www.allbirds.com/products/anytime-no-show-heel-grip | Allbirds | Apparel | ["allbirds::carbon-score => undefined","allbirds::cfId => color-fbc... |
| www.allbirds.com | 7204718084176 | Allbirds Wool Slipper - Light Tan | https://www.allbirds.com/products/allbirds-slipper | Allbirds | Shoes | ["01/27 RESTOCK","allbirds::carbon-score => undefined","allbirds::c... |
| www.allbirds.com | 6889961750608 | Anytime No Show Sock - Rugged Beige | https://www.allbirds.com/products/anytime-no-show-sock-rugged-beige | Allbirds | Socks | ["allbirds::carbon-score => 0.71","allbirds::cfId => color-anytime-... |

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
  -d '{"stores":["www.allbirds.com"],"maxProductsPerStore":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/shopify-products-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--shopify-products-scraper`.

Input used above:

```json
{
  "stores": [
    "www.allbirds.com"
  ],
  "maxProductsPerStore": 10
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
