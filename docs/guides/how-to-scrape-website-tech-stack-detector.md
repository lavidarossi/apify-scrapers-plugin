---
title: "How to scrape the tech stack of websites"
description: "Bulk tech stack lookup for websites: CMS, Shopify or WooCommerce, framework, analytics, ad pixels, CDN and hosting, with versions and evidence per domain."
actor: https://apify.com/lavidarossi.bv/website-tech-stack-detector
---

# How to scrape the tech stack of websites

This Actor opens the homepage of each website you give it, the way a browser does, and reads the HTML and response headers for known fingerprints: CMS (WordPress, Wix, Squarespace, Webflow), shop platform (Shopify, WooCommerce, Magento), JavaScript framework (Next.js, Nuxt, React), analytics and ad pixels (Google Analytics, Tag Manager, Meta Pixel, TikTok Pixel), CDN and hosting (Cloudflare, CloudFront, Vercel, Netlify). One row per website, with each technology, its category, a version when the page shows one, and where it was found.

Tool: [Website Tech Stack Detector (CMS, Shop, Analytics, Hosting)](https://apify.com/lavidarossi.bv/website-tech-stack-detector) on Apify. Price: $1.50 per 1,000 website rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Domain | CMS | Shop platform | Framework | CDN | Hosting | Analytics |
| --- | --- | --- | --- | --- | --- | --- |
| techcrunch.com | WordPress |  |  | Cloudflare | WordPress VIP | ["Google Tag Manager"] |
| www.gymshark.com | Contentful | Shopify | Next.js | Amazon CloudFront |  | [] |

## What each row contains

| Field | What it is |
| --- | --- |
| `input` | The domain or link from the input |
| `url` | Homepage URL after redirects |
| `domain` | Host name of the final URL |
| `statusCode` | Status code of the homepage |
| `cms` | Content management system or site builder, if found |
| `ecommerce` | E-commerce platform, if found |
| `framework` | JavaScript framework, if found |
| `cdn` | CDN or edge network, if found |
| `hosting` | Hosting platform, if found |
| `analytics` | Analytics and tag managers found |
| `advertising` | Advertising pixels and tags found |
| `technologies` | Every technology found: name, category, version (or null) and evidence |
| `technologyCount` | Number of technologies found |
| `scrapedAt` | ISO time of the request |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/website-tech-stack-detector), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~website-tech-stack-detector/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls":["dtb-web.com","www.squarespace.com"],"proxyConfiguration":{"useApifyProxy":false},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/website-tech-stack-detector` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--website-tech-stack-detector`.

Input used above:

```json
{
  "urls": [
    "dtb-web.com",
    "www.squarespace.com"
  ],
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "maxResults": 10
}
```

## Limits

- Only the homepage is checked; a shop under a subfolder or a separate subdomain needs its own URL.
- Websites can hide or change their fingerprints. A match is evidence, not a guarantee.
- If a site fails after retries (time-out, server error), the run ends Failed and RUN_SUMMARY names it; the other sites are saved.

## Use cases

- Find Shopify or WooCommerce stores in a list of domains for an app or agency pitch.
- Check which sites in a lead list still run an old WordPress version.
- See which competitors use Meta Pixel, TikTok Pixel or Google Ads tags.
- Group a prospect list by CMS before sending a migration offer.
- Track tech changes of a set of sites with a weekly schedule.
