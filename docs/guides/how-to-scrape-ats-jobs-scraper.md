---
title: "How to scrape company jobs from Greenhouse, Lever and Ashby"
description: "Get all open jobs of the companies you pick from Greenhouse, Lever and Ashby in one table, with pay range, location and team. Only new jobs on a schedule."
actor: https://apify.com/lavidarossi.bv/ats-jobs-scraper
---

# How to scrape company jobs from Greenhouse, Lever and Ashby

This ATS scraper reads the job boards of the companies you name. Give it Greenhouse, Lever or Ashby board links, or just the company's board name, and get one row per open job with the title, team, location, employment type, posting date, description, and the pay range when the posting has one. Turn on Only new jobs and a scheduled run saves only jobs it has not returned before, which makes it a hiring tracker for target accounts or competitors. It uses the public job board APIs of the three systems, without a login or an API key. E-mail addresses and phone numbers are removed from the job text.

Tool: [ATS Scraper: Greenhouse, Lever & Ashby Jobs by Company](https://apify.com/lavidarossi.bv/ats-jobs-scraper) on Apify. Price: $0.35 per 1,000 job rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Get open jobs at Stripe, Palantir and Ramp](https://apify.com/lavidarossi.bv/ats-jobs-scraper/examples/fintech-jobs-greenhouse-lever-ashby): Reads the public job boards of Stripe (Greenhouse), Palantir (Lever) and Ramp (Ashby) and returns open jobs with title, team, location, pay when published and a link to apply.
- [See open jobs at OpenAI and Anthropic](https://apify.com/lavidarossi.bv/ats-jobs-scraper/examples/openai-anthropic-open-jobs): Reads the public job boards of OpenAI (Ashby) and Anthropic (Greenhouse) and returns open jobs with team, location, pay range when published and the date they were posted.
- [Find remote engineering jobs on company job boards](https://apify.com/lavidarossi.bv/ats-jobs-scraper/examples/remote-engineering-jobs): Filters the job boards of GitLab, Stripe and Ramp on the word engineer in the title and remote in the location. You get jobs straight from the source, with the link to apply.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| System | Board | Job ID | Title | Job link | Location | Team |
| --- | --- | --- | --- | --- | --- | --- |
| ashby | ramp | a6f959cb-1076-40d5-bfd1-7293cc77826b | Paid Growth Lead, International | https://jobs.ashbyhq.com/ramp/a6f959cb-1076-40d5-bfd1-7293cc77826b | London, UK | Growth Marketing |
| ashby | ramp | 085e48b9-793b-4d35-840f-bd3f36640648 | Organic Growth Lead, International | https://jobs.ashbyhq.com/ramp/085e48b9-793b-4d35-840f-bd3f36640648 | London, UK | Growth Marketing |
| ashby | ramp | e963a548-bf8f-4788-8a5f-25f25926def1 | Field and Events Marketing Manager, UK | https://jobs.ashbyhq.com/ramp/e963a548-bf8f-4788-8a5f-25f25926def1 | London, UK | Marketing |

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
  -d '{"boards":["https://boards.greenhouse.io/stripe","https://jobs.lever.co/palantir","https://jobs.ashbyhq.com/ramp"],"maxResults":10}'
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
  "maxResults": 10
}
```

## Limits

- Only Greenhouse, Lever and Ashby boards. Career pages built on other systems are not read.
- Pay is filled only when the posting data includes it. Many boards give none.
- Greenhouse gives no employment type or pay period, and Lever and Ashby give no update date here.
- Only-new state is kept per board and filter set, up to 50,000 job IDs each, in the ats-jobs-seen key-value store of your account. Do not run two such runs at the same time.
- Requests are limited to 60 per minute, so 2,000 boards take at least 33 minutes. Raise the run timeout for large lists.
- When a request keeps failing, RUN_SUMMARY names it and the rows saved before stay. The run ends as Failed only when nothing was saved.

## Use cases

- Watch hiring at target companies.
- Feed a job board with openings from chosen employers.
- Track which teams a competitor is growing.
