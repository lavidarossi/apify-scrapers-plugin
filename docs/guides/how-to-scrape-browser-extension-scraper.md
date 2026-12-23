---
title: "How to scrape Firefox addons, Chrome extensions and Edge add-ons"
description: "Export users, ratings, versions and permissions of Firefox addons, Chrome extensions and Edge add-ons. Search Mozilla Add-ons by keyword and track changes."
actor: https://apify.com/lavidarossi.bv/browser-extension-scraper
---

# How to scrape Firefox addons, Chrome extensions and Edge add-ons

Get Firefox addons, Chrome extensions and Microsoft Edge add-ons as rows with the same columns: users, rating and rating count, version, last update date, category, manifest version, permissions and host permissions, store badges, and website and privacy policy links. Search Firefox addons by keyword through the official Mozilla Add-ons API (addons.mozilla.org), and look up Chrome Web Store and Edge extensions by ID or store link. Use it to size a niche, to follow competitor extensions, or to list the permissions of the extensions your company allows. With Track changes on, a run saves only extensions that are new or changed since the run before, with a list of what changed. No account and no API key.

Tool: [Firefox Addons & Chrome Extension Scraper: Users, Permissions](https://apify.com/lavidarossi.bv/browser-extension-scraper) on Apify. Price: $0.80 per 1,000 extension rows; extras: extension by ID or link $0.40, change detected $0.50 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Compare dark mode extensions on Chrome, Firefox and Edge](https://apify.com/lavidarossi.bv/browser-extension-scraper/examples/dark-mode-extensions): Puts Dark Reader on Chrome, Firefox and Edge next to the top Firefox add-ons for dark mode, with users, rating, version, last update and permissions in one table.
- [Check which permissions a Chrome extension asks for](https://apify.com/lavidarossi.bv/browser-extension-scraper/examples/chrome-extension-permissions): Reads the permissions, host permissions and version of Chrome extensions from their store pages, so you can review them before you allow them at work. The example checks Dark Reader and Google Translate.
- [Rank Firefox ad blockers by number of users](https://apify.com/lavidarossi.bv/browser-extension-scraper/examples/firefox-ad-blockers-by-users): Searches Firefox Add-ons for ad blocker and sorts the results by daily users, with rating, weekly downloads, version and last update. Change the words to rank any other kind of add-on.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Store | Name | Users | Rating | Ratings | Version | Last update |
| --- | --- | --- | --- | --- | --- | --- |
| chrome | Dark Reader | 7000000 | 4.28 | 13325 | 4.9.135 | 2026-11-06T11:24:40.000Z |
| firefox | Dark Mode | 51850 | 3.18 | 226 | 2.3.0 | 2020-07-17T18:15:11Z |
| edge | Dark Reader | 2611725 | 4.6 | 1389 | 4.9.135 | 2026-11-06T01:05:35.072Z |

## What each row contains

| Field | What it is |
| --- | --- |
| `store` | chrome, firefox or edge |
| `extensionId` | Chrome or Edge: the 32-letter extension ID. Firefox: the numeric add-on ID (the GUID is not exported, as some GUIDs are e-mail addresses) |
| `slug` | Name part of the store link (Chrome and Firefox); null for Edge |
| `name` | Extension name |
| `url` | Store page of the extension |
| `summary` | Short description shown under the name |
| `description` | Full description as plain text |
| `categories` | Categories as the store names them: Chrome a slug such as productivity/tools, Firefox slugs such as appearance, Edge a name such as Accessibility |
| `users` | Chrome: users as the store reports them (rounded by Google, for example 7000000). Firefox: average daily users. Edge: active installs |
| `weeklyDownloads` | Firefox only: downloads in the last 7 days; null for Chrome and Edge |
| `rating` | Average rating out of 5; null when there are no ratings |
| `ratingCount` | Number of ratings |
| `version` | Current version |
| `lastUpdated` | When the current version was published (ISO 8601) |
| `createdAt` | Firefox only: when the add-on was first listed (ISO 8601); null for Chrome and Edge |
| `featured` | Chrome Featured badge, Edge Featured badge, or Firefox Recommended or By Firefox |
| `badges` | Store badges: Chrome featured and established-publisher, Edge featured, Firefox promoted groups such as recommended |
| `trader` | Chrome only: true when the developer declared itself a trader under EU law, false when not; null for Firefox and Edge |
| `publisherName` | Chrome only: the trader's company name when it has a legal form such as Ltd, Inc or GmbH; otherwise null |
| `website` | Website link of the extension |
| `supportUrl` | Support link (Chrome and Firefox) |
| `privacyPolicyUrl` | Privacy policy link (Chrome and Edge); Firefox shows the policy on its own page, see hasPrivacyPolicy |
| `hasPrivacyPolicy` | True when the listing has a privacy policy |
| `iconUrl` | Extension icon |
| `manifestVersion` | Manifest version 2 or 3 (Chrome and Edge from the manifest; Edge from its MV2 flag when the manifest lacks it); null for Firefox |
| `permissions` | API permissions the extension asks for at install (Firefox includes host patterns here, as the store lists them) |
| `hostPermissions` | Site access patterns such as <all_urls> or *://*/* |
| `optionalPermissions` | Permissions the extension can ask for later |
| `minBrowserVersion` | Lowest Chrome, Firefox or Edge (Chromium) version the extension supports |
| `sizeBytes` | Package size: Chrome from the size shown (for example 839KiB, so rounded), Firefox exact; null for Edge |
| `languages` | Locale codes the listing supports (Chrome and Edge); empty for Firefox |
| `keywords` | Firefox tags or Edge search keywords; empty for Chrome |
| `license` | Firefox only: license of the current version, for example MIT License |
| `foundVia` | id (an ID, slug or link from the input) or search |
| `searchQuery` | Firefox keyword the add-on was found with |
| `searchRank` | Position in the Firefox search results (1 = first) |
| `changeType` | With Track changes on: first-seen, changed or unchanged; otherwise null |
| `changes` | With Track changes on: each changed field with its value before and after (first-seen: every tracked field with before null); otherwise null |
| `scrapedAt` | When the store was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/browser-extension-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~browser-extension-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"chromeExtensions":["https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh"],"firefoxAddons":["darkreader"],"edgeExtensions":["ifoakfbpdcdoeenechcleahebpibofpc"],"firefoxSearch":["dark mode"],"maxSearchResults":5,"maxResults":10,"proxyConfiguration":{"useApifyProxy":false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/browser-extension-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--browser-extension-scraper`.

Input used above:

```json
{
  "chromeExtensions": [
    "https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh"
  ],
  "firefoxAddons": [
    "darkreader"
  ],
  "edgeExtensions": [
    "ifoakfbpdcdoeenechcleahebpibofpc"
  ],
  "firefoxSearch": [
    "dark mode"
  ],
  "maxSearchResults": 5,
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- Chrome Web Store: by ID or link only. Its search pages are disallowed in robots.txt, so there is no Chrome keyword search. Firefox search finds add-ons by keyword; Edge is by ID only.
- The same extension has different IDs on Chrome and Edge, and Firefox uses its own slugs and GUIDs. Rows of different stores are not matched to each other.
- Users mean different things per store: Chrome reports rounded user counts (for example 7000000 or 2000000), Firefox average daily users, Edge active installs. Compare them within a store.
- Chrome values come from the data the detail page embeds. Featured, Established publisher and trader are read from the page text in English. If Google changes the page, the run fails with a parse error instead of saving empty rows.
- Firefox search reads extensions only (no themes), at most 1,000 per keyword.
- Edge answers in the market of the reading address: by default the Apify server's own address (United States in our platform test), with Apify Proxy on a US address.
- Track changes keeps one record per extension and store in your Apify account (key-value store browser-extension-seen), so tasks that read the same extension share it. User counts change often on Firefox and Edge, so busy extensions change almost every run.
- Reviews (texts, reviewer names) are not exported.

## Use cases

- Size a niche: Firefox search for a keyword, then the same extensions on Chrome and Edge by ID, with users and ratings side by side.
- Watch competitor extensions on a schedule for a new version, a jump in users, a rating drop or a lost Featured badge.
- Security and IT review: list the permissions and host permissions of the extensions your company allows, and get told when an update adds new ones.
- Track your own extension across the three stores in one table.
