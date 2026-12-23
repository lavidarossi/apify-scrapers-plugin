---
title: "How to look up Google Ads by website"
description: "See which Google ads a website runs: text, image and video ads from the Ads Transparency Center with first and last date shown, per country. CSV or JSON."
actor: https://apify.com/lavidarossi.bv/google-ads-transparency-scraper
---

# How to look up Google Ads by website

See Google ads by website: give a domain such as nike.com, or an advertiser ID, and get one row for every ad it runs. The Actor reads the public Google Ads Transparency Center and returns the advertiser, the ad format (text, image or video), an image or preview, the first and last date the ad was shown, the number of days between them and a link to the ad. Pick one country or all of them. Ads that have run for months are the ones a competitor keeps paying for, and a weekly run shows which ads are new. Google shows no spend or impressions for normal ads, so they are not in the data.

Tool: [Google Ads by Website: Ads Transparency Center Scraper](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper) on Apify. Price: $0.45 per 1,000 ad result rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [See which Google ads a website runs](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper/examples/ads-for-a-domain): Enter a domain and get its ads from the Google Ads Transparency Center with advertiser, format, first and last day shown, days running, image and link. The example looks up nike.com.
- [Find the YouTube and video ads of a competitor](https://apify.com/lavidarossi.bv/google-ads-transparency-scraper/examples/competitor-google-video-ads): Lists the video ads a company shows through Google in one country, with the number of days each ad has been running. The example looks up video ads of adidas.com in the US.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Advertiser | Format | First shown | Last shown | Days running | Ad page | Query |
| --- | --- | --- | --- | --- | --- | --- |
| Nike, Inc. | TEXT | 2026-12-13T05:02:31.000Z | 2026-12-23T11:01:48.000Z | 10 | https://adstransparency.google.com/advertiser/AR1673507632351228723... | nike.com |
| Nike, Inc. | TEXT | 2026-12-13T05:03:46.000Z | 2026-12-23T11:01:25.000Z | 10 | https://adstransparency.google.com/advertiser/AR1673507632351228723... | nike.com |
| Nike, Inc. | TEXT | 2026-12-13T05:08:42.000Z | 2026-12-23T11:00:23.000Z | 10 | https://adstransparency.google.com/advertiser/AR1673507632351228723... | nike.com |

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
