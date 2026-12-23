---
title: "How to export iPhone reviews from the App Store by country"
description: "Export iPhone and iPad app reviews, ratings and app details from the App Store for any country, and check where an app ranks for a search term. No login."
actor: https://apify.com/lavidarossi.bv/app-store-scraper
---

# How to export iPhone reviews from the App Store by country

Export iPhone reviews and iOS reviews of any app from the App Store. Give app IDs or App Store links and pick countries: each review is a row with stars, title, text, date, app version and helpful votes, newest or most helpful first. You also get one row per app and country with the rating, ratings count, price, version, release notes, size, languages and screenshots. Give search terms to get the search results, and the position of the apps you track, for app store optimization (ASO). It reads Apple's public lookup, search and review feeds, without a login or an API key. Apple gives at most 500 recent reviews per app and country. Reviewer names are never saved.

Tool: [iPhone Reviews Scraper: iOS App Store Reviews by Country](https://apify.com/lavidarossi.bv/app-store-scraper) on Apify. Price: $0.20 per 1,000 rows; extras: app details $1.80, keyword rank $1.80 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Compare the top meditation apps on the US App Store](https://apify.com/lavidarossi.bv/app-store-scraper/examples/meditation-apps-us): Searches the US App Store for meditation and returns the first 10 apps with rating, number of ratings and price, the position of Headspace for that search and its newest reviews.
- [Export App Store reviews of an app to CSV](https://apify.com/lavidarossi.bv/app-store-scraper/examples/export-app-store-reviews): Downloads the newest written reviews of an iPhone app in one country with stars, title, text, app version and date. The example exports 50 US reviews of Spotify.
- [Check the App Store rank of an app for your keywords](https://apify.com/lavidarossi.bv/app-store-scraper/examples/app-store-keyword-rank): Looks up the position of your app and a competitor for a list of search terms in one or more countries. The example checks Headspace and Calm for two terms in the US and the UK.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Row type | Country | App ID | Title | Rating | Ratings | Position |
| --- | --- | --- | --- | --- | --- | --- |
| app | US | 324684580 | Spotify: Music and Podcasts | 4.76762 | 43508860 |  |
| rank | US | 493145008 | Headspace: Sleep & Meditation |  |  | 2 |
| searchResult | US | 337472899 | Insight Timer: Meditate, Sleep | 4.89518 | 450256 | 1 |
| review | US | 324684580 |  |  |  |  |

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
  -d '{"appIds":["324684580"],"searchTerms":["meditation"],"trackApps":["493145008"],"countries":["US"],"reviewsPerApp":5,"maxSearchResults":10,"maxResults":100}'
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
  "maxResults": 100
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
