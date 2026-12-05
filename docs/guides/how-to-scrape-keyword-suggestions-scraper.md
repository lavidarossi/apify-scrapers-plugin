---
title: "How to scrape Google, YouTube, Bing and Amazon autocomplete"
description: "Export autocomplete keyword ideas from Google, YouTube, Bing, Amazon and DuckDuckGo per country: A-Z and question expansion, position, word count."
actor: https://apify.com/lavidarossi.bv/keyword-suggestions-scraper
---

# How to scrape Google, YouTube, Bing and Amazon autocomplete

This Actor reads the public autocomplete of Google, YouTube, Bing, Amazon and DuckDuckGo, the same suggestions you see while typing in the search box. Give it seed keywords such as running shoes, pick the engines and a country, and it returns one row per suggestion with its position. Turn on A-Z or question expansion to get hundreds of long-tail ideas per seed. It does not log in and needs no API key.

Tool: [Keyword Suggestions Scraper: Google Autocomplete, YouTube, Bing](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) on Apify. Price: $0.80 per 1,000 suggestion rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Seed keyword | Engine | Suggestion | Position | Words | Query sent |
| --- | --- | --- | --- | --- | --- |
| running shoes | google | running shoes for women | 2 | 4 | running shoes |
| running shoes | youtube | running shoes review | 6 | 3 | running shoes |
| running shoes | amazon | brooks mens running shoes | 1 | 4 | running shoes |

## What each row contains

| Field | What it is |
| --- | --- |
| `keyword` | The seed keyword from the input |
| `query` | What was typed into the engine (seed, seed + letter, or question word + seed) |
| `source` | google, youtube, bing, amazon or duckduckgo |
| `country` | Country code used |
| `language` | Language code used |
| `suggestion` | The autocomplete suggestion |
| `position` | Position in the engine's list for that query (1 = first) |
| `wordCount` | Number of words in the suggestion |
| `scrapedAt` | ISO time of the request |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~keyword-suggestions-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"keywords":["running shoes"],"sources":["google","youtube"],"country":"US","language":"en","expand":"none","proxyConfiguration":{"useApifyProxy":true},"maxResults":10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/keyword-suggestions-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--keyword-suggestions-scraper`.

Input used above:

```json
{
  "keywords": [
    "running shoes"
  ],
  "sources": [
    "google",
    "youtube"
  ],
  "country": "US",
  "language": "en",
  "expand": "none",
  "proxyConfiguration": {
    "useApifyProxy": true
  },
  "maxResults": 10
}
```

## Limits

- Engines return about 8 to 10 suggestions per query; duplicates across expansion queries are removed per seed and engine.
- The engines can change their autocomplete at any time. The run then fails with a clear error and we fix it.
- Amazon suggestions only for the countries listed in the Country field.

## Use cases

- Build a long-tail keyword list for a blog or a shop category before writing.
- Find what people search on YouTube around a topic for video titles.
- See which product words Amazon suggests for a niche before listing a product.
- Compare what Google suggests in two countries for the same seed.
- Feed a keyword volume tool with seed ideas.
