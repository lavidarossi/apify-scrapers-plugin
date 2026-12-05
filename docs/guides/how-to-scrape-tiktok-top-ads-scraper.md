---
title: "How to scrape TikTok Creative Center top ads"
description: "Export TikTok top ads from the Creative Center by country, industry and objective: ad caption, video, landing page, CTR score, new ads since last run."
actor: https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper
---

# How to scrape TikTok Creative Center top ads

Get TikTok top ads from the TikTok Creative Center (ads.tiktok.com/business/creativecenter), the public library where TikTok shows the best-performing ads per market. Pick countries, a period, sort orders, industries and campaign objectives; the Actor returns one row per ad with the ad text, the video, TikTok's CTR score, likes, budget band and, with details on, the landing page and every country the ad ran in. Schedule it and it tells you which ads are new since the last run.

Tool: [TikTok Top Ads Scraper: Creative Center Ads by Country](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) on Apify. Price: $1.00 per 1,000 ad result rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Ad text | Brand | Industry | Objective | CTR score | Likes | Landing domain |
| --- | --- | --- | --- | --- | --- | --- |
| Some moments deserve a place on the wall. Turn a favorite family ph... |  | Gifts & Flowers | Conversions | 0.84 | 1 | purrwarm.com |

## What each row contains

| Field | What it is |
| --- | --- |
| `adId` | Creative Center ID of the ad |
| `adTitle` | The ad caption as shown on TikTok |
| `brandName` | Advertiser brand name when TikTok shows one |
| `industry` | Industry name |
| `industryId` | Creative Center industry ID |
| `objective` | Campaign objective name, for example Conversions |
| `ctrScore` | Creative Center CTR score between 0 and 1 as TikTok returns it; higher is better |
| `likes` | Likes on the ad |
| `budgetBand` | Creative Center budget band as TikTok returns it (0, 1 or 2); higher means a bigger budget |
| `videoId` | TikTok video ID of the ad |
| `videoUrl` | 720p video file link; TikTok signs it, so it expires after some hours |
| `coverUrl` | Cover image link (signed, expires) |
| `videoDurationSeconds` | Video length in seconds |
| `videoWidth` | Video width in pixels |
| `videoHeight` | Video height in pixels |
| `landingPage` | Page the ad links to. Null when details are off or TikTok shows none |
| `landingDomain` | Domain of the landing page, without www |
| `adCountries` | Every country code the ad ran in. Null when details are off |
| `adSource` | Where the ad was made, for example TikTok Ads Manager. Null when details are off |
| `comments` | Comment count. Null when details are off |
| `shares` | Share count. Null when details are off |
| `hasVoiceOver` | True when the ad has a voice-over. Null when details are off |
| `keywords` | Keywords Creative Center tags the ad with. Null when details are off or there are none |
| `country` | Country filter this row was found with |
| `period` | Period filter in days |
| `sortBy` | Sort order this row was found with |
| `industryFilter` | Industry filter used, or null for all |
| `objectiveFilter` | Objective filter used, or null for all |
| `rank` | Position in the Creative Center list for these filters (1 = top) |
| `isNew` | True when this Actor had not returned the ad before for the same filter set |
| `firstSeenAt` | When this Actor first returned the ad for the same filter set (ISO 8601) |
| `scrapedAt` | When the row was fetched (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~tiktok-top-ads-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"countries":["US"],"period":"30","sortBy":["for_you"],"includeDetails":true,"onlyNewAds":false,"proxyConfiguration":{"useApifyProxy":true},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/tiktok-top-ads-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--tiktok-top-ads-scraper`.

Input used above:

```json
{
  "countries": [
    "US"
  ],
  "period": "30",
  "sortBy": [
    "for_you"
  ],
  "includeDetails": true,
  "onlyNewAds": false,
  "proxyConfiguration": {
    "useApifyProxy": true
  },
  "maxResults": 10
}
```

## Limits

- Up to 20 ads per combination of country, sort order, industry and objective (Creative Center's logged-out limit).
- Video and cover links are signed by TikTok and expire; download them soon after the run.
- CTR score and budget band are TikTok's own bands, not exact CTR or spend.
- TikTok can change Creative Center at any time. The run then fails with a clear error and we fix it.

## Use cases

- Watch the top ads in your industry every week and get only the new ones.
- Collect landing pages of top TikTok advertisers in a market before you pitch them.
- Build a swipe file of winning ad hooks per country and objective.
- Compare which industries and objectives dominate the top ads in the US, UK and EU.
