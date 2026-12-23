---
title: "How to monitor podcasts and get their new episodes"
description: "Search Apple Podcasts by keyword and country, see which shows are still active and get new podcast episodes with audio links from their RSS feeds."
actor: https://apify.com/lavidarossi.bv/podcast-directory-scraper
---

# How to monitor podcasts and get their new episodes

This podcast monitor finds shows and tells you what is new. Search the Apple Podcasts directory by keyword and country, or give show IDs, show links or RSS feed URLs. You get one row per show (genre, episode count, latest episode, average days between episodes, and whether it is active, late or inactive) and one row per episode (title, date, duration, audio link). Put it on a schedule with Only new episodes on and each run saves only the episodes that came out since the last one. Use it for guest pitching lists, podcast ad research or as the source of a transcript pipeline. It reads Apple's public search and each show's own RSS feed, without a login. Names and e-mail addresses of publishers and hosts are not saved.

Tool: [Podcast Monitor & Podcast Finder: Apple Podcasts, RSS Feeds](https://apify.com/lavidarossi.bv/podcast-directory-scraper) on Apify. Price: $0.50 per 1,000 rows; extras: show details $1.00 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Find true crime podcasts with recent episodes](https://apify.com/lavidarossi.bv/podcast-directory-scraper/examples/true-crime-podcasts): Searches Apple Podcasts for true crime shows in the US and returns genre, number of episodes, feed link, how often they publish and the three newest episodes per show. Useful for guest and sponsor research.
- [Get new episodes of a podcast automatically](https://apify.com/lavidarossi.bv/podcast-directory-scraper/examples/new-podcast-episodes): Follows a podcast and returns only the episodes you have not seen before, with title, date, length and audio link. The example follows The Daily. Add a schedule and you have a podcast monitor.
- [Find business podcasts to be a guest on](https://apify.com/lavidarossi.bv/podcast-directory-scraper/examples/business-podcasts-for-guests): Searches Apple Podcasts for shows about startup founders in the Business genre and returns how often they publish, the date of the latest episode and the show link, so you can skip shows that stopped.
- [Turn a podcast RSS feed into a table](https://apify.com/lavidarossi.bv/podcast-directory-scraper/examples/podcast-rss-feed-to-table): Paste a podcast RSS link and get every episode as a row with title, date, length, season, episode number and audio link. The example reads the feed of Planet Money.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Row type | Country | Title | Show | Genre | Episodes | Latest episode |
| --- | --- | --- | --- | --- | --- | --- |
| show | US | Crime Junkie |  | True Crime | 539 | 2026-12-07T08:00:00.000Z |
| episode | US | MISSING: Rosa “Rosita” Camacho | Crime Junkie |  |  |  |
| episode | US | S10 E6: Sebastién | Someone Knows Something |  |  |  |

## What each row contains

| Field | What it is |
| --- | --- |
| `type` | show or episode |
| `showId` | Apple Podcasts show ID. Null for a feed that Apple does not list |
| `country` | Apple Podcasts country the row was read with. Null for a feed without an Apple match |
| `title` | Show title on show rows, episode title on episode rows |
| `showTitle` | Title of the show (episode rows) |
| `appleUrl` | Link to the show or episode on Apple Podcasts |
| `feedUrl` | The show's RSS feed URL |
| `genre` | Primary Apple genre, or the first category of the feed |
| `genres` | All genres, without the generic "Podcasts" |
| `episodeCount` | Episodes Apple lists for the show, or items in the feed |
| `latestEpisodeAt` | Date of the newest episode (ISO 8601). Can be a future date when a publisher schedules or misdates an episode |
| `firstEpisodeAt` | Date of the oldest episode in the feed (ISO 8601, RSS feed only) |
| `avgDaysBetweenEpisodes` | Average gap between the episodes read, in days |
| `daysSinceLastEpisode` | Whole days since the newest episode that is not in the future |
| `activityStatus` | active, late or inactive; see the README for the rule |
| `cadenceEpisodes` | Number of episode dates the cadence fields were computed from |
| `explicit` | True when Apple or the feed marks the show or episode explicit |
| `contentRating` | Apple's content advisory rating (Clean or Explicit) |
| `artworkUrl` | Show artwork link (600 x 600 from Apple, or the feed image) |
| `searchTerm` | Keyword that found the show (show rows from a search) |
| `position` | Position in Apple's search results for that keyword and country, 1 is first |
| `episodeSource` | apple or feed: where the episodes and cadence of this show come from |
| `language` | Language code from the RSS feed |
| `showType` | episodic or serial, from the RSS feed |
| `isComplete` | True when the feed says no more episodes will come, false when it does not; empty when the feed was not read |
| `feedTruncated` | True when the feed was larger than 25 MB and only the first part was read |
| `feedNote` | Why the RSS feed of an Apple show was not used (for example: robots.txt disallows it) |
| `episodeId` | Apple Podcasts episode ID |
| `guid` | Episode GUID from the publisher's feed |
| `publishedAt` | Episode release date (ISO 8601) |
| `durationSeconds` | Episode length in seconds |
| `audioUrl` | Link to the episode's audio or video file |
| `audioType` | File extension from Apple (mp3, m4a) or MIME type from the feed |
| `audioBytes` | File size in bytes as the feed states it (RSS feed only) |
| `season` | Season number (RSS feed only) |
| `episodeNumber` | Episode number (RSS feed only) |
| `episodeType` | full, trailer or bonus (RSS feed only) |
| `closedCaptioning` | True when Apple lists captions for the episode |
| `description` | Episode description as plain text (only with Include episode descriptions) |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/podcast-directory-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~podcast-directory-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchTerms":["true crime"],"countries":["US"],"maxShowsPerSearch":5,"episodesPerShow":3,"maxResults":50}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/podcast-directory-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--podcast-directory-scraper`.

Input used above:

```json
{
  "searchTerms": [
    "true crime"
  ],
  "countries": [
    "US"
  ],
  "maxShowsPerSearch": 5,
  "episodesPerShow": 3,
  "maxResults": 50
}
```

## Limits

- Apple's search returns at most 200 shows per keyword and country, and Apple's lookup at most 200 newest episodes per show. For older episodes turn on RSS feeds.
- Apple asks for about 20 Search API calls per minute, so the Actor sends at most 20 Apple requests per minute. One search is one request; up to 20 shows share one lookup request (10 with RSS feeds on, fewer when you ask for more than 50 episodes per show). Large runs take minutes, not seconds.
- Cadence fields use the episode dates that were read: up to 50 newest episodes from Apple plus the show's release date, or the whole feed. A daily show therefore gets its average from the last 50 or so days on Apple.
- Activity rule: active when the newest past episode is at most 30 days old or at most 1.5 times the average gap; inactive after 180 days; late in between.
- RSS feeds are read only when their host's robots.txt allows it, only from public internet addresses, with at most 5 redirects, up to 25 MB and at most 90 seconds per feed. Two feeds are read at a time.
- Episode descriptions are cut at 5,000 characters.
- Show IDs that Apple does not list in a country give no row and no charge. Country codes that are not an Apple storefront are rejected as invalid input.
- Spotify, YouTube and other directories are not read. Not covered: ratings and reviews, charts, transcripts, listener numbers.
- Episodes of a feed you give by URL have no Apple episode ID or link: the Apple match is made by show, not by episode.
- Apple can change or limit these endpoints at any time. The run then fails with a clear error.

## Use cases

- Build a list of active shows in a niche and country, for guest pitching or podcast ad sales.
- Check which shows in your genre still publish, and how often.
- Get an alert dataset of new episodes from a list of shows, on a schedule.
- Export the full episode history of a show from its RSS feed for research or for a transcript pipeline.
- Compare podcast directories across countries: which shows rank for the same keyword in the US, UK and Germany.
