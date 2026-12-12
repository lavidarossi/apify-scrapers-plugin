---
title: "How to run a bulk on-page SEO audit"
description: "SEO audit and on-page SEO checker for page URLs in bulk: title, meta tags, headings, schema, Open Graph, AI crawler rules in robots.txt, sitemap, llms.txt and a 0-100 score with changes since the last run."
actor: https://apify.com/lavidarossi.bv/seo-audit-tool
---

# How to run a bulk on-page SEO audit

An SEO audit tool and on-page SEO checker for page URLs in bulk. SEO audit tool for a list of URLs. You give the pages; the Actor reads robots.txt, the sitemap and llms.txt of each host, follows each page's redirects one hop at a time (headers only), downloads the final HTML once, and runs 25 on-page and technical checks: title and meta description (present, length), one h1, canonical, noindex, language, viewport, word count, image alt text, JSON-LD schema (types and invalid blocks), Open Graph and Twitter tags, hreflang, HTTPS, redirect hops, HSTS, CSP and nosniff headers, robots.txt and sitemap presence, whether the page is listed in the sitemap, llms.txt, and whether ChatGPT, Claude and Perplexity search crawlers may read the page. Each page gets a 0-100 score with every check marked pass or fail. With change tracking on, each row also shows the score of the previous audit of the same URL, the score change, and which checks newly failed or were fixed.

Tool: [SEO Audit & On-Page SEO Checker: Bulk, Schema, AI Crawlers](https://apify.com/lavidarossi.bv/seo-audit-tool) on Apify. Price: $3.00 per 1,000 audited page rows; extras: change report $1.00 per 1,000. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `url` | `requestedUrl` | `score` | `scoreChange` | `title` | `wordCount` |
| --- | --- | --- | --- | --- | --- |
| https://www.python.org/ | https://www.python.org/ | 70 |  | Welcome to Python.org | 933 |

## What each row contains

| Field | What it is |
| --- | --- |
| `url` | Final URL of the page after redirects |
| `requestedUrl` | The URL from the input, normalised (https added to a bare domain, fragment removed) |
| `score` | 0-100: the weight of passed checks divided by the weight of all checks that apply to the page |
| `scoreChange` | Score minus the previous score (change tracking on and a previous audit exists), else null |
| `failedChecks` | IDs of the checks this page failed |
| `title` | Text of the title tag |
| `wordCount` | Words of visible body text (scripts, styles and templates left out) |
| `indexable` | False when the robots or googlebot meta tag, or the X-Robots-Tag header (unscoped or for googlebot), says noindex or none, or the canonical points to another URL |
| `aiCrawlersBlocked` | robots.txt tokens of AI crawlers that may not fetch this page |
| `newFailedChecks` | Checks that fail now and did not fail in the previous audit (change tracking), else null |
| `fixedChecks` | Checks that failed in the previous audit and pass now (change tracking), else null |
| `previousScore` | Score of the previous audit of the same requested URL (change tracking), else null |
| `previousAuditAt` | ISO time of the previous audit (change tracking), else null |
| `checks` | Every check: id, label, weight, passed (true, false, or null when it does not apply) and a short detail |
| `statusCode` | Status code of the final page |
| `redirectChain` | Each redirect hop before the final URL: url, statusCode and the next URL. Empty when there was no redirect |
| `titleLength` | Characters in the title |
| `metaDescription` | Content of the meta description tag |
| `metaDescriptionLength` | Characters in the meta description |
| `h1` | Text of each h1 heading |
| `headingCounts` | Number of h1 to h6 headings |
| `canonicalUrl` | Absolute canonical URL from the link tag or Link header |
| `canonicalIsSelf` | True when the canonical is the page's own URL (ignoring a trailing slash), null without a canonical |
| `metaRobots` | Content of the robots and googlebot meta tags |
| `xRobotsTag` | X-Robots-Tag response header |
| `language` | lang attribute of the html tag |
| `hasViewport` | True when a meta viewport tag is present |
| `imageCount` | Number of img tags |
| `imagesMissingAlt` | img tags without an alt attribute (alt="" counts as present: it marks a decorative image) |
| `internalLinks` | Links to the same host |
| `externalLinks` | Links to other hosts |
| `hreflang` | Alternate language links: lang and href |
| `jsonLdTypes` | @type values found in JSON-LD blocks, including nested @graph items |
| `jsonLdInvalidBlocks` | JSON-LD script blocks that are not valid JSON |
| `openGraph` | og:title, og:description, og:image, og:url and og:type (null when missing) |
| `twitterCard` | Content of the twitter:card meta tag |
| `securityHeaders` | Which of these response headers are set: hsts, contentSecurityPolicy, xContentTypeOptions, frameProtection (X-Frame-Options or CSP frame-ancestors), referrerPolicy, permissionsPolicy |
| `cacheControl` | Cache-Control response header |
| `htmlSizeKb` | Size of the HTML as received, in kilobytes |
| `robotsTxtFound` | True when the host answers /robots.txt with 2xx |
| `sitemapFound` | True when a sitemap from robots.txt or /sitemap.xml could be read |
| `inSitemap` | True when the page URL is listed in the sitemap; null when the sitemap is larger than the part read (5 files) |
| `llmsTxtFound` | True when /llms.txt answers 2xx with a text file (not an HTML page) |
| `aiCrawlersAllowed` | robots.txt tokens of AI crawlers that may fetch this page |
| `auditedAt` | ISO time of the audit |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/seo-audit-tool), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~seo-audit-tool/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls": ["https://dtb-web.com/", "https://www.python.org/"], "trackChanges": false, "respectRobotsTxt": true, "maxResults": 10, "proxyConfiguration": {"useApifyProxy": false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/seo-audit-tool` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--seo-audit-tool`.

Input used above:

```json
{
  "urls": [
    "https://dtb-web.com/",
    "https://www.python.org/"
  ],
  "trackChanges": false,
  "respectRobotsTxt": true,
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- Only the listed URLs are audited; links are not followed.
- No JavaScript rendering: client-side rendered content is not seen.
- Speed metrics such as Core Web Vitals and Lighthouse scores are not measured.
- Up to 5 sitemap files of at most 10 MB each per host are read (sitemap index files count), and at most 250,000 sitemap entries per host and 2,000,000 per run are kept; beyond that inSitemap can be null.
- Sites with bot protection may answer 403 to an automated request; those pages are skipped.
- Word count splits text on spaces, so Chinese, Japanese and Thai pages count low.
- A redirect made with JavaScript or a meta refresh tag is not followed or reported; only HTTP redirects are.
- The score uses our own weights. Use it to compare pages and runs, not as a prediction of rankings.

## Use cases

- Audit the key pages of a client site before and after a relaunch and see which checks changed.
- Run a weekly scheduled audit of landing pages and get the pages whose score dropped.
- Check whether a site blocks ChatGPT, Claude or Perplexity crawlers and whether it has an llms.txt.
- Find pages without a meta description, without an h1, with missing alt text or broken JSON-LD across many sites.
- Compare the technical SEO basics of competitor pages in one spreadsheet.
