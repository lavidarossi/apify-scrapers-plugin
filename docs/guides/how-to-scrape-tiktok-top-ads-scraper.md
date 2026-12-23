---
title: "How to find winning ads on TikTok by country"
description: "Export winning TikTok ads from the Creative Center by country, industry and objective: video, CTR score, likes, budget band and landing page. New ads only."
actor: https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper
---

# How to find winning ads on TikTok by country

Collect winning ads on TikTok by country, industry and campaign objective. The Actor reads the Top Ads library of the TikTok Creative Center, where TikTok shows the best-performing ads per market, and returns one row per ad: the ad text, the video file, TikTok's CTR score, likes, comments, shares, budget band, the landing page and every country the ad ran in. Put it on a schedule with Only new ads on and you get the new winning ads since the last run, ready for a swipe file or a creative test plan. TikTok shows visitors the first 20 ads per set of filters; more countries, industries and sort orders in one run give you more ads.

Tool: [Winning Ads on TikTok: Creative Center Top Ads by Country](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper) on Apify. Price: $0.70 per 1,000 ad result rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Get the top TikTok ads in the US of the last 30 days](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper/examples/top-us-ads-30-days): Returns top TikTok ads in the US from the Creative Center with ad title, brand, industry, goal, CTR score, likes, landing page and video link. Change the country or the period.
- [Find winning TikTok ads for beauty products](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper/examples/tiktok-beauty-ads): Returns top TikTok ads in beauty and personal care for the US and the UK, sorted by click rate, with brand, landing page, likes and video link. Pick another industry to research your own.
- [See the most liked TikTok ads in Germany this week](https://apify.com/lavidarossi.bv/tiktok-top-ads-scraper/examples/tiktok-ads-germany-this-week): Returns top TikTok ads in Germany of the last 7 days sorted by likes, with brand, industry, landing page and video link. Works for every country in the Creative Center.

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
- With ad details on, the Actor reads about 28 ads per minute, just under the pace TikTok gives one visitor: 100 ads take about 4 minutes. With details off, 100 ads take seconds.
- Video and cover links are signed by TikTok and expire; download them soon after the run.
- CTR score and budget band are TikTok's own bands, not exact CTR or spend.
- TikTok can change Creative Center at any time. The run then fails with a clear error and we fix it.

## Use cases

- Watch the top ads in your industry every week and get only the new ones.
- Collect landing pages of top TikTok advertisers in a market before you pitch them.
- Build a swipe file of winning ad hooks per country and objective.
- Compare which industries and objectives dominate the top ads in the US, UK and EU.
