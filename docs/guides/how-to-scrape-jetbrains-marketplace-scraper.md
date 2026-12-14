---
title: "How to scrape JetBrains Marketplace plugins"
description: "Scrape JetBrains Marketplace plugins for IntelliJ IDEA and other IDEs: downloads, ratings, pricing, tags, versions and last update date, by ID or keyword."
actor: https://apify.com/lavidarossi.bv/jetbrains-marketplace-scraper
---

# How to scrape JetBrains Marketplace plugins

A JetBrains plugins scraper for IntelliJ plugin marketplace data. It reads the public JSON API of the JetBrains Marketplace (plugins.jetbrains.com) without a login or an API key. Give it search keywords to get one row per plugin found, with its position, downloads, rating, pricing model, tags and last update date. Give it plugin IDs or plugin links to get a details row per plugin: plain-text description, rating count and star histogram, latest version, compatible IDEs and build range, recent versions with their downloads, and source code, issue tracker and documentation links. Every row says how many days ago the plugin was last updated. Vendor names and contact details are not exported: only the vendor type and the verified badge.

Tool: [JetBrains Plugins Scraper: Marketplace Downloads & Ratings](https://apify.com/lavidarossi.bv/jetbrains-marketplace-scraper) on Apify. Price: $1.00 per 1,000 plugin rows; extras: plugin details $1.00 per 1,000. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Row type | Search keyword | Position | Plugin ID | Name | Downloads | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| details |  |  | 7724 | Docker | 34737941 | 3.53 |
| search | docker | 4 | 9525 | .env files | 34801120 | 4.8 |
| search | docker | 5 | 15548 | Docker Registry Explorer | 73223 | 4.04 |

## What each row contains

| Field | What it is |
| --- | --- |
| `type` | search (a search hit) or details (a plugin read in full) |
| `pluginId` | Numeric Marketplace ID |
| `xmlId` | Plugin ID from plugin.xml, as IDEs use it |
| `name` | Plugin name |
| `url` | Plugin page on plugins.jetbrains.com |
| `summary` | Short description the Marketplace shows in lists |
| `description` | Full description as plain text (details rows) |
| `downloads` | Total downloads |
| `rating` | Average stars, 2 decimals. Search rows: the value of the search API. Details rows: the average of the current star votes. Null without votes |
| `ratingCount` | Number of star votes (details rows) |
| `ratingHistogram` | Votes per star, keys 1 to 5 (details rows) |
| `pricingModel` | FREE, PAID or FREEMIUM |
| `tags` | Marketplace tags |
| `family` | intellij, fleet, ... (details rows) |
| `lastUpdateAt` | Release date of the newest version (ISO 8601) |
| `daysSinceUpdate` | Whole days between the last update and the time the row was read |
| `latestVersion` | Newest version on the stable channel (details rows) |
| `sinceBuild` | Oldest IDE build the newest version supports (details rows) |
| `untilBuild` | Newest IDE build the newest version supports. Null when the plugin sets no upper limit (details rows) |
| `compatibleProducts` | Product codes the newest version is compatible with, e.g. IDEA_PRO, PYCHARM_PRO (details rows) |
| `recentVersions` | Newest versions: version, releasedAt, downloads, sinceBuild, untilBuild, sizeBytes, changeNotes (details rows) |
| `hasSource` | True when the plugin lists a source code link (search rows: the flag of the search API) |
| `sourceCodeUrl` | Source code link (details rows) |
| `issueTrackerUrl` | Issue tracker link (details rows) |
| `docsUrl` | Documentation link (details rows) |
| `forumUrl` | Forum link (details rows) |
| `licenseUrl` | License link (details rows) |
| `iconUrl` | Icon image link |
| `screenshotUrls` | Screenshot links (details rows) |
| `vendorVerified` | The Marketplace verified badge of the vendor (also given to individual developers) |
| `vendorType` | Vendor type the Marketplace gives, e.g. Organization (details rows). Vendor names are not exported |
| `searchQuery` | Keyword that found the plugin. Null for plugin IDs |
| `searchRank` | Position in the search results, 1 is first |
| `searchTotal` | Plugins the Marketplace counts for the keyword and pricing filter |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/jetbrains-marketplace-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~jetbrains-marketplace-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchQueries":["docker"],"pluginIds":["7724"],"maxResultsPerQuery":10,"versionsPerPlugin":5,"maxResults":20}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/jetbrains-marketplace-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--jetbrains-marketplace-scraper`.

Input used above:

```json
{
  "searchQueries": [
    "docker"
  ],
  "pluginIds": [
    "7724"
  ],
  "maxResultsPerQuery": 10,
  "versionsPerPlugin": 5,
  "maxResults": 20
}
```

## Limits

- Requests are limited to 60 per minute, 3 at a time. A search page of up to 20 plugins is one request; a details row takes three (details, versions, votes).
- Version history covers the stable channel only, newest 50 versions at most.
- With Details for search results on, each plugin is saved once. A plugin also given by ID is saved as an ID row without a keyword; a plugin found by two keywords keeps the keyword whose search page was read first.
- The search rating comes from the search API and can differ from the average of the votes in a details row, which is computed from the vote counts at the time of the run.
- Plugin IDs must be numeric or a plugins.jetbrains.com/plugin/<id>-<name> link; XML IDs (com.example.plugin) are not accepted.
- Not covered: reviews and their texts, sales or revenue figures, plugin downloads (the files), unlisted plugins and channels other than stable.
- JetBrains can change or limit this API at any time. Requests that get an unexpected answer then fail with a clear error in the log and in RUN_SUMMARY, and a run without rows ends as Failed.

## Use cases

- Size a niche before you build a plugin: how many plugins exist for a keyword, their downloads, ratings and pricing.
- Track competitor plugins on a schedule: downloads, rating, latest version and days since the last update.
- Find paid and freemium plugins with high downloads as partners, acquisition targets or sales leads for a developer tool.
- Spot abandoned plugins: sort a keyword by downloads and look at days since the last update and the until build.
