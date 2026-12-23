---
title: "How to get technographics data for a list of websites"
description: "Find the CMS, Shopify or WooCommerce, analytics, ad pixels, CDN and hosting behind a list of websites. Technographic data per domain, as CSV or JSON."
actor: https://apify.com/lavidarossi.bv/website-tech-stack-detector
---

# How to get technographics data for a list of websites

Technographics data tells you which tools a company's website runs on. Give this Actor a list of domains and it opens each homepage once, reads the HTML and response headers, and returns the tech stack: CMS (WordPress, Wix, Squarespace, Webflow), shop platform (Shopify, WooCommerce, Magento), JavaScript framework (Next.js, Nuxt, React), analytics and ad pixels (Google Analytics, Tag Manager, Meta Pixel, TikTok Pixel), CDN and hosting (Cloudflare, CloudFront, Vercel, Netlify). One row per website, with each technology, its category, the version when the page shows one, and the evidence. Use it to find Shopify stores in a lead list, to group prospects by CMS, or to follow changes every week. About 70 technologies, plain HTTP requests, no browser.

Tool: [Technographics Data: Website Tech Stack Detector in Bulk](https://apify.com/lavidarossi.bv/website-tech-stack-detector) on Apify. Price: $1.50 per 1,000 website rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Find out what tech stack a website uses](https://apify.com/lavidarossi.bv/website-tech-stack-detector/examples/squarespace-tech-stack): Detects the CMS, shop software, framework, analytics, ad tags, CDN and hosting of a website from its public page. The example checks squarespace.com and python.org.
- [Check which websites in a list run on Shopify](https://apify.com/lavidarossi.bv/website-tech-stack-detector/examples/is-it-a-shopify-store): Give a list of shops and see which ones run on Shopify and which use something else, together with their analytics and ad tags. The example checks three shops and one other site.
- [Check if a website is made with WordPress](https://apify.com/lavidarossi.bv/website-tech-stack-detector/examples/wordpress-or-something-else): Shows per website whether it runs on WordPress or another CMS, and which hosting and analytics it uses. The example checks TechCrunch, WordPress.org, Squarespace and Node.js.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Domain | CMS | Shop platform | Framework | CDN | Hosting | Analytics |
| --- | --- | --- | --- | --- | --- | --- |
| colourpop.com |  | Shopify |  | Cloudflare |  | ["Google Tag Manager","Microsoft Clarity"] |
| www.squarespace.com | Squarespace |  |  |  |  | ["Google Tag Manager"] |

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
  -d '{"urls":["colourpop.com","www.squarespace.com"],"proxyConfiguration":{"useApifyProxy":false},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/website-tech-stack-detector` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--website-tech-stack-detector`.

Input used above:

```json
{
  "urls": [
    "colourpop.com",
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
