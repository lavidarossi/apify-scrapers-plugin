---
title: "How to scrape products and stock from a WooCommerce store"
description: "Export products, prices, SKUs, stock and variations of WooCommerce stores to CSV or JSON, or monitor price changes and products that sell out or come back."
actor: https://apify.com/lavidarossi.bv/woocommerce-products-scraper
---

# How to scrape products and stock from a WooCommerce store

This WooCommerce scraper reads the public Store API of a shop and gives you one row per product: name, SKU, price, regular price, sale flag, currency, stock, categories, tags, attributes, images and rating. Turn on variations for the price, SKU and stock of every size or colour. With Track changes on it works as a WooCommerce stock monitor and price monitor: a scheduled run returns only new products, removed products, price changes, and products that sold out or came back. Give it store domains; a shop without the public Store API is skipped with the reason and costs nothing. Plain HTTP requests, no browser.

Tool: [WooCommerce Scraper & Stock Monitor: Products, Prices, Sales](https://apify.com/lavidarossi.bv/woocommerce-products-scraper) on Apify. Price: $1.20 per 1,000 product rows; extras: change detected $0.30 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Export products from a WooCommerce store to CSV or Excel](https://apify.com/lavidarossi.bv/woocommerce-products-scraper/examples/export-woocommerce-products): Reads the public product feed of a WooCommerce store and returns name, SKU, price, sale price, stock status, categories and images. The example exports 20 products from the WordPress swag store.
- [Check which sizes a WooCommerce store has in stock](https://apify.com/lavidarossi.bv/woocommerce-products-scraper/examples/woocommerce-sizes-in-stock): Searches a WooCommerce store for a product word and returns every matching product with its variations: size or colour, SKU, price and in stock or not. The example checks shirts.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Store | Name | SKU | Price | Regular price | Currency | On sale |
| --- | --- | --- | --- | --- | --- | --- |
| mercantile.wordpress.org | WordPress Ski Club Canvas Tote | A8C-183 | 885 | 885 | THB | false |
| mercantile.wordpress.org | CTRL Task Pad | A8C-180 | 409 | 409 | THB | false |
| mercantile.wordpress.org | Flannel Shirt |  | 1634 | 1634 | THB | false |

## What each row contains

| Field | What it is |
| --- | --- |
| `store` | Store host name |
| `productId` | WooCommerce product ID |
| `name` | Product name |
| `url` | Product page |
| `sku` | Stock keeping unit, null when the store sets none |
| `type` | Product type: simple, variable, grouped, external or a type added by a plugin (such as bundle) |
| `price` | Current price in the store currency: the sale price while the product is on sale, for variable products the lowest variation price |
| `regularPrice` | Price without a sale; higher than price while onSale is true |
| `priceMin` | Lowest current price over all variations (equals price for other products) |
| `priceMax` | Highest current price over all variations (equals price for other products) |
| `currency` | ISO 4217 currency code the store answered with |
| `onSale` | True when the product is on sale |
| `inStock` | True when the product can be bought now |
| `onBackorder` | True when the product is sold on backorder |
| `averageRating` | Average review rating from 0 to 5 as the store reports it; 0 when there are no reviews (see reviewCount) |
| `reviewCount` | Number of reviews |
| `categories` | Category names |
| `tags` | Tag names |
| `attributes` | Product attributes: name, values and whether they make variations |
| `variationCount` | Number of variations (0 for products without variations) |
| `variations` | With Include variations on: variation ID, SKU, options, price, regular price, on sale, in stock and link per variation. Null when off or for products without variations |
| `imageUrl` | First product image |
| `imageUrls` | All product image links |
| `shortDescription` | Short description as plain text |
| `description` | Full description as plain text, page-builder shortcodes and wishlist buttons removed |
| `changeType` | Only with Track changes: new, removed, price-changed, out-of-stock or back-in-stock |
| `previousPrice` | Only with Track changes: the price at the run before (null for new products) |
| `previousInStock` | Only with Track changes: in stock at the run before (null for new products) |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/woocommerce-products-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~woocommerce-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"stores":["mercantile.wordpress.org"],"maxProductsPerStore":10,"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/woocommerce-products-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--woocommerce-products-scraper`.

Input used above:

```json
{
  "stores": [
    "mercantile.wordpress.org"
  ],
  "maxProductsPerStore": 10,
  "maxResults": 10
}
```

## Limits

- Only stores with the public WooCommerce Store API (/wp-json/wc/store/v1/products, or /?rest_route= when /wp-json/ is missing) work. Stores that switched it off are skipped; product pages are not crawled as a fallback.
- Stores behind bot protection (Cloudflare challenge, Wordfence, Sucuri and similar) may refuse server requests. A store that answers HTTP 401 or 403 is skipped with the status in the reason; one that keeps answering 429 or 503 is listed as failed after the retries. The Actor does not try to get around a refusal and has no proxy option.
- Prices are in the currency the store serves to the server that runs the Actor. Some stores switch currency or tax display by visitor location; the currency field shows which one you got.
- Stock is in stock or not, plus backorder. Exact stock quantities are not in the Store API.
- Price changes are compared on the product price (for variable products the lowest variation price), not per variation. With On sale only or In stock only on, a product that leaves the filter is reported as removed.
- A store that does not answer at all is tried 5 times with a 30-second limit each, so it holds up its share of the run for about 3 minutes before it is given up. Other stores are read meanwhile (4 at a time).
- Change tracking: at most 100,000 products per store and filter set. What is remembered is kept in your Apify account, so two tasks that track the same store with the same filters share it.
- Maximum results is 1,000 by default. Raise it to export a large catalogue.

## Use cases

- Watch competitor prices and stock on a schedule with Track changes.
- Export a WooCommerce catalogue with SKUs and variation prices to a spreadsheet.
- Find which products a store puts on sale, adds or drops.
- Compare prices of the same product across several WooCommerce shops.
