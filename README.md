# apify-scrapers: Claude Code plugin

26 pay-per-result scrapers on Apify, available to Claude Code as MCP tools, and a skill that tells Claude which one fits
the question.

## The Actors

| Actor | What you get | Price | Guide |
| --- | --- | --- | --- |
| [1688 Scraper: Image Search Product Sourcing + Margin](https://apify.com/lavidarossi.bv/1688-image-search-margin) | 1688 scraper for product sourcing: reverse image search a product photo on 1688 and get China factory suppliers with CNY and USD prices, MOQ, sales, landed cost and gross margin per match | $0.90 per 1,000 supplier match rows; extras: margin calculation $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-1688-image-search-margin.html) |
| [ASO Keyword Rank Tracker & App Store Scraper: iOS Reviews](https://apify.com/lavidarossi.bv/app-store-scraper) | ASO keyword rank tracker and App Store scraper: check an iOS app's search rank per keyword and country, and export Apple App Store app details, ratings and iOS reviews | $0.20 per 1,000 rows; extras: app details $1.80, keyword rank $1.80 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-app-store-scraper.html) |
| [App Store Top Charts: Rankings by Country & Rank Changes](https://apify.com/lavidarossi.bv/app-store-top-charts-tool) | App Store top charts per country: the top free and top paid apps (up to 100 each) with rank, rating, ratings count, price and version, and which apps are new, climbed, dropped or left the chart since your last run | $0.20 per 1,000 chart entry rows; extras: app details $0.50, rank change $0.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-app-store-top-charts-tool.html) |
| [Greenhouse, Lever & Ashby Jobs Scraper: Job Listings](https://apify.com/lavidarossi.bv/ats-jobs-scraper) | Greenhouse, Lever and Ashby jobs scraper: export open job listings from company job boards with location, team and pay when the API returns it | $0.35 per 1,000 job rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-ats-jobs-scraper.html) |
| [Chrome Extension Scraper: Web Store, Firefox & Edge Addons](https://apify.com/lavidarossi.bv/browser-extension-scraper) | Chrome extension scraper for the Chrome Web Store, Firefox addons and Edge addons by ID or link: users, ratings, version, updates, permissions, badges and changes since your last run | $0.80 per 1,000 extension rows; extras: extension by id or link $0.40, change detected $0.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-browser-extension-scraper.html) |
| [GLEIF LEI Lookup: Legal Entity Identifier, Parent & ISIN](https://apify.com/lavidarossi.bv/gleif-lei-company-tool) | GLEIF LEI lookup on the official GLEIF index by company name, LEI or ISIN: legal name, addresses, registry number, status, direct and top parent, subsidiaries and ISINs | $1.50 per 1,000 lei record rows; extras: parent lookup $2.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-gleif-lei-company-tool.html) |
| [Google Ads Library Scraper: Transparency Center Competitor Ads](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) | Google Ads library scraper for competitor ads: scrape the Google Ads Transparency Center by domain or advertiser ID, with ad format, first and last shown date, days running, preview link and country | $0.45 per 1,000 ad result rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-ads-transparency-scraper.html) |
| [Flight Price Tracker & Airfare Tracker: Google Flights Scraper](https://apify.com/lavidarossi.bv/google-flights-scraper) | Flight price tracker and airfare tracker on Google Flights: export results for a route and date with airline, times, duration, stops and price | $0.60 per 1,000 flight rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-flights-scraper.html) |
| [Google Play Scraper: Play Store Reviews & ASO Keyword Rank](https://apify.com/lavidarossi.bv/google-play-scraper) | Google Play scraper and Play Store scraper: export app details, ratings, installs and Play Store reviews, and track ASO keyword rank per keyword and country | $0.10 per 1,000 rows; extras: app details $1.90, search result $0.40, keyword rank $2.90 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-play-scraper.html) |
| [Government Tenders: UK Contracts Finder & EU TED Tenders](https://apify.com/lavidarossi.bv/government-tenders-scraper) | Government tenders from UK Contracts Finder and EU TED tenders: public procurement notices with buyer, CPV, value and deadline | $1.50 per 1,000 tender notice rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-government-tenders-scraper.html) |
| [JetBrains Plugins Scraper: Marketplace Downloads & Ratings](https://apify.com/lavidarossi.bv/jetbrains-marketplace-scraper) | JetBrains plugins scraper for the JetBrains Marketplace: search IntelliJ plugins by keyword or look them up by ID, and export downloads, ratings, pricing model, tags, version history and days since the last update | $1.00 per 1,000 plugin rows; extras: plugin details $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-jetbrains-marketplace-scraper.html) |
| [Keyword Research: Google, YouTube & Amazon Autocomplete](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) | Keyword research tool: export keyword ideas from Google, YouTube, Amazon, Bing and DuckDuckGo autocomplete per country, with A-Z and question expansion, position and word count | $0.80 per 1,000 suggestion rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-keyword-suggestions-scraper.html) |
| [PDF Text Extractor: PDF to Text, PDF to JSON & PDF Parser](https://apify.com/lavidarossi.bv/pdf-text-extractor) | PDF text extractor and PDF parser: convert PDF URLs to text and JSON with text extraction per page and metadata, exported as JSON or CSV. Failed and scanned PDFs are reported and not charged | $3.00 per 1,000 pdf with text rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-pdf-text-extractor.html) |
| [Apple Podcasts Scraper: Podcast Episodes & Podcast RSS Feeds](https://apify.com/lavidarossi.bv/podcast-directory-scraper) | Podcast scraper for Apple Podcasts and podcast RSS feeds: search by keyword and country or give show IDs or feed URLs | $0.50 per 1,000 rows; extras: show details $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-podcast-directory-scraper.html) |
| [SEO Checker & Bulk SEO Audit: Meta Tags, Schema Markup](https://apify.com/lavidarossi.bv/seo-audit-tool) | SEO checker for page URLs in bulk: on-page SEO audit of title, meta tags, headings, schema markup, Open Graph, AI crawler rules in robots.txt, sitemap, llms.txt and a 0-100 score, with changes since the last run | $3.00 per 1,000 audited page rows; extras: change report $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-seo-audit-tool.html) |
| [Shopify App Store Scraper: Shopify Apps, Pricing Plans, Ratings](https://apify.com/lavidarossi.bv/shopify-app-store-scraper) | Shopify App Store scraper: export Shopify apps by link, category or sitemap with pricing plans, rating, star counts, developer, badges and changes since your last run | $2.00 per 1,000 app rows; extras: change detected $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-shopify-app-store-scraper.html) |
| [Shopify Scraper: Products, Prices & Competitor Price Monitoring](https://apify.com/lavidarossi.bv/shopify-products-scraper) | Shopify scraper for competitor price monitoring: export products, variants, prices and availability from Shopify stores with a public product feed, and track new and removed items per run | $0.80 per 1,000 product rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-shopify-products-scraper.html) |
| [TikTok Transcript: Video to Text with Whisper](https://apify.com/lavidarossi.bv/short-video-transcript) | TikTok transcript and video to text: turn TikTok videos and any mp4 or mp3 link into text with Whisper speech to text | $10.00 per 1,000 transcript rows; extras: extra minute $10.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-short-video-transcript.html) |
| [Sitemap Extractor & XML Sitemap Scraper: All Website URLs](https://apify.com/lavidarossi.bv/sitemap-urls-scraper) | Sitemap extractor and XML sitemap scraper: get all website URLs from its sitemaps, with robots.txt discovery, nested sitemap indexes, .xml.gz files, lastmod filter and added or removed URLs per run | $0.20 per 1,000 sitemap url rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-sitemap-urls-scraper.html) |
| [Taobao Scraper & Tmall Scraper: Taobao Products in USD](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper) | Taobao scraper and Tmall scraper for China product sourcing: export Taobao and Tmall products by keyword, category or shop with CNY and USD prices, images, shop and category | $1.80 per 1,000 product rows; extras: product detail $1.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-taobao-tmall-product-scraper.html) |
| [TikTok Shop Scraper: Products, Units Sold & Sales Tracker](https://apify.com/lavidarossi.bv/tiktok-shop-scraper) | TikTok Shop product research: scrape products in the US, UK and Southeast Asia with price, units sold, rating and shop | $2.50 per 1,000 product rows; extras: sales delta $6.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-tiktok-shop-scraper.html) |
| [TikTok Ads Scraper: Creative Center Top Ads & Ad Spy](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) | TikTok ads scraper and ad spy: export top ads from TikTok Creative Center by country, industry and objective, with ad caption, video, landing page, CTR score and the new winning ads since your last run | $0.70 per 1,000 ad result rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-tiktok-top-ads-scraper.html) |
| [Tech Stack Detector: Website Technology Lookup in Bulk](https://apify.com/lavidarossi.bv/website-tech-stack-detector) | Tech stack detector for lead generation: website technology lookup in bulk for any domain list, with CMS, Shopify or WooCommerce, framework, analytics, ad pixels, CDN and hosting, plus versions and evidence | $1.50 per 1,000 website rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-website-tech-stack-detector.html) |
| [Website to Markdown: Website Content Crawler for LLM & RAG](https://apify.com/lavidarossi.bv/website-to-markdown-tool) | Website to markdown for LLMs and RAG: a website content crawler that turns pages into clean markdown, sitemap-first, robots.txt respected, with headings, links, token estimate and a changed-pages-only mode for re-crawls | $1.50 per 1,000 page crawled rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-website-to-markdown-tool.html) |
| [WooCommerce Products Scraper: Price & Stock Monitor](https://apify.com/lavidarossi.bv/woocommerce-products-scraper) | WooCommerce products scraper and price monitor: export products, prices, SKUs, stock, categories and variations from any WooCommerce store with the public Store API, and track price, stock, new and removed products per run | $1.20 per 1,000 product rows; extras: change detected $0.30 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-woocommerce-products-scraper.html) |
| [YouTube Transcript API: Subtitles & Captions in Bulk](https://apify.com/lavidarossi.bv/youtube-transcript-scraper) | YouTube transcript scraper and API: export subtitles and captions in bulk from videos, channels and playlists | $0.60 per 1,000 transcript rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-youtube-transcript-scraper.html) |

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
