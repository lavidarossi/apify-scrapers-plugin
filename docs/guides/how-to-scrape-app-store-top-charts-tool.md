---
title: "How to monitor app rank in the App Store top charts"
description: "Follow the App Store top charts per country: top free and top paid apps with rank, rating and price, and which apps entered, climbed, dropped or left."
actor: https://apify.com/lavidarossi.bv/app-store-top-charts-tool
---

# How to monitor app rank in the App Store top charts

This app rank monitor follows the App Store top charts for the countries you pick: the top free and top paid apps, up to 100 per chart. Every run compares the chart with the list of the run before and marks each app as new, climbed, dropped, unchanged or left the chart, with the old rank and the number of places it moved. Turn on Only changed apps to get just the moves, for example as a daily alert. App details add price, rating, ratings count, category, version, update date, size and bundle ID. It reads Apple's public chart feed and lookup API, without a login or an API key. It follows the overall top charts, not the rank of an app for a search term.

Tool: [App Rank Monitor: App Store Top Charts & Rank Changes](https://apify.com/lavidarossi.bv/app-store-top-charts-tool) on Apify. Price: $0.20 per 1,000 chart entry rows; extras: app details $0.50, rank change $0.50 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [See the top 25 free iPhone apps in the US today](https://apify.com/lavidarossi.bv/app-store-top-charts-tool/examples/top-free-iphone-apps-us): Returns the current top 25 free iPhone apps on the US App Store with developer, category, rating and number of ratings. Run it again and every row also shows how many places the app moved.
- [Compare App Store top charts by country](https://apify.com/lavidarossi.bv/app-store-top-charts-tool/examples/app-store-top-charts-by-country): Puts the 10 most downloaded free iPhone apps of the US, the UK, Germany and Japan in one table, so you can see which apps lead everywhere and which only at home.
- [Get the top paid iPhone apps with price and rating](https://apify.com/lavidarossi.bv/app-store-top-charts-tool/examples/top-paid-iphone-apps): Lists the 25 best selling paid iPhone apps in the US with price, developer, category, rating and number of ratings. Good for research into what people still pay for up front.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Country | Chart | Rank | App | Change | Places moved | Developer |
| --- | --- | --- | --- | --- | --- | --- |
| US | top-free | 4 | ChatGPT | baseline |  | OpenAI OpCo, LLC |
| GB | top-paid | 1 | Driving Theory Test 4 in 1 Kit | baseline |  | Driving Test Success Limited |
| DE | top-free | 1 | Muse von Meta | baseline |  | Meta Platforms, Inc. |

## What each row contains

| Field | What it is |
| --- | --- |
| `country` | App Store country code |
| `chart` | top-free or top-paid |
| `rank` | Position in the chart, 1 is first. Null on a row for an app that left the chart |
| `appId` | Numeric App Store ID |
| `title` | App name |
| `developerName` | Developer or publisher name shown in the store |
| `url` | Link to the app in that country's store |
| `iconUrl` | App icon, 100 x 100 pixels |
| `releasedAt` | First release date (YYYY-MM-DD) |
| `category` | Primary category. With app details Apple gives it in English; without, it comes from the chart feed and can be empty |
| `categories` | All categories of the app, in the language of that country's store |
| `price` | Price in the local currency, 0 for free (app details) |
| `currency` | Currency code (app details) |
| `rating` | Average star rating, 1 to 5, in that country (app details). Null when the app has no ratings |
| `ratingsCount` | Number of ratings in that country (app details) |
| `version` | Current version (app details) |
| `updatedAt` | Release date of the current version, ISO 8601 (app details) |
| `sizeBytes` | Download size in bytes (app details) |
| `bundleId` | Bundle identifier (app details) |
| `contentRating` | Age rating in that country (app details) |
| `changeType` | new, up, down, same or left compared with the last run; baseline when there was no earlier list; null when tracking is off or the rank is below the earlier list's depth |
| `previousRank` | Rank in the last run's list. Null when the app was not in it. Present only when an earlier list was compared |
| `rankChange` | Previous rank minus rank: positive means it climbed. Present only when an earlier list was compared |
| `previousCheckedAt` | When the earlier list was saved (ISO 8601). Present only when an earlier list was compared |
| `chartUpdatedAt` | When Apple last updated the chart feed (ISO 8601) |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/app-store-top-charts-tool), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~app-store-top-charts-tool/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"countries":["US"],"charts":"top-free","appsPerChart":10,"maxResults":100}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/app-store-top-charts-tool` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--app-store-top-charts-tool`.

Input used above:

```json
{
  "countries": [
    "US"
  ],
  "charts": "top-free",
  "appsPerChart": 10,
  "maxResults": 100
}
```

## Limits

- Only the two app charts Apple's public feed has: top free and top paid, up to 100 apps each. No top grossing chart, no category charts, no Mac, iPad-only or Apple TV charts.
- Apple's chart feed is often slow on a chart it has not served for a while: it can time out after 30 seconds or answer HTTP 502 or 504 (on 2026-12-15 the UK charts failed this way three times in the probe, and loaded on the second or third try in a later run). Each request is retried 4 times. A chart that still fails is listed in RUN_SUMMARY; when nothing could be saved the run ends with status Failed.
- Paid charts can hold a few apps less than 100 (97 to 99 in Germany, Japan and the UK on 2026-12-15).
- Requests are limited to 30 per minute in total, because Apple asks for about 20 per minute on its lookup API. Each chart is one request, plus one lookup request with app details.
- Rank changes compare with the last run that finished with every row saved, for the same tracking name, country and chart. A run stopped by Maximum rows or the maximum cost updates no history, so its changes come up again in the next run.
- Apps below the depth of the earlier list have no known previous rank: changeType is null for them. Keep Apps per chart the same between runs.
- An app that left the chart gets a row with its previous rank, name, developer and link only; rank and app details are empty.
- The history is kept in your Apify account in a key-value store named app-store-top-charts-history, per tracking name, country and chart.
- Apple updates the feed on its own schedule; chartUpdatedAt shows when. Two runs within the same feed update show no changes.
- Countries without an App Store are rejected as invalid input.

## Use cases

- Follow where your app and your competitors rank in the top charts of your markets, on a schedule.
- Get a daily list of the apps that entered or left the top 100 in a country.
- Compare the top paid apps across countries with their prices and ratings.
- See which new apps enter and climb the charts from one run to the next.
