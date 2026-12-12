---
title: "How to scrape job listings from Greenhouse, Lever and Ashby"
description: "Jobs scraper for Greenhouse, Lever and Ashby: export open job listings from company job boards with location, team and pay when the API returns it. Useful for hiring signals and job boards."
actor: https://apify.com/lavidarossi.bv/ats-jobs-scraper
---

# How to scrape job listings from Greenhouse, Lever and Ashby

A jobs scraper for Greenhouse, Lever and Ashby job listings. A job board scraper for the companies you name. Give it Greenhouse, Lever or Ashby board links, or company board names, and get one row per open job with title, location, team and pay when the API returns it. It reads the public job board APIs of these three systems without a login or API key.

Tool: [Jobs Scraper: Greenhouse, Lever & Ashby Job Listings](https://apify.com/lavidarossi.bv/ats-jobs-scraper) on Apify. Price: $2.00 per 1,000 job rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `source` | `company` | `jobId` | `title` | `url` | `location` |
| --- | --- | --- | --- | --- | --- |
| greenhouse | stripe | 8138044 | Account Executive, AI Sales | https://stripe.com/jobs/search?gh_jid=8138044 | San Francisco, CA |
| greenhouse | stripe | 8332467 | Account Executive, AI Sales | https://stripe.com/jobs/search?gh_jid=8332467 | San Francisco, CA |

## What each row contains

| Field | What it is |
| --- | --- |
| `source` | greenhouse, lever or ashby |
| `company` | Board name from your input |
| `jobId` | ID of the posting |
| `title` | Job title |
| `url` | Posting page |
| `location` | Location as posted; several are joined with "; " |
| `team` | Team or department |
| `employmentType` | Employment type as posted. Null for Greenhouse |
| `remote` | Ashby and Lever: their remote or workplace setting. Greenhouse: true when the location says remote, else null |
| `payMin` | Lower pay bound when the data has one |
| `payMax` | Upper pay bound when shown |
| `payCurrency` | Pay currency |
| `payPeriod` | For example year or month. Null for Greenhouse, which gives none |
| `postedAt` | Publication date |
| `updatedAt` | Last update (Greenhouse only) |
| `description` | Description as plain text |
| `isNew` | True on rows of an only-new run, null when not tracked |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/ats-jobs-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~ats-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"boards": ["https://boards.greenhouse.io/stripe", "https://jobs.lever.co/palantir", "https://jobs.ashbyhq.com/ramp"], "maxResults": 10, "proxyConfiguration": {"useApifyProxy": false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/ats-jobs-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--ats-jobs-scraper`.

Input used above:

```json
{
  "boards": [
    "https://boards.greenhouse.io/stripe",
    "https://jobs.lever.co/palantir",
    "https://jobs.ashbyhq.com/ramp"
  ],
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- Only Greenhouse, Lever and Ashby boards. Career pages built on other systems are not read.
- Pay is filled only when the posting data includes it. Many boards give none.
- Greenhouse gives no employment type or pay period, and Lever and Ashby give no update date here.
- Only-new state is kept per board and filter set, up to 50,000 job IDs each, in the ats-jobs-seen key-value store of your account. Do not run two such runs at the same time.
- Requests are limited to 60 per minute, so 2,000 boards take at least 33 minutes. Raise the run timeout for large lists.
- A run that ends because a request kept failing is marked Failed; rows saved before stay.

## Use cases

- Watch hiring at target companies.
- Feed a job board with openings from chosen employers.
- Track which teams a competitor is growing.
