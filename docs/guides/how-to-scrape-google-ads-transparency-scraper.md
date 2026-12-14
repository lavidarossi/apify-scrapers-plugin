---
title: "How to scrape Google Ads Transparency Center"
description: "Scrape the Google Ads Transparency Center (Google ads library) by domain or advertiser ID: ad format, first and last shown, preview link, country."
actor: https://apify.com/lavidarossi.bv/google-ads-transparency-scraper
---

# How to scrape Google Ads Transparency Center

This Actor reads the public Google Ads Transparency Center (adstransparency.google.com) and returns one row per ad creative: who runs it, the ad format, when it was first and last shown, and a link to the ad. Give it advertiser domains such as nike.com or advertiser IDs (AR followed by 20 digits), and optionally a country.

Tool: [Google Ads Library Scraper: Transparency Center Competitor Ads](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) on Apify. Price: $0.45 per 1,000 ad result rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Advertiser | Format | First shown | Last shown | Days running | Ad page | Query |
| --- | --- | --- | --- | --- | --- | --- |
| Nike, Inc. | TEXT | 2026-11-22T13:04:46.000Z | 2026-11-26T17:16:15.000Z | 4 | https://adstransparency.google.com/advertiser/AR1673507632351228723... | AR16735076323512287233 |

## What each row contains

| Field | What it is |
| --- | --- |
| `query` | The domain or advertiser ID this row was found with |
| `queryType` | domain or advertiserId |
| `region` | Country filter used (ISO code) or anywhere |
| `advertiserId` | Google advertiser ID (AR...) |
| `advertiserName` | Verified advertiser name as shown by Google |
| `creativeId` | Google creative ID (CR...) |
| `format` | TEXT, IMAGE or VIDEO |
| `targetDomain` | Domain shown with the ad, when Google lists one |
| `firstShownAt` | First date the ad was shown (ISO 8601, UTC) |
| `lastShownAt` | Last date the ad was shown (ISO 8601, UTC) |
| `daysRunning` | Days between first and last shown |
| `imageUrl` | Archived image of the ad, when Google provides one |
| `previewUrl` | Google's preview script URL for text and video ads, when there is no archived image |
| `adUrl` | Link to the ad in the Transparency Center |
| `scrapedAt` | When this row was collected (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~google-ads-transparency-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"domains":["nike.com"],"region":"anywhere","format":"all","proxyConfiguration":{"useApifyProxy":true},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/google-ads-transparency-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--google-ads-transparency-scraper`.

Input used above:

```json
{
  "domains": [
    "nike.com"
  ],
  "region": "anywhere",
  "format": "all",
  "proxyConfiguration": {
    "useApifyProxy": true
  },
  "maxResults": 10
}
```

## Limits

- Google pages results 40 at a time; large advertisers can have tens of thousands of ads, so set a maximum.
- Google can change the Transparency Center at any time. The Actor fails the run with a clear error when the response shape changes, and we fix it.
- Ad text and landing pages are not included; open the ad page link for the full preview.

## Use cases

- Track which ads a competitor started this week and which ones they keep running.
- Check whether a brand advertises in a given country before you pitch them.
- Collect ad examples for a niche to study formats and messages.
- Feed a weekly report: run it on a schedule and compare the creative IDs with the last run.
