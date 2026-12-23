---
title: "How to monitor a sitemap and get all URLs of a website"
description: "Extract all URLs and lastmod dates from the sitemap.xml of any website, or monitor sitemaps and get only the new and removed pages since the last run."
actor: https://apify.com/lavidarossi.bv/sitemap-urls-scraper
---

# How to monitor a sitemap and get all URLs of a website

Use it as a sitemap extractor to get every URL a website lists, or as a sitemap monitor to get only the pages that were added or removed since the last run. Give it domains, homepage links or sitemap links, up to 1,000 sites per run. It finds each site's sitemap.xml files through robots.txt, opens nested sitemap indexes and gzipped files, and saves one row per page with lastmod, changefreq, priority, number of images, hreflang alternates and the sitemap file it came from. Filter by text in the URL (such as /blog/) or by lastmod date. It reads sitemaps only, with plain HTTP requests: pages that are not in a sitemap are not found.

Tool: [Sitemap Monitor & Sitemap Extractor: New Pages, All URLs](https://apify.com/lavidarossi.bv/sitemap-urls-scraper) on Apify. Price: $0.20 per 1,000 sitemap URL rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Get all URLs from a website's sitemap](https://apify.com/lavidarossi.bv/sitemap-urls-scraper/examples/yoast-sitemap-urls): Finds the sitemap of a site through robots.txt, follows sitemap index files and returns every page URL with its last modified date. The example reads the first 10 URLs per run from yoast.com.
- [Find pages a website changed in the last 30 days](https://apify.com/lavidarossi.bv/sitemap-urls-scraper/examples/pages-changed-last-30-days): Reads the sitemap of a site and keeps only the URLs with a last modified date in the past 30 days. The example shows what yoast.com updated, a quick way to follow a competitor's content.
- [Monitor a sitemap for new and removed pages](https://apify.com/lavidarossi.bv/sitemap-urls-scraper/examples/monitor-sitemap-for-new-pages): Remembers the URLs of a site and, from the second run on, returns only pages that were added or removed since the last run. Add a schedule to follow a site every day. The example watches crawlee.dev.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| URL | Last modified | Change frequency | Priority | Images | Sitemap file | Site |
| --- | --- | --- | --- | --- | --- | --- |
| https://crawlee.dev/blog |  | weekly | 0.5 | 0 | https://crawlee.dev/sitemap.xml | crawlee.dev |
| https://yoast.com/seo-blog/ | 2026-12-18T13:08:55+00:00 |  |  | 0 | https://yoast.com/post-sitemap.xml | yoast.com |
| https://yoast.com/how-to-remove-www-from-your-url/ | 2018-11-13T13:37:51+00:00 |  |  | 1 | https://yoast.com/post-sitemap.xml | yoast.com |

## What each row contains

| Field | What it is |
| --- | --- |
| `url` | Page URL as listed in the sitemap (loc) |
| `lastmod` | lastmod value exactly as the sitemap gives it, null when missing |
| `changefreq` | changefreq value in lowercase, null when missing |
| `priority` | priority value from 0.0 to 1.0, null when missing or out of range |
| `imageCount` | Number of image entries (image:image) listed for the URL; null on removed rows |
| `alternates` | Alternate language versions listed for the URL (xhtml:link): hreflang and href. Empty when none; null on removed rows |
| `sitemapUrl` | The sitemap file the URL was read from; null on removed rows |
| `site` | Host name of the input line the row belongs to |
| `changeType` | added or removed when change tracking is on (baseline on a first run with Save the list on the first tracked run), otherwise null |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/sitemap-urls-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~sitemap-urls-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"sites":["crawlee.dev","yoast.com"],"maxUrlsPerSite":10,"maxResults":20}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/sitemap-urls-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--sitemap-urls-scraper`.

Input used above:

```json
{
  "sites": [
    "crawlee.dev",
    "yoast.com"
  ],
  "maxUrlsPerSite": 10,
  "maxResults": 20
}
```

## Limits

- Sites with bot protection (Cloudflare, Akamai, Fastly and similar) may refuse server requests with HTTP 402 or 403. Such files are skipped with the status in the reason; the Actor does not try to get around a refusal and has no proxy option.
- Per site: at most 1,000 sitemap files, index files nested at most 5 levels deep, files of at most 50 MB after unpacking (the protocol limit). A larger file is read up to 50 MB and the site is marked incomplete in RUN_SUMMARY.
- RSS and Atom feeds, which Google also accepts as sitemaps, are not read.
- lastmod is saved as the site wrote it. The date filters read the W3C formats (YYYY-MM-DD, with or without time and zone); a lastmod in another format counts as missing.
- Repeated URLs within one site are found exactly for the first 1,000,000 URLs; after that by a 52-bit hash, so on a site with 10 million URLs there is about a 1 in 100 chance that one new URL is taken for a repeat and left out.
- Change tracking: at most 200,000 URLs per site, and it cannot be combined with Modified since or Modified within days.
- Maximum results is 10,000 by default. Raise it for large sites.

## Use cases

- Get the full URL list of a site for an SEO audit, a migration or a redirect map.
- Watch a competitor's sitemap on a schedule and get the pages they add or remove.
- Find pages changed in the last 7 days to re-crawl, re-index or re-check.
- Feed the URLs of one section (for example /blog/) into another scraper or an AI pipeline.
- Check hreflang alternates and lastmod coverage across many sites.
