---
name: apify-scrapers
description: Pick and run the right lavidarossi.bv scraper on Apify for ads libraries, TikTok Shop, Taobao, 1688, Shopify and WooCommerce stores, keyword research, SEO audits, sitemaps, tech stacks, app stores, browser extensions, jobs, tenders, LEI records, PDFs, flights, podcasts, website to markdown and YouTube or TikTok transcripts. Use when the user asks for that data.
---

# Apify scrapers (lavidarossi.bv)

These are pay-per-result Actors on Apify. The plugin's MCP server exposes each one as a tool named
`lavidarossi-dot-bv--<actor-name>`. Running one costs the user money on their Apify account, so keep
`maxResults` as low as the task needs and say the expected cost before a large run.

## Which Actor for which question

| Use it when the user wants | Actor (tool) | Price |
| --- | --- | --- |
| factory suppliers on 1688 for a product photo, with landed cost, gross profit and margin against a sell price | [1688-image-search-margin](https://apify.com/lavidarossi.bv/1688-image-search-margin) | $0.90 per 1,000 supplier match rows; extras: margin calculation $1.00 per 1,000 |
| iPhone or iOS App Store reviews per country, app details and ratings, or an app's position for a search term | [app-store-scraper](https://apify.com/lavidarossi.bv/app-store-scraper) | $0.20 per 1,000 rows; extras: app details $1.80, keyword rank $1.80 per 1,000 |
| the App Store top charts per country and app rank changes: which apps are new, climbed, dropped or left since the last run | [app-store-top-charts-tool](https://apify.com/lavidarossi.bv/app-store-top-charts-tool) | $0.20 per 1,000 chart entry rows; extras: app details $0.50, rank change $0.50 per 1,000 |
| open jobs of named companies from their ATS job board (Greenhouse, Lever or Ashby), with location, team and pay, or only the new jobs | [ats-jobs-scraper](https://apify.com/lavidarossi.bv/ats-jobs-scraper) | $0.35 per 1,000 job rows |
| Firefox addons by keyword, or users, ratings, version, permissions and changes of Chrome, Firefox or Edge extensions | [browser-extension-scraper](https://apify.com/lavidarossi.bv/browser-extension-scraper) | $0.80 per 1,000 extension rows; extras: extension by ID or link $0.40, change detected $0.50 per 1,000 |
| a company's parent company, subsidiaries, LEI, legal name, address, status or ISINs, or a check of EU VAT numbers | [gleif-lei-company-tool](https://apify.com/lavidarossi.bv/gleif-lei-company-tool) | $1.50 per 1,000 LEI record rows; extras: parent lookup $2.00 per 1,000 |
| the Google ads a website or advertiser runs (text, image, video), with first and last shown date and days running | [google-ads-transparency-scraper](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) | $0.45 per 1,000 ad result rows |
| the airfare price of a route on a date from Google Flights, with airline, times, duration and stops | [google-flights-scraper](https://apify.com/lavidarossi.bv/google-flights-scraper) | $0.60 per 1,000 flight rows |
| Google Play app details with the exact install number in the page data, ratings, reviews, search results or an app's keyword rank | [google-play-scraper](https://apify.com/lavidarossi.bv/google-play-scraper) | $0.10 per 1,000 rows; extras: app details $1.90, search result $0.40, keyword rank $2.90 per 1,000 |
| public tenders and RFPs from UK Contracts Finder or EU TED, or US federal contract awards, with buyer, value and deadline | [government-tenders-scraper](https://apify.com/lavidarossi.bv/government-tenders-scraper) | $1.50 per 1,000 tender notice rows |
| JetBrains or IntelliJ plugins with downloads, ratings, price model, compatible IDEs and version history | [jetbrains-marketplace-scraper](https://apify.com/lavidarossi.bv/jetbrains-marketplace-scraper) | $1.00 per 1,000 plugin rows; extras: plugin details $1.00 per 1,000 |
| keyword ideas from Google autosuggest or from YouTube, Amazon, Bing and DuckDuckGo autocomplete per country (no search volume) | [keyword-suggestions-scraper](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) | $0.80 per 1,000 suggestion rows |
| the text of PDF files from URLs, page by page with page numbers (text layer only, no OCR) | [pdf-text-extractor](https://apify.com/lavidarossi.bv/pdf-text-extractor) | $3.00 per 1,000 PDF with text rows |
| podcasts by keyword, only the new episodes of the shows they follow, or show and episode data from Apple Podcasts or RSS feeds | [podcast-directory-scraper](https://apify.com/lavidarossi.bv/podcast-directory-scraper) | $0.50 per 1,000 rows; extras: show details $1.00 per 1,000 |
| a meta tag check or on-page SEO audit of a list of pages, with schema markup, robots.txt, llms.txt and AI crawler access | [seo-audit-tool](https://apify.com/lavidarossi.bv/seo-audit-tool) | $3.00 per 1,000 audited page rows; extras: change report $1.00 per 1,000 |
| Shopify apps with category position, pricing plans, ratings, developer and badges, or what changed since the last run | [shopify-app-store-scraper](https://apify.com/lavidarossi.bv/shopify-app-store-scraper) | $2.00 per 1,000 app rows; extras: change detected $1.00 per 1,000 |
| products, variants, prices and availability of a Shopify store from its products.json feed, or the products it added or removed | [shopify-products-scraper](https://apify.com/lavidarossi.bv/shopify-products-scraper) | $0.80 per 1,000 product rows |
| the hook (first seconds) and full transcript of a TikTok video or a direct mp4, mp3, m4a or webm link (Whisper speech to text) | [short-video-transcript](https://apify.com/lavidarossi.bv/short-video-transcript) | $10.00 per 1,000 transcript rows; extras: extra minute $10.00 per 1,000 |
| all URLs of a website from its XML sitemaps with lastmod, or only the pages that were added or removed since the last run | [sitemap-urls-scraper](https://apify.com/lavidarossi.bv/sitemap-urls-scraper) | $0.20 per 1,000 sitemap URL rows |
| Tmall or Taobao products by keyword, category, shop or link, with prices in CNY and USD | [taobao-tmall-product-scraper](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper) | $1.80 per 1,000 product rows; extras: product detail $1.50 per 1,000 |
| winning products on TikTok Shop: price, units sold, rating and shop, or units sold per day of products, stores, categories or keywords | [tiktok-shop-scraper](https://apify.com/lavidarossi.bv/tiktok-shop-scraper) | $2.50 per 1,000 product rows; extras: sales delta $6.00 per 1,000 |
| winning ads on TikTok by country, industry or objective from the Creative Center, or only the new ones since the last run | [tiktok-top-ads-scraper](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) | $0.70 per 1,000 ad result rows |
| technographics for a list of websites: CMS, shop platform, framework, analytics, ad pixels, CDN and hosting | [website-tech-stack-detector](https://apify.com/lavidarossi.bv/website-tech-stack-detector) | $1.50 per 1,000 website rows |
| a docs site, help center or website as clean Markdown for RAG or an LLM, or only the pages that changed | [website-to-markdown-tool](https://apify.com/lavidarossi.bv/website-to-markdown-tool) | $1.50 per 1,000 page crawled rows |
| products, prices, SKUs and stock of a WooCommerce store, or the price and stock changes since the last run | [woocommerce-products-scraper](https://apify.com/lavidarossi.bv/woocommerce-products-scraper) | $1.20 per 1,000 product rows; extras: change detected $0.30 per 1,000 |
| transcripts or captions of YouTube videos, channels or playlists, with an optional video summary through the user's own LLM key | [youtube-transcript-scraper](https://apify.com/lavidarossi.bv/youtube-transcript-scraper) | $0.60 per 1,000 transcript rows |

## How to run one

1. Call the tool with the fields from its input schema. Start from the example input below.
2. The tool returns the run and dataset ID. Read the rows with `get-dataset-items`.
3. If the run failed, read `RUN_SUMMARY` with `get-key-value-store-record`: it lists failed requests.

Example inputs (small, the same as each Actor's prefill):

- `1688-image-search-margin`: `{"imageUrls":["https://cbu01.alicdn.com/img/ibank/15418323391_1847764777.jpg"],"sellPricesUsd":[9.99],"maxResultsPerImage":20,"shippingPerUnitUsd":1.2,"shippingUsdPerKg":0,"feesPerUnitUsd":0,"feesPercentOfSellPrice":15,"includeDetails":false,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}`
- `app-store-scraper`: `{"appIds":["324684580"],"searchTerms":["meditation"],"trackApps":["493145008"],"countries":["US"],"reviewsPerApp":5,"maxSearchResults":10,"maxResults":100}`
- `app-store-top-charts-tool`: `{"countries":["US"],"charts":"top-free","appsPerChart":10,"maxResults":100}`
- `ats-jobs-scraper`: `{"boards":["https://boards.greenhouse.io/stripe","https://jobs.lever.co/palantir","https://jobs.ashbyhq.com/ramp"],"maxResults":10}`
- `browser-extension-scraper`: `{"chromeExtensions":["https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh"],"firefoxAddons":["darkreader"],"edgeExtensions":["ifoakfbpdcdoeenechcleahebpibofpc"],"firefoxSearch":["dark mode"],"maxSearchResults":5,"maxResults":10,"proxyConfiguration":{"useApifyProxy":false}}`
- `gleif-lei-company-tool`: `{"queries":["HWUPKR0MPOU8FGXBT394"],"resolveParents":true,"subsidiaries":"direct","maxResults":20}`
- `google-ads-transparency-scraper`: `{"domains":["nike.com"],"region":"anywhere","format":"all","proxyConfiguration":{"useApifyProxy":true},"maxResults":10}`
- `google-flights-scraper`: `{"origin":"JFK","destination":"LAX","daysFromToday":30,"currency":"USD","language":"en"}`
- `google-play-scraper`: `{"appIds":["com.spotify.music"],"searchTerms":["meditation"],"trackApps":["com.getsomeheadspace.android"],"countries":["US"],"language":"en","reviewsPerApp":5,"maxSearchResults":10,"maxResults":100}`
- `government-tenders-scraper`: `{"source":"both","noticeType":"tender","publishedWithinDays":7,"maxResultsPerSource":10,"maxResults":20}`
- `jetbrains-marketplace-scraper`: `{"searchQueries":["docker"],"pluginIds":["7724"],"maxResultsPerQuery":10,"versionsPerPlugin":5,"maxResults":20}`
- `keyword-suggestions-scraper`: `{"keywords":["running shoes"],"sources":["google","youtube"],"country":"US","language":"en","expand":"none","proxyConfiguration":{"useApifyProxy":true},"maxResults":10}`
- `pdf-text-extractor`: `{"pdfUrls":["https://www.irs.gov/pub/irs-pdf/fw9.pdf"]}`
- `podcast-directory-scraper`: `{"searchTerms":["true crime"],"countries":["US"],"maxShowsPerSearch":5,"episodesPerShow":3,"maxResults":50}`
- `seo-audit-tool`: `{"urls":["https://nodejs.org/en","https://www.python.org/"],"trackChanges":false,"maxResults":10}`
- `shopify-app-store-scraper`: `{"appUrls":["https://apps.shopify.com/judgeme"],"categories":["marketing-and-conversion-social-trust-product-reviews"],"maxAppsPerCategory":5,"maxResults":10,"proxyConfiguration":{"useApifyProxy":true}}`
- `shopify-products-scraper`: `{"stores":["www.allbirds.com"],"maxProductsPerStore":10}`
- `short-video-transcript`: `{"videoUrls":["https://www.tiktok.com/@nasa/video/7702504724049743117"],"language":"auto","hookSeconds":3,"maxDurationMinutes":10,"includeSegments":true,"maxResults":10,"proxyConfiguration":{"useApifyProxy":false}}`
- `sitemap-urls-scraper`: `{"sites":["crawlee.dev","yoast.com"],"maxUrlsPerSite":10,"maxResults":20}`
- `taobao-tmall-product-scraper`: `{"searchTerms":["蓝牙耳机"],"sortOrders":["sales-des"],"includeDetails":false,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"],"apifyProxyCountry":"US"},"maxResults":10}`
- `tiktok-shop-scraper`: `{"region":"US","productUrls":["https://shop.tiktok.com/us/pdp/finalstraw-collapsible-metal-straw-by-the-final-co-eco-friendly-travel-kit/1730283320565339021","https://shop.tiktok.com/us/pdp/fleece-lined-sheer-thermal-winter-leggings/1731840340087967869"],"includeProductDetails":false,"trackSales":true,"proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}`
- `tiktok-top-ads-scraper`: `{"countries":["US"],"period":"30","sortBy":["for_you"],"includeDetails":true,"onlyNewAds":false,"proxyConfiguration":{"useApifyProxy":true},"maxResults":10}`
- `website-tech-stack-detector`: `{"urls":["colourpop.com","www.squarespace.com"],"proxyConfiguration":{"useApifyProxy":false},"maxResults":10}`
- `website-to-markdown-tool`: `{"startUrls":["https://docs.python.org/3/library/json.html"],"maxCrawlDepth":1,"maxResults":5}`
- `woocommerce-products-scraper`: `{"stores":["mercantile.wordpress.org"],"maxProductsPerStore":10,"maxResults":10}`
- `youtube-transcript-scraper`: `{"videos":["https://www.youtube.com/watch?v=WN5O4vWCa54"],"languages":["en"],"preferManualCaptions":true,"fallbackToAnyLanguage":true,"includeSegments":true,"aiSummary":false,"aiBaseUrl":"https://api.openai.com/v1","proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]},"maxResults":10}`

## Install without the plugin

```bash
claude mcp add --transport http apify-scrapers "https://mcp.apify.com?tools=lavidarossi.bv/1688-image-search-margin,lavidarossi.bv/app-store-scraper,lavidarossi.bv/app-store-top-charts-tool,lavidarossi.bv/ats-jobs-scraper,lavidarossi.bv/browser-extension-scraper,lavidarossi.bv/gleif-lei-company-tool,lavidarossi.bv/google-ads-transparency-scraper,lavidarossi.bv/google-flights-scraper,lavidarossi.bv/google-play-scraper,lavidarossi.bv/government-tenders-scraper,lavidarossi.bv/jetbrains-marketplace-scraper,lavidarossi.bv/keyword-suggestions-scraper,lavidarossi.bv/pdf-text-extractor,lavidarossi.bv/podcast-directory-scraper,lavidarossi.bv/seo-audit-tool,lavidarossi.bv/shopify-app-store-scraper,lavidarossi.bv/shopify-products-scraper,lavidarossi.bv/short-video-transcript,lavidarossi.bv/sitemap-urls-scraper,lavidarossi.bv/taobao-tmall-product-scraper,lavidarossi.bv/tiktok-shop-scraper,lavidarossi.bv/tiktok-top-ads-scraper,lavidarossi.bv/website-tech-stack-detector,lavidarossi.bv/website-to-markdown-tool,lavidarossi.bv/woocommerce-products-scraper,lavidarossi.bv/youtube-transcript-scraper" --header "Authorization: Bearer $APIFY_TOKEN"
```
