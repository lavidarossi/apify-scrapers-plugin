---
title: "How to export Google autosuggest keywords in bulk"
description: "Get Google autosuggest keywords in bulk, plus YouTube, Amazon, Bing and DuckDuckGo suggestions, per country and language. A-Z and question expansion."
actor: https://apify.com/lavidarossi.bv/keyword-suggestions-scraper
---

# How to export Google autosuggest keywords in bulk

This Google autosuggest scraper collects the terms people see while they type in a search box. Give it seed keywords such as running shoes, pick the engines (Google, YouTube, Amazon, Bing, DuckDuckGo) and a country and language, and get one row per suggestion with its position. Turn on A-Z expansion (seed + a, seed + b) or question expansion (how, what, why, best, vs) to get hundreds of long-tail keyword ideas per seed. Autosuggest shows what people search for, not how often: there is no search volume in the data. No login, no API key.

Tool: [Google Autosuggest Scraper: YouTube, Amazon & Bing Keywords](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper) on Apify. Price: $0.80 per 1,000 suggestion rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Get Google and YouTube suggestions for a keyword](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper/examples/running-shoes-keywords): Collects the search suggestions that Google and YouTube show in the US when someone types running shoes. Good for content ideas, product names and keyword lists.
- [Get Amazon search suggestions for a product](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper/examples/amazon-search-suggestions): Collects what Amazon suggests in the US when shoppers type water bottle plus every letter of the alphabet. Useful for listing titles and backend keywords.
- [Find questions people type in Google about a topic](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper/examples/questions-people-type-in-google): Asks Google for your topic with question words in front, such as what, how, why and can, and returns the questions it suggests. The example uses solar panels.
- [Find YouTube video ideas from search suggestions](https://apify.com/lavidarossi.bv/keyword-suggestions-scraper/examples/youtube-keyword-ideas): Collects what YouTube suggests when people type home workout plus every letter of the alphabet. Each phrase is a video topic that viewers already search for.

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
