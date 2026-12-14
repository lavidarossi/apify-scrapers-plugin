---
title: "How to get all URLs of a website from its sitemaps"
description: "Sitemap scraper and URL extractor: get all URLs of a website from its XML sitemaps, with robots.txt discovery, nested sitemap indexes, .xml.gz files, lastmod filter and added or removed URLs per run."
actor: https://apify.com/lavidarossi.bv/sitemap-urls-scraper
---

# How to get all URLs of a website from its sitemaps

A sitemap scraper and URL extractor: get all URLs of a website from its XML sitemaps. Sitemap URLs scraper for SEO and content work. Give it domains, homepage URLs or sitemap URLs; it reads each site's robots.txt, follows its Sitemap lines (or tries /sitemap.xml and /sitemap_index.xml), opens nested sitemap indexes and gzipped .xml.gz files, and saves one row per page URL with lastmod, changefreq, priority, the number of images and the hreflang alternates listed for it, plus the sitemap file it came from. Filter by text in the URL or by lastmod date. With change tracking on, a run returns only the URLs that were added to or removed from the sitemaps since the run before. Plain HTTP requests, no browser.

Tool: [Sitemap Extractor & XML Sitemap Scraper: All Website URLs](https://apify.com/lavidarossi.bv/sitemap-urls-scraper) on Apify. Price: $0.20 per 1,000 sitemap url rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `url` | `lastmod` | `changefreq` | `priority` | `imageCount` | `sitemapUrl` |
| --- | --- | --- | --- | --- | --- |
| https://yoast.com/seo-blog/ | 2026-12-02T14:15:40+00:00 |  |  | 0 | https://yoast.com/post-sitemap.xml |
| https://yoast.com/how-to-remove-www-from-your-url/ | 2018-11-13T13:37:51+00:00 |  |  | 1 | https://yoast.com/post-sitemap.xml |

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
| `changeType` | added or removed when change tracking is on, otherwise null |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/sitemap-urls-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~sitemap-urls-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"sites": ["dtb-web.com", "yoast.com"], "maxUrlsPerSite": 10, "urlContains": ["/blog/"], "modifiedSince": "2026-11-01", "modifiedWithinDays": 0, "trackChanges": false, "maxResults": 20}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/sitemap-urls-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--sitemap-urls-scraper`.

Input used above:

```json
{
  "sites": [
    "dtb-web.com",
    "yoast.com"
  ],
  "maxUrlsPerSite": 10,
  "urlContains": [
    "/blog/"
  ],
  "modifiedSince": "2026-11-01",
  "modifiedWithinDays": 0,
  "trackChanges": false,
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
