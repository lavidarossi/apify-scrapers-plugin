# apify-scrapers: Claude Code plugin

21 pay-per-result scrapers on Apify, available to Claude Code as MCP tools, and a skill that tells Claude which one fits
the question.

## The Actors

| Actor | What you get | Price | Guide |
| --- | --- | --- | --- |
| [Google Ads Library Scraper: Competitor Ads by Domain](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) | Google Ads library scraper for competitor ads: scrape the Google Ads Transparency Center by domain or advertiser ID, with ad format, first and last shown date, days running, preview link and country. | $1.50 per 1,000 ad result rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-ads-transparency-scraper.html) |
| [TikTok Shop Scraper: Products, Units Sold & Sales Tracker](https://apify.com/lavidarossi.bv/tiktok-shop-scraper) | TikTok Shop product research: scrape products in the US, UK and Southeast Asia with price, units sold, rating and shop | $2.50 per 1,000 product rows; extras: sales delta $6.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-tiktok-shop-scraper.html) |
| [Taobao Scraper: Taobao & Tmall Products in USD](https://apify.com/lavidarossi.bv/taobao-tmall-product-scraper) | Taobao scraper for China product sourcing: export Taobao and Tmall products by keyword, category or shop with CNY and USD prices, images, shop and category | $2.50 per 1,000 product rows; extras: product detail $1.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-taobao-tmall-product-scraper.html) |
| [Keyword Research: Google, YouTube & Amazon Autocomplete](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) | Keyword research tool: export keyword ideas from Google, YouTube, Amazon, Bing and DuckDuckGo autocomplete per country, with A-Z and question expansion, position and word count. | $0.80 per 1,000 suggestion rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-keyword-suggestions-scraper.html) |
| [Website Technology Lookup: Tech Stack & Shopify Detector](https://apify.com/lavidarossi.bv/website-tech-stack-detector) | Website technology lookup in bulk for lead generation: find the tech stack of any domain list, with CMS, Shopify or WooCommerce, framework, analytics, ad pixels, CDN and hosting, plus versions and evidence. | $1.50 per 1,000 website rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-website-tech-stack-detector.html) |
| [TikTok Transcript: Video to Text with Whisper](https://apify.com/lavidarossi.bv/short-video-transcript) | TikTok transcript and video to text: turn TikTok videos and any mp4 or mp3 link into text with Whisper speech to text | $10.00 per 1,000 transcript rows; extras: extra minute $10.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-short-video-transcript.html) |
| [TikTok Top Ads Scraper: Creative Center Ad Spy](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) | TikTok ad spy: export top ads from TikTok Creative Center by country, industry and objective, with ad caption, video, landing page, CTR score and the new winning ads since your last run. | $1.00 per 1,000 ad result rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-tiktok-top-ads-scraper.html) |
| [YouTube Transcript API: Subtitles & Captions in Bulk](https://apify.com/lavidarossi.bv/youtube-transcript-scraper) | YouTube transcript scraper and API: export subtitles and captions in bulk from videos, channels and playlists | $1.80 per 1,000 transcript rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-youtube-transcript-scraper.html) |
| [1688 Scraper: Image Search Product Sourcing + Margin](https://apify.com/lavidarossi.bv/1688-image-search-margin) | 1688 scraper for product sourcing: reverse image search a product photo on 1688 and get China factory suppliers with CNY and USD prices, MOQ, sales, landed cost and gross margin per match. | $2.00 per 1,000 supplier match rows; extras: margin calculation $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-1688-image-search-margin.html) |
| [Google Play Scraper: Reviews, Apps & ASO Keyword Rank](https://apify.com/lavidarossi.bv/google-play-scraper) | Google Play scraper for app reviews and app store optimization (ASO): export Play Store app details, ratings, installs and reviews, and check an app's search rank per keyword and country | $0.10 per 1,000 rows; extras: app details $1.90 per 1,000, search result $0.40 per 1,000, keyword rank $2.90 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-play-scraper.html) |
| [App Store Scraper: iOS Reviews, Apps & ASO Keyword Rank](https://apify.com/lavidarossi.bv/app-store-scraper) | App Store scraper for iOS app reviews and app store optimization (ASO): export Apple App Store app details, ratings and reviews, and check search rank per keyword and country | $0.20 per 1,000 rows; extras: app details $1.80 per 1,000, keyword rank $1.80 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-app-store-scraper.html) |
| [Jobs Scraper: Greenhouse, Lever & Ashby Job Listings](https://apify.com/lavidarossi.bv/ats-jobs-scraper) | Jobs scraper for Greenhouse, Lever and Ashby: export open job listings from company job boards with location, team and pay when the API returns it | $2.00 per 1,000 job rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-ats-jobs-scraper.html) |
| [Chrome Web Store Scraper: Extensions, Firefox & Edge Add-ons](https://apify.com/lavidarossi.bv/browser-extension-scraper) | Chrome Web Store scraper for Chrome extensions, Firefox add-ons and Edge add-ons by ID or link: users, ratings, version, updates, permissions, badges and changes since your last run. | $0.80 per 1,000 extension rows; extras: extension by id or link $0.40 per 1,000, change detected $0.50 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-browser-extension-scraper.html) |
| [Google Flights Scraper: Flight Prices & Airfare Tracker](https://apify.com/lavidarossi.bv/google-flights-scraper) | Google Flights scraper and airfare tracker: export Google Flights results for a route and date with airline, times, duration, stops and price | $0.90 per 1,000 flight rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-google-flights-scraper.html) |
| [Government Tenders Scraper: Public Procurement UK & EU TED](https://apify.com/lavidarossi.bv/government-tenders-scraper) | Government tenders and public procurement scraper for UK Contracts Finder and EU TED: buyer, CPV, value and deadline | $1.50 per 1,000 tender notice rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-government-tenders-scraper.html) |
| [PDF to Text & JSON: PDF Parser with Text per Page](https://apify.com/lavidarossi.bv/pdf-text-extractor) | PDF to text and PDF to JSON: extract text per page and metadata from PDF URLs, exported as JSON or CSV | $3.00 per 1,000 PDF with text rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-pdf-text-extractor.html) |
| [Podcast Scraper: Apple Podcasts, Episodes & RSS Feeds](https://apify.com/lavidarossi.bv/podcast-directory-scraper) | Podcast scraper for Apple Podcasts and RSS feeds: search by keyword and country or give show IDs or feed URLs | $0.50 per 1,000 rows; extras: show details $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-podcast-directory-scraper.html) |
| [SEO Audit & On-Page SEO Checker: Bulk, Schema, AI Crawlers](https://apify.com/lavidarossi.bv/seo-audit-tool) | SEO audit and on-page SEO checker for page URLs in bulk: title, meta tags, headings, schema, Open Graph, AI crawler rules in robots.txt, sitemap, llms.txt and a 0-100 score with changes since the last run. | $3.00 per 1,000 audited page rows; extras: change report $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-seo-audit-tool.html) |
| [Shopify App Store Scraper: Apps, Pricing Plans & Ratings](https://apify.com/lavidarossi.bv/shopify-app-store-scraper) | Shopify App Store scraper: export Shopify apps by link, category or sitemap with pricing plans, rating, star counts, developer, badges and changes since your last run | $2.00 per 1,000 app rows; extras: change detected $1.00 per 1,000 | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-shopify-app-store-scraper.html) |
| [Shopify Scraper: Products, Prices & Competitor Price Monitoring](https://apify.com/lavidarossi.bv/shopify-products-scraper) | Shopify scraper for competitor price monitoring: export products, variants, prices and availability from Shopify stores with a public product feed, and track new and removed items per run. | $0.80 per 1,000 product rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-shopify-products-scraper.html) |
| [Sitemap Scraper & URL Extractor: All URLs of a Website](https://apify.com/lavidarossi.bv/sitemap-urls-scraper) | Sitemap scraper and URL extractor: get all URLs of a website from its XML sitemaps, with robots.txt discovery, nested sitemap indexes, .xml.gz files, lastmod filter and added or removed URLs per run. | $0.20 per 1,000 sitemap URL rows | [guide](https://lavidarossi.github.io/apify-scrapers-plugin/guides/how-to-scrape-sitemap-urls-scraper.html) |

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

- `plugins/apify-scrapers/.mcp.json`: the Apify MCP server (`https://mcp.apify.com`) limited to these 21 Actors. The
  token comes from `APIFY_TOKEN` in your environment; nothing is stored in this repo.
- `plugins/apify-scrapers/skills/apify-scrapers/SKILL.md`: which Actor to use for which question, example inputs, and
  how to read the results.

The MCP server is Apify's own hosted server. This repo only selects the tools.

## Guides

One "how to scrape" page per Actor, with sample rows, fields, an API call and the MCP tool name:
https://lavidarossi.github.io/apify-scrapers-plugin/ (sources in `docs/guides/`). `docs/llms.txt` and `docs/actors.json`
list all 21 Actors for LLM crawlers and scripts.

`server.json` is the entry for the official MCP Registry.
