---
title: "How to scrape Google Play: exact installs, reviews and keyword rank"
description: "Get exact installs, ratings, versions and reviews of Android apps by app ID or search term, per country, and check where an app ranks for a keyword."
actor: https://apify.com/lavidarossi.bv/google-play-scraper
---

# How to scrape Google Play: exact installs, reviews and keyword rank

Google Play shows a rounded number such as 10M+. This scraper also gives you the exact installs: the full install number in the page data, which Google does not show or document. Give app IDs or Play Store links and get installs, rating, star histogram, price, in-app price range, version, update dates, descriptions and reviews of each Android app. Give search terms to get the search results per country and the position of the apps you track, for app store optimization (ASO). Reviews come with text, stars, date, app version and the developer's reply. It reads the public Play Store web pages, without a login or an API key. Reviewer names and photos are never saved.

Tool: [Google Play Scraper: Exact Installs, Reviews & Keyword Rank](https://apify.com/lavidarossi.bv/google-play-scraper) on Apify. Price: $0.10 per 1,000 rows; extras: app details $1.90, search result $0.40, keyword rank $2.90 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Compare the top meditation apps on Google Play](https://apify.com/lavidarossi.bv/google-play-scraper/examples/meditation-apps-google-play): Searches Google Play in the US for meditation and returns the first 10 apps with rating and price, the position of Headspace, its installs and its newest reviews.
- [See the installs number behind Google Play's rounded one](https://apify.com/lavidarossi.bv/google-play-scraper/examples/google-play-exact-installs): Google Play shows installs as 1,000,000,000+. The page also holds a more precise number, and this task returns both. The example reads Duolingo, Spotify and WhatsApp.
- [Collect 1-star Google Play reviews of a competitor](https://apify.com/lavidarossi.bv/google-play-scraper/examples/one-star-android-reviews): Gets the newest 1-star reviews of an Android app with text, date, app version and the developer's reply. The example reads Duolingo. Read what users miss before you build.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Row type | Title | App ID | Country | Rating | Ratings | Install band |
| --- | --- | --- | --- | --- | --- | --- |
| app | Spotify: Music and Podcasts | com.spotify.music | US | 4.348644 | 36732045 | 1,000,000,000+ |
| rank | Headspace: Sleep & Meditation | com.getsomeheadspace.android | US |  |  |  |
| review |  | com.spotify.music | US |  |  |  |

## What each row contains

| Field | What it is |
| --- | --- |
| `type` | app, searchResult, rank or review |
| `appId` | Package name of the app |
| `country` | Country code the row was read with. Reviews carry the country whose app page answered first (usually the first listed), because Google Play picks reviews by language |
| `language` | Language code the row was read with |
| `title` | App title (app and search rows) |
| `url` | Link to the app on Google Play |
| `developerName` | Publisher name shown on Google Play |
| `developerId` | Developer ID or name used in the developer page link |
| `developerWebsite` | Website listed on the app page. Null when the link holds an email address or phone number |
| `category` | Category name |
| `categoryId` | Category code, for example MUSIC_AND_AUDIO |
| `contentRating` | Age rating shown in that country |
| `score` | Average star rating, 1 to 5. Null when the app has none |
| `ratingsCount` | Number of star ratings |
| `reviewsCount` | Number of written reviews as the page reports it |
| `histogram` | Number of ratings per star, keys 1 to 5 |
| `installs` | Install label as shown, for example 1,000,000+ |
| `minInstalls` | Lower bound of the install band |
| `exactInstalls` | A larger install number embedded in the page. Google does not show or document it |
| `price` | App price in the local currency, 0 for free |
| `currency` | Currency code of the price |
| `free` | True when the price is 0 |
| `inAppPriceRange` | In-app purchase price range as shown. Null when none is shown |
| `containsAds` | True when the page says the app contains ads |
| `releasedAt` | Release date (ISO 8601). Null when the page shows none |
| `updatedAt` | Last update (ISO 8601) |
| `version` | Current version. Null when it varies with the device |
| `minAndroidVersion` | Lowest Android version. Null when it varies with the device |
| `chartLabel` | Chart position badge when the page shows one, for example #1 top free music & audio |
| `summary` | One-line description |
| `description` | Full description as plain text |
| `recentChanges` | Release notes of the current version |
| `iconUrl` | Icon image link |
| `headerImageUrl` | Header image link |
| `screenshotUrls` | Screenshot image links |
| `videoUrl` | Promo video link |
| `privacyPolicyUrl` | Privacy policy link on the app page. Null when the link holds an email address or phone number |
| `searchTerm` | The keyword (search and rank rows) |
| `position` | Position in the search results, 1 is first. Null on a rank row when the app was not among the results shown |
| `resultsChecked` | Number of search results Google Play showed for this term (rank rows) |
| `reviewId` | ID of the review |
| `stars` | Stars of the review, 1 to 5 |
| `text` | Text of the review |
| `reviewedAt` | When the review was written or last changed (ISO 8601) |
| `thumbsUp` | Number of people who marked the review helpful |
| `appVersion` | App version the review was written for |
| `replyText` | The developer's answer, when there is one |
| `repliedAt` | When the developer answered (ISO 8601) |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/google-play-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~google-play-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"appIds":["com.spotify.music"],"searchTerms":["meditation"],"trackApps":["com.getsomeheadspace.android"],"countries":["US"],"language":"en","reviewsPerApp":5,"maxSearchResults":10,"maxResults":100}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/google-play-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--google-play-scraper`.

Input used above:

```json
{
  "appIds": [
    "com.spotify.music"
  ],
  "searchTerms": [
    "meditation"
  ],
  "trackApps": [
    "com.getsomeheadspace.android"
  ],
  "countries": [
    "US"
  ],
  "language": "en",
  "reviewsPerApp": 5,
  "maxSearchResults": 10,
  "maxResults": 100
}
```

## Limits

- Search shows about 30 apps at most, often 10 to 20, with no further pages.
- Countries without their own Google Play web store are rejected as invalid input.
- Some apps have no rating on the page for a country, even with many installs. score, ratingsCount and histogram are then null.
- updatedAt can be null for an app that was never updated. releasedAt can be null when the page shows no release date.
- Reviews are exported for the apps in App IDs, not for apps found by a search.
- A run with no rows because nothing matches (a search term without results, app IDs that do not exist) succeeds with 0 rows, no charge, and says why in the status message. A run with no rows for any other reason is marked Failed.
- A language Google Play does not have falls back to English.
- Install numbers are bands. exactInstalls is an undocumented number from the page and can change or disappear.
- Email addresses and phone numbers are removed from text fields by pattern, so some may remain. The developer contact block is not read (only the website link next to it).
- Version and minimum Android are null for apps that vary by device.
- Not covered: top charts, developer pages, similar apps, permissions and the data safety section.
- Google can change its pages at any time. The run then fails with a clear error.

## Use cases

- Track where your app ranks for your keywords in several countries, on a schedule.
- Compare competitor apps: rating, install band, price, update dates and star histogram in one table.
- Export one-star reviews of a competitor to find what its users miss.
- Feed app reviews to an LLM for topic and sentiment analysis without handling reviewer names.
- Find the apps that show up for a niche search term and pull their details.
