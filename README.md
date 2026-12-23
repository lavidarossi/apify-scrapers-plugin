# apify-scrapers: Claude Code plugin

26 pay-per-result scrapers on Apify, available to Claude Code as MCP tools, and a skill that tells Claude which one fits
the question.

## The Actors

| Actor | What you get | Price | Guide |
| --- | --- | --- | --- |
| [1688 Product Margin Calculator: Find Suppliers by Image](https://apify.com/lavidarossi.bv/1688-image-search-margin) | Product margin calculator for 1688: give a product photo and your sell price, and get matching 1688 suppliers with the price in USD, landed cost per unit, profit and gross margin | $0.90 per 1,000 supplier match rows; extras: margin calculation $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-1688-image-search-margin.html) |
| [iPhone Reviews Scraper: iOS App Store Reviews by Country](https://apify.com/lavidarossi.bv/app-store-scraper) | iPhone reviews and iOS reviews from the App Store: stars, title, text, date and app version, per country | $0.20 per 1,000 rows; extras: app details $1.80, keyword rank $1.80 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-app-store-scraper.html) |
| [App Rank Monitor: App Store Top Charts & Rank Changes](https://apify.com/lavidarossi.bv/app-store-top-charts-tool) | App rank monitor for the App Store top charts: top free and top paid apps per country, up to 100 per chart, with the rank change since your last run | $0.20 per 1,000 chart entry rows; extras: app details $0.50, rank change $0.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-app-store-top-charts-tool.html) |
| [ATS Scraper: Greenhouse, Lever & Ashby Jobs by Company](https://apify.com/lavidarossi.bv/ats-jobs-scraper) | ATS scraper for company jobs: give company board names or links and get every open job from Greenhouse, Lever and Ashby in one table, with team, location, pay range and posting date | $0.35 per 1,000 job rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-ats-jobs-scraper.html) |
| [Firefox Addons & Chrome Extension Scraper: Users, Permissions](https://apify.com/lavidarossi.bv/browser-extension-scraper) | Firefox addons, Chrome extensions and Edge addons in one table: users, rating, version, last update, permissions and badges | $0.80 per 1,000 extension rows; extras: extension by ID or link $0.40, change detected $0.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-browser-extension-scraper.html) |
| [Company Hierarchy Lookup: Parent Company, Subsidiaries, LEI](https://apify.com/lavidarossi.bv/gleif-lei-company-tool) | Company hierarchy lookup in the official GLEIF register: find the parent company and subsidiaries of a company by name, LEI or ISIN, with legal name, address, registry number and LEI status | $1.50 per 1,000 LEI record rows; extras: parent lookup $2.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-gleif-lei-company-tool.html) |
| [Google Ads by Website: Ads Transparency Center Scraper](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) | See the Google ads by website: give a domain and get its ads from the Google Ads Transparency Center, with format, preview, first and last date shown and days running | $0.45 per 1,000 ad result rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-ads-transparency-scraper.html) |
| [Airfare Price Tracker: Google Flights Prices by Route & Date](https://apify.com/lavidarossi.bv/google-flights-scraper) | Airfare price tracker for Google Flights: give a route and a date, or a number of days from today, and get the airfares Google shows with airline, flight numbers, times, stops and price | $0.60 per 1,000 flight rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-flights-scraper.html) |
| [Google Play Scraper: Exact Installs, Reviews & Keyword Rank](https://apify.com/lavidarossi.bv/google-play-scraper) | Google Play scraper with exact installs: give Android app IDs or search terms and get the install number from the page data, rating, star histogram, price, version and reviews, per country | $0.10 per 1,000 rows; extras: app details $1.90, search result $0.40, keyword rank $2.90 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-play-scraper.html) |
| [Tender Monitor: UK Contracts Finder, EU TED & USAspending](https://apify.com/lavidarossi.bv/government-tenders-scraper) | Tender monitor for public contracts: new tenders and RFPs from UK Contracts Finder and EU TED (Tenders Electronic Daily) in one table, filtered by keyword, CPV code, country, value and deadline | $1.50 per 1,000 tender notice rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-government-tenders-scraper.html) |
| [JetBrains Plugins Scraper: IntelliJ Plugins & Download Stats](https://apify.com/lavidarossi.bv/jetbrains-marketplace-scraper) | JetBrains plugins scraper for the JetBrains Marketplace | $1.00 per 1,000 plugin rows; extras: plugin details $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-jetbrains-marketplace-scraper.html) |
| [Google Autosuggest Scraper: YouTube, Amazon & Bing Keywords](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) | Google autosuggest scraper: give seed keywords and get the autosuggest terms of Google, YouTube, Amazon, Bing and DuckDuckGo, per country and language, with their position | $0.80 per 1,000 suggestion rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-keyword-suggestions-scraper.html) |
| [PDF Page Extractor & PDF Parser: Text per Page as JSON](https://apify.com/lavidarossi.bv/pdf-text-extractor) | PDF page extractor for PDF links: get the text of every page as JSON, with page numbers, title, language and page count | $3.00 per 1,000 PDF with text rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-pdf-text-extractor.html) |
| [Podcast Monitor & Podcast Finder: Apple Podcasts, RSS Feeds](https://apify.com/lavidarossi.bv/podcast-directory-scraper) | Podcast monitor and podcast search for Apple Podcasts: find shows by keyword and country, see how often they publish, and get only the new episodes since your last run, with audio links | $0.50 per 1,000 rows; extras: show details $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-podcast-directory-scraper.html) |
| [Meta Tag Checker & Bulk SEO Audit: Schema Markup, Robots.txt](https://apify.com/lavidarossi.bv/seo-audit-tool) | Meta tag checker and on-page SEO audit for a list of URLs: title, meta description, canonical, Open Graph, hreflang, schema markup, redirects, robots.txt and llms.txt | $3.00 per 1,000 audited page rows; extras: change report $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-seo-audit-tool.html) |
| [Shopify App Tracker: App Store Rankings, Pricing & Ratings](https://apify.com/lavidarossi.bv/shopify-app-store-scraper) | Shopify app tracker: every app of a category with its position, pricing plans, rating, reviews per star, launch date and Built for Shopify badge | $2.00 per 1,000 app rows; extras: change detected $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-shopify-app-store-scraper.html) |
| [Shopify Products.json Scraper: Prices, Variants, New Products](https://apify.com/lavidarossi.bv/shopify-products-scraper) | Shopify products.json scraper: give store domains and get the full catalog with prices, compare-at prices, variants, SKUs, availability and images | $0.80 per 1,000 product rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-shopify-products-scraper.html) |
| [TikTok Hook Extractor & Video Transcript: Speech to Text](https://apify.com/lavidarossi.bv/short-video-transcript) | Hook extractor for TikTok videos: get the words spoken in the first 3 seconds plus the full transcript with timestamps | $10.00 per 1,000 transcript rows; extras: extra minute $10.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-short-video-transcript.html) |
| [Sitemap Monitor & Sitemap Extractor: New Pages, All URLs](https://apify.com/lavidarossi.bv/sitemap-urls-scraper) | Sitemap monitor and sitemap extractor: read the sitemap.xml files of any website, export all URLs with lastmod, and on a schedule get only the pages that were added or removed since the last run | $0.20 per 1,000 sitemap URL rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-sitemap-urls-scraper.html) |
| [Tmall Scraper & Taobao Scraper: Product Prices in USD](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper) | Tmall scraper and Taobao scraper: search products by keyword, category or shop and get title, price in CNY and USD, promo label, images, shop and ships-from city | $1.80 per 1,000 product rows; extras: product detail $1.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-taobao-tmall-product-scraper.html) |
| [TikTok Shop Winning Product Finder: Units Sold per Day](https://apify.com/lavidarossi.bv/tiktok-shop-scraper) | Winning product finder for TikTok Shop: on a schedule it shows how many units each product sells per day | $2.50 per 1,000 product rows; extras: sales delta $6.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-tiktok-shop-scraper.html) |
| [Winning Ads on TikTok: Creative Center Top Ads by Country](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) | Find winning ads on TikTok: the top ads of the TikTok Creative Center by country, industry and objective, with the video, CTR score, likes, budget band and landing page | $0.70 per 1,000 ad result rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-tiktok-top-ads-scraper.html) |
| [Technographics Data: Website Tech Stack Detector in Bulk](https://apify.com/lavidarossi.bv/website-tech-stack-detector) | Technographics for a list of domains: the CMS, shop platform (Shopify, WooCommerce), analytics, ad pixels, framework, CDN and hosting of each website, one row per site with the evidence found | $1.50 per 1,000 website rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-website-tech-stack-detector.html) |
| [Docs Crawler for RAG: Website & Documentation to Markdown](https://apify.com/lavidarossi.bv/website-to-markdown-tool) | Docs crawler that turns a website or documentation site into clean Markdown for RAG and LLMs: main content only, headings, code blocks and tables kept, with a token estimate per page | $1.50 per 1,000 page crawled rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-website-to-markdown-tool.html) |
| [WooCommerce Scraper & Stock Monitor: Products, Prices, Sales](https://apify.com/lavidarossi.bv/woocommerce-products-scraper) | WooCommerce scraper for shops with the public Store API: products, SKU, price, regular price, sale flag, stock, variations, categories and images | $1.20 per 1,000 product rows; extras: change detected $0.30 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-woocommerce-products-scraper.html) |
| [YouTube Transcript & Video Summary: Channels and Playlists](https://apify.com/lavidarossi.bv/youtube-transcript-scraper) | YouTube transcript and video summary in bulk: paste video, channel or playlist links and get the full text, timestamps, chapters and the caption languages | $0.60 per 1,000 transcript rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-youtube-transcript-scraper.html) |

## Install

You need an Apify account and an API token (Apify Console, Settings, API & Integrations). Runs are billed to your Apify
account per result; each Actor page lists its price.

```bash
export APIFY_TOKEN=...          # your own token, in your shell profile or a secrets manager
```

In Claude Code:

```
/plugin marketplace add lavidarossi/apify-scrapers-plugin
/plugin install apify-scrapers@lavidarossi-apify
```

Without the plugin, add only the MCP server:

```bash
claude mcp add --transport http apify-scrapers "$(jq -r '.mcpServers["apify-scrapers"].url' plugins/apify-scrapers/.mcp.json)" --header "Authorization: Bearer $APIFY_TOKEN"
```

## What is inside

- `plugins/apify-scrapers/.mcp.json`: the Apify MCP server (`https://mcp.apify.com`) limited to these 26 Actors. The
  token comes from `APIFY_TOKEN` in your environment; nothing is stored in this repo.
- `plugins/apify-scrapers/skills/apify-scrapers/SKILL.md`: which Actor to use for which question, example inputs, and
  how to read the results.

The MCP server is Apify's own hosted server. This repo only selects the tools.

## Guides

One "how to scrape" page per Actor, with sample rows, fields, an API call and the MCP tool name:
https://lavidarossi.github.io/apify-scrapers-plugin/ (sources in `docs/guides/`). `docs/llms.txt` and `docs/actors.json`
list all 26 Actors for LLM crawlers and scripts.

`server.json` is the entry for the official MCP Registry.
