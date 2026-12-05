---
name: apify-scrapers
description: Pick and run the right lavidarossi.bv scraper on Apify for Google Ads Transparency, TikTok Shop, TikTok top ads, Taobao/Tmall, 1688 image search, keyword autocomplete, website tech stack, Google Play, and YouTube or TikTok transcripts. Use when the user asks for that data.
---

# Apify scrapers (lavidarossi.bv)

These are pay-per-result Actors on Apify. The plugin's MCP server exposes each one as a tool named
`lavidarossi-dot-bv--<actor-name>`. Running one costs the user money on their Apify account, so keep
`maxResults` as low as the task needs and say the expected cost before a large run.

## Which Actor for which question

| Use it when the user wants | Actor (tool) | Price |
| --- | --- | --- |
| the Google ads a company or domain runs (Search, YouTube, Display, Shopping), first and last shown dates, ad previews | [google-ads-transparency-scraper](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) | $1.50 per 1,000 ad result rows |
| TikTok Shop product data: price, units sold, rating, shop, or daily sales tracking for products, stores, categories or keywords | [tiktok-shop-scraper](https://apify.com/lavidarossi.bv/tiktok-shop-scraper) | $2.50 per 1,000 product rows; extras: sales delta $6.00 per 1,000 |
| Taobao or Tmall products by keyword, category, shop or link, with prices in CNY and USD | [taobao-tmall-product-scraper](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper) | $2.50 per 1,000 product rows; extras: product detail $1.50 per 1,000 |
| keyword ideas or long-tail phrases from autocomplete (Google, YouTube, Bing, Amazon, DuckDuckGo) per country | [keyword-suggestions-scraper](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) | $0.80 per 1,000 suggestion rows |
| which CMS, shop platform, framework, analytics, ad pixels, CDN or hosting a list of websites uses | [website-tech-stack-detector](https://apify.com/lavidarossi.bv/website-tech-stack-detector) | $1.50 per 1,000 website rows |
| the spoken text of a TikTok video or a direct mp4/mp3/m4a/webm link (Whisper transcription) | [short-video-transcript](https://apify.com/lavidarossi.bv/short-video-transcript) | $10.00 per 1,000 transcript rows; extras: extra minute $10.00 per 1,000 |
| top-performing TikTok ads by country, industry or objective from the TikTok Creative Center | [tiktok-top-ads-scraper](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) | $1.00 per 1,000 ad result rows |
| transcripts, captions or subtitles of YouTube videos, channels or playlists | [youtube-transcript-scraper](https://apify.com/lavidarossi.bv/youtube-transcript-scraper) | $1.80 per 1,000 transcript rows |
| factory suppliers on 1688 for a product photo, with landed cost and margin against a sell price | [1688-image-search-margin](https://apify.com/lavidarossi.bv/1688-image-search-margin) | $3.50 per 1,000 supplier match rows; extras: margin calculation $1.00 per 1,000 |
| Google Play app details, ratings, reviews, search results or an app's rank for a keyword | [google-play-scraper](https://apify.com/lavidarossi.bv/google-play-scraper) | $0.10 per 1,000 rows; extras: app details $1.90, search result $0.40, keyword rank $2.90 per 1,000 |

## How to run one

1. Call the tool with the fields from its input schema. Start from the example input below.
2. The tool returns the run and dataset ID. Read the rows with `get-dataset-items`.
3. If the run failed, read `RUN_SUMMARY` with `get-key-value-store-record`: it lists failed requests.

Example inputs (small, the same as each Actor's prefill):

- `google-ads-transparency-scraper`: `{"domains":["nike.com"],"region":"anywhere","format":"all","proxyConfiguration":{"useApifyProxy":true},"maxResults":10}`
- `tiktok-shop-scraper`: `{"region":"US","productUrls":["https://shop.tiktok.com/us/pdp/finalstraw-collapsible-metal-straw-by-the-final-co-eco-friendly-travel-kit/1730283320565339021","https://shop.tiktok.com/us/pdp/fleece-lined-sheer-thermal-winter-leggings/1731840340087967869"],"includeProductDetails":false,"trackSales":true,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}`
- `taobao-tmall-product-scraper`: `{"searchTerms":["蓝牙耳机"],"sortOrders":["sales-des"],"includeDetails":false,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"],"apifyProxyCountry":"US"},"maxResults":10}`
- `keyword-suggestions-scraper`: `{"keywords":["running shoes"],"sources":["google","youtube"],"country":"US","language":"en","expand":"none","proxyConfiguration":{"useApifyProxy":true},"maxResults":10}`
- `website-tech-stack-detector`: `{"urls":["dtb-web.com","www.squarespace.com"],"proxyConfiguration":{"useApifyProxy":false},"maxResults":10}`
- `short-video-transcript`: `{"videoUrls":["https://www.tiktok.com/@nasa/video/7702504724049743117"],"language":"auto","hookSeconds":3,"maxDurationMinutes":10,"includeSegments":true,"maxResults":10,"proxyConfiguration":{"useApifyProxy":false}}`
- `tiktok-top-ads-scraper`: `{"countries":["US"],"period":"30","sortBy":["for_you"],"includeDetails":true,"onlyNewAds":false,"proxyConfiguration":{"useApifyProxy":true},"maxResults":10}`
- `youtube-transcript-scraper`: `{"videos":["https://www.youtube.com/watch?v=WN5O4vWCa54"],"languages":["en"],"preferManualCaptions":true,"fallbackToAnyLanguage":true,"includeSegments":true,"aiSummary":false,"aiBaseUrl":"https://api.openai.com/v1","proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}`
- `1688-image-search-margin`: `{"imageUrls":["https://cbu01.alicdn.com/img/ibank/15418323391_1847764777.jpg"],"sellPricesUsd":[9.99],"maxResultsPerImage":20,"shippingPerUnitUsd":1.2,"shippingUsdPerKg":0,"feesPerUnitUsd":0,"feesPercentOfSellPrice":15,"includeDetails":false,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}`
- `google-play-scraper`: `{"appIds":["com.spotify.music"],"searchTerms":["meditation"],"trackApps":["com.getsomeheadspace.android"],"countries":["US"],"language":"en","reviewsPerApp":5,"maxSearchResults":10,"maxResults":100}`

## Install without the plugin

```bash
claude mcp add --transport http apify-scrapers "https://mcp.apify.com?tools=lavidarossi.bv/google-ads-transparency-scraper,lavidarossi.bv/tiktok-shop-scraper,lavidarossi.bv/taobao-tmall-product-scraper,lavidarossi.bv/keyword-suggestions-scraper,lavidarossi.bv/website-tech-stack-detector,lavidarossi.bv/short-video-transcript,lavidarossi.bv/tiktok-top-ads-scraper,lavidarossi.bv/youtube-transcript-scraper,lavidarossi.bv/1688-image-search-margin,lavidarossi.bv/google-play-scraper" --header "Authorization: Bearer $APIFY_TOKEN"
```
