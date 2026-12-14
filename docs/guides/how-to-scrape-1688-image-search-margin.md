---
title: "How to scrape 1688 suppliers by image"
description: "1688 image search: find 1688 factory suppliers for a product photo, with CNY and USD prices, MOQ, sales, landed cost and gross margin per match."
actor: https://apify.com/lavidarossi.bv/1688-image-search-margin
---

# How to scrape 1688 suppliers by image

1688 image search for product sourcing. Give one or more product images (from 1688, Taobao or Tmall) and your sell price; the Actor finds the products 1688 shows as similar and returns one row per supplier match: title, price in CNY and USD, units sold, repurchase rate, supplier name, years on 1688, ships-from city and service badges. Every row also has the landed cost per unit (product + your shipping estimate + your fees) and, when you give a sell price, the gross profit and gross margin. Turn on details for the minimum order quantity, the price tiers and the unit weight.

Tool: [1688 Scraper: Image Search Product Sourcing + Margin](https://apify.com/lavidarossi.bv/1688-image-search-margin) on Apify. Price: $0.90 per 1,000 supplier match rows; extras: margin calculation $1.00 per 1,000. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Title | Price (USD) | Landed cost (USD) | Sell price (USD) | Gross margin (%) | Units sold | Supplier |
| --- | --- | --- | --- | --- | --- | --- |
| 狗狗磨牙洁齿咬棍橡胶带绳宠物玩具去牙垢解闷大中小型犬通用跨境 | 0.21 | 2.91 | 9.99 | 70.9 | 6329 | 义乌市喵鲸宠物用品有限公司 |

## What each row contains

| Field | What it is |
| --- | --- |
| `offerId` | 1688 offer ID |
| `title` | Product title on 1688 |
| `offerUrl` | Product page on 1688 |
| `imageUrl` | Main image of the match |
| `priceCny` | Price per unit in Chinese yuan as 1688 shows it in the search |
| `priceUsd` | priceCny in US dollars with fxRateCnyToUsd, rounded to cents |
| `salesCount` | Units sold as 1688 shows it |
| `repurchaseRatePct` | Share of buyers who ordered again, as 1688 shows it |
| `supplierName` | Public company name of the supplier on 1688 |
| `supplierYears` | Years the supplier has had a 1688 TrustPass membership |
| `supplierScore` | 1688's composite supplier score (up to 5) |
| `shipsFrom` | City the product ships from, for example 浙江义乌市 |
| `services` | Service badges 1688 shows, for example 先采后付 (buy now, pay later) or 混批 (mixed batches) |
| `features` | Product feature tags 1688 shows |
| `isSuperFactory` | True when 1688 marks the supplier as a super factory |
| `isPowerfulMerchant` | True when 1688 marks the supplier as a powerful merchant (实力商家) |
| `moq` | Minimum order quantity. Null when details are off |
| `priceTiers` | Price per unit by order quantity: minQuantity, priceCny, priceUsd. Null when details are off |
| `unitWeightKg` | Weight per unit 1688 lists. Null when details are off or 1688 lists none |
| `sellPriceUsd` | Your sell price for this image. Null when you gave none |
| `productCostUsd` | priceUsd: the product part of the landed cost |
| `shippingUsd` | Shipping per unit: your per-unit estimate, or unit weight x your per-kg rate, or 0 |
| `feesUsd` | Fees per unit: fixed fees + sell price x fee percent |
| `landedCostUsd` | productCostUsd + shippingUsd + feesUsd |
| `grossProfitUsd` | sellPriceUsd - landedCostUsd. Null without a sell price |
| `grossMarginPct` | grossProfitUsd / sellPriceUsd x 100. Null without a sell price |
| `position` | Rank in 1688's similar-products list for this image (1 = most similar) |
| `sourceImageUrl` | The image this match was found for |
| `fxRateCnyToUsd` | US dollars per Chinese yuan used for the USD prices |
| `fxSource` | Where the exchange rate comes from |
| `fxDate` | Date of the exchange rate (YYYY-MM-DD) |
| `detailFetched` | True when the m.1688.com product page was read for this row |
| `scrapedAt` | When the row was fetched (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/1688-image-search-margin), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~1688-image-search-margin/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"imageUrls":["https://cbu01.alicdn.com/img/ibank/15418323391_1847764777.jpg"],"sellPricesUsd":[9.99],"maxResultsPerImage":20,"shippingPerUnitUsd":1.2,"shippingUsdPerKg":0,"feesPerUnitUsd":0,"feesPercentOfSellPrice":15,"includeDetails":false,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/1688-image-search-margin` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--1688-image-search-margin`.

Input used above:

```json
{
  "imageUrls": [
    "https://cbu01.alicdn.com/img/ibank/15418323391_1847764777.jpg"
  ],
  "sellPricesUsd": [
    9.99
  ],
  "maxResultsPerImage": 20,
  "shippingPerUnitUsd": 1.2,
  "shippingUsdPerKg": 0,
  "feesPerUnitUsd": 0,
  "feesPercentOfSellPrice": 15,
  "includeDetails": false,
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

- Matches come from 1688's similar-products list: up to 100 per image (5 pages of 20).
- Images from outside Alibaba's servers usually return no matches.
- Amazon and TikTok Shop product links are not accepted.
- The margin uses your shipping and fee inputs; import duties, VAT and currency fees are not included unless you add them to the fees.
- 1688 can show a slider check to some IP addresses. The Actor then retries the image with a new IP; it never solves the check.
- 1688 can change these pages at any time. The run then fails with a clear error and we fix it.

## Use cases

- Check the margin of a product you sell before you order: the cheapest 1688 suppliers for its photo, with landed cost and margin.
- Find the factory behind a Taobao or Tmall product and compare prices.
- Shortlist suppliers by units sold, repurchase rate and years on 1688.
- Run a list of product images every week and watch supplier prices.
