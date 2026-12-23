---
title: "How to scrape Tmall and Taobao products with prices in USD"
description: "Search Taobao and Tmall products by keyword, category or shop and export titles, prices in CNY and USD, images and shop names. No account or cookies needed."
actor: https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper
---

# How to scrape Tmall and Taobao products with prices in USD

Tmall scraper and Taobao scraper in one. Give keywords in Chinese or English, category IDs, shop IDs or Taobao catalogue links, and get one row per product: the full title, the price in CNY and in USD, the promo label, free shipping, the main image, the category and the shop. Sort by best sellers or by lowest price. Turn on details for the image gallery, the category path, the ships-from city, whether it is Tmall or Taobao, and the review count. Prices are converted with the European Central Bank reference rate of the day, and every row says which rate and date it used. It reads Taobao's public catalogue pages, so it needs no account and no cookies. Taobao shows visitors the first 20 products per keyword and sort order, or 60 for a shop.

Tool: [Tmall Scraper & Taobao Scraper: Product Prices in USD](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper) on Apify. Price: $1.80 per 1,000 product rows; extras: product detail $1.50 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Find best selling Taobao and Tmall products by keyword](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper/examples/taobao-best-sellers-search): Searches Taobao and Tmall for a keyword sorted by sales and returns title, price in CNY and USD, promo label, free shipping, shop and link. Chinese words work best; the example is Bluetooth earphones.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Title | Price (USD) | Price (CNY) | Promo | Free shipping | Shop | Platform |
| --- | --- | --- | --- | --- | --- | --- |
| 爱国者蓝牙耳机半入耳式2026新款降噪高音质无线运动超长续航游戏 | 17.72 | 118 |  | false | 腔调会员精选旗舰店 | tmall |

## What each row contains

| Field | What it is |
| --- | --- |
| `itemId` | Taobao item ID (the id in item.taobao.com/item.htm?id=...) |
| `title` | Product title as Taobao shows it |
| `url` | Taobao product link; Taobao forwards Tmall items to detail.tmall.com |
| `catalogueUrl` | Public catalogue page of the product (www.taobao.com/list/item/...), readable without an account |
| `catalogueCode` | Code Taobao uses for the product in catalogue links; pass it back as a /list/item/<code>.htm link |
| `platform` | tmall or taobao. Null when details are off |
| `priceCny` | Current price in Chinese yuan, promo included |
| `priceUsd` | priceCny converted to US dollars with fxRateCnyToUsd, rounded to cents |
| `promoLabel` | Promo label Taobao shows, for example 特价秒杀 (flash sale). Null when there is none |
| `freeShipping` | True when Taobao marks the product as free shipping |
| `imageUrl` | Main product image |
| `images` | All product images. Null when details are off |
| `categoryId` | Taobao category ID of the product |
| `rootCategoryId` | Top-level Taobao category ID |
| `categoryPath` | Category names from top to bottom. Null when details are off |
| `shipsFrom` | City or province the product ships from, for example 广东深圳. Null when details are off |
| `shopId` | Public Taobao shop ID |
| `shopName` | Public shop name |
| `reviewCountLabel` | Review count band Taobao shows, for example 5000+ or 7万+ (7万 = 70,000). Null when details are off or Taobao shows none |
| `positiveRatingPct` | Share of positive ratings Taobao shows. Null when details are off or Taobao shows none |
| `position` | Position on the Taobao page it was found on (1 = first) |
| `matchingProducts` | Products Taobao counts for the keyword, category or shop |
| `sourceType` | keyword, category, shop or item |
| `sourceInput` | The keyword, category ID, shop ID or link the row was found with |
| `sortOrder` | Sort order of the page the row was found on. Null for item links |
| `fxRateCnyToUsd` | US dollars per Chinese yuan used for the USD prices |
| `fxSource` | Where the exchange rate comes from |
| `fxDate` | Date of the exchange rate (YYYY-MM-DD) |
| `detailFetched` | True when the product page was read for this row (charged as a product detail) |
| `scrapedAt` | When the row was fetched (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~taobao-tmall-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchTerms":["蓝牙耳机"],"sortOrders":["sales-des"],"includeDetails":false,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"],"apifyProxyCountry":"US"},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/taobao-tmall-product-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--taobao-tmall-product-scraper`.

Input used above:

```json
{
  "searchTerms": [
    "蓝牙耳机"
  ],
  "sortOrders": [
    "sales-des"
  ],
  "includeDetails": false,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ],
    "apifyProxyCountry": "US"
  },
  "maxResults": 10
}
```

## Limits

- Up to 20 products per keyword or category and sort order, and up to 60 per shop and sort order (Taobao's page for signed-out visitors).
- No SKU variants, stock, monthly sales or review texts.
- Numeric item IDs and item.taobao.com or detail.tmall.com links are not accepted.
- Taobao shortens some titles on product pages; rows from keyword, category and shop pages keep the full title.
- Shop pages on world.taobao.com show titles in traditional Chinese.
- Prices are the prices Taobao shows; coupons and promos can change the price at checkout.
- Taobao can change these pages at any time. The run then fails with a clear error and we fix it.

## Use cases

- Find the best-selling Taobao and Tmall products for a keyword and compare their USD prices with Amazon or your own shop.
- Watch the prices and promo labels of a Taobao shop every week.
- Build a product research sheet per Taobao category with images and links.
- Feed Taobao prices in USD into a sourcing or margin calculation.
