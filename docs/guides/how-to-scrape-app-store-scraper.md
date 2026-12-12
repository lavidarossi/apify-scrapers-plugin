---
title: "How to scrape Apple App Store apps, reviews and keyword rank"
description: "App Store scraper for iOS app reviews and app store optimization (ASO): export Apple App Store app details, ratings and reviews, and check search rank per keyword and country. No reviewer names."
actor: https://apify.com/lavidarossi.bv/app-store-scraper
---

# How to scrape Apple App Store apps, reviews and keyword rank

An App Store scraper for iOS app reviews, app details and app store optimization (ASO) keyword rank. An App Store Scraper for app research and app store optimisation (ASO). Give it numeric app IDs or App Store links to get app details, ratings and reviews per country. Give it search terms to get search results, and the position of the apps you track. It reads Apple's public iTunes Lookup API, Search API and customer review feed without a login or an API key. Reviewer names and profile links are never saved.

Tool: [App Store Scraper: iOS Reviews, Apps & ASO Keyword Rank](https://apify.com/lavidarossi.bv/app-store-scraper) on Apify. Price: $0.20 per 1,000 rows; extras: app details $1.80 per 1,000, keyword rank $1.80 per 1,000. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `type` | `appId` | `country` | `title` | `url` | `bundleId` |
| --- | --- | --- | --- | --- | --- |
| app | 324684580 | US | Spotify: Music and Podcasts | https://apps.apple.com/us/app/id324684580 | com.spotify.client |
| review | 324684580 | US |  | https://apps.apple.com/us/app/id324684580 |  |

## What each row contains

| Field | What it is |
| --- | --- |
| `type` | app, searchResult, rank or review |
| `appId` | Numeric App Store ID |
| `country` | Country code the row was read with |
| `title` | App name (app and search rows, and rank rows of an app that was found) |
| `url` | Link to the app in that country |
| `bundleId` | Bundle identifier |
| `developerName` | Developer name shown in the store |
| `developerId` | Numeric developer ID |
| `developerWebsite` | Website listed for the app. Null when the link holds an email address or phone number |
| `category` | Primary category |
| `categories` | All categories |
| `score` | Average star rating, 1 to 5. Null when the app has none |
| `ratingsCount` | Number of ratings in that country |
| `currentVersionScore` | Rating field Apple gives for the current version |
| `currentVersionRatingsCount` | Count field Apple gives for the current version |
| `price` | Price in the local currency, 0 for free |
| `currency` | Currency code |
| `free` | True when the price is 0 |
| `formattedPrice` | Price as Apple writes it |
| `contentRating` | Age rating in that country |
| `version` | Current version |
| `minimumOsVersion` | Lowest OS version |
| `sizeBytes` | Download size in bytes |
| `languages` | Two-letter codes of the app languages |
| `releasedAt` | First release date (ISO 8601) |
| `updatedAt` | Release date of the current version (ISO 8601) |
| `description` | App description |
| `releaseNotes` | Notes of the current version |
| `iconUrl` | Icon image link |
| `screenshotUrls` | iPhone screenshot links |
| `ipadScreenshotUrls` | iPad screenshot links |
| `searchTerm` | The keyword (search and rank rows) |
| `position` | Position in the search results, 1 is first. Null on a rank row when the app was not among them |
| `resultsChecked` | Number of results the search API gave (rank rows) |
| `reviewId` | ID of the review |
| `stars` | Stars of the review, 1 to 5 |
| `reviewTitle` | Title of the review |
| `text` | Text of the review |
| `reviewedAt` | Date the feed gives for the review (ISO 8601) |
| `appVersion` | App version the review was written for |
| `voteSum` | Vote sum the feed gives |
| `voteCount` | Number of votes on the review |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/app-store-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~app-store-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"appIds": ["324684580"], "searchTerms": ["meditation"], "trackApps": ["493145008"], "countries": ["US"], "reviewsPerApp": 5, "maxSearchResults": 10, "maxResults": 100, "proxyConfiguration": {"useApifyProxy": false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/app-store-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--app-store-scraper`.

Input used above:

```json
{
  "appIds": [
    "324684580"
  ],
  "searchTerms": [
    "meditation"
  ],
  "trackApps": [
    "493145008"
  ],
  "countries": [
    "US"
  ],
  "reviewsPerApp": 5,
  "maxSearchResults": 10,
  "maxResults": 100,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- Requests are limited to 20 per minute, because Apple asks for about that on the Search API. 100 app IDs share one lookup request per country; each search and each page of 50 reviews is one request. A run has a one hour timeout by default, so raise it for large jobs.
- Search covers iPhone apps. Mac and iPad-only apps can be looked up by ID but can show as not ranked.
- Apple sends no ratings for some apps, for example Xcode (a Mac app): score is then null and ratingsCount 0.
- The search API can return loosely related apps for a term that matches nothing.
- Reviews are limited to the newest or most helpful 500 per app and country, written reviews only.
- Reviews are exported for the apps in App IDs, not for apps found by a search.
- Not covered: top charts, in-app purchases, star histogram, subtitle, developer replies and privacy labels.
- Email addresses and phone numbers are removed from text fields by pattern, so some may remain.
- Countries without an App Store are rejected as invalid input.
- Apple can change or limit these endpoints at any time. The run then fails with a clear error.

## Use cases

- Track where your app ranks for your keywords in several countries, on a schedule.
- Compare competitor apps: rating, ratings count, price, version and update date in one table.
- Export recent reviews of a competitor to see what its users complain about.
- Feed app reviews to an LLM for topic analysis without handling reviewer names.
