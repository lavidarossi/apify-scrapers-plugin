---
title: "How to scrape government tenders from UK Find a Tender and EU TED"
description: "Government tenders and public procurement scraper for UK Contracts Finder and EU TED: buyer, CPV, value and deadline. Filter by keyword, CPV, country and value; get only new tenders and RFPs."
actor: https://apify.com/lavidarossi.bv/government-tenders-scraper
---

# How to scrape government tenders from UK Find a Tender and EU TED

A government tenders scraper for public procurement notices and RFPs from the UK and the EU. Government tenders scraper for public procurement leads. It reads the two official open feeds: UK Contracts Finder (the OCDS search API) and the EU's Tenders Electronic Daily (TED Search API v3), and saves one row per notice with the same columns for both: title, buyer organisation, buyer country, CPV codes, estimated value and currency, tender deadline, procedure, contract type and the link to the official notice. Choose open tenders, contract awards or planned procurements, filter by keyword, CPV code, buyer country, minimum value and open deadline, and on a schedule keep only notices not saved by an earlier run. No login, no API key, no browser.

Tool: [Government Tenders Scraper: Public Procurement UK & EU TED](https://apify.com/lavidarossi.bv/government-tenders-scraper) on Apify. Price: $1.50 per 1,000 tender notice rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `source` | `noticeId` | `noticeType` | `noticeTypeDetail` | `title` | `buyerName` |
| --- | --- | --- | --- | --- | --- |
| eu-ted | 860744-2026 | tender | cn-standard | Italy - Accident and health insurance services - GARA EUROPE... | Provincia di Alessandria |
| eu-ted | 860741-2026 | tender | cn-standard | France - Insurance consultancy services - Marché d'assurance... | Société Aéroportuaire Guadeloupe Pôle Caraibes (SAGPC) |

## What each row contains

| Field | What it is |
| --- | --- |
| `source` | uk-contracts-finder or eu-ted |
| `noticeId` | UK: the OCDS ocid of the procurement. EU: the TED publication number (such as 857148-2026) |
| `noticeType` | tender, award or planning |
| `noticeTypeDetail` | As the source names it. UK: the OCDS release tag (such as tender, tenderUpdate, awardUpdate). EU: the TED notice type (such as cn-standard, can-standard, pin-only) |
| `title` | Notice title. EU: TED's English title, which starts with the country and the main CPV name, else the first language given |
| `buyerName` | Buying organisation; several buyers are joined with "; " |
| `buyerCountry` | Buyer country, ISO 3166 alpha-3 (GBR for Contracts Finder) |
| `cpvCodes` | 8-digit CPV codes of the notice, main code first, without repeats |
| `mainCpvDescription` | English name of the main CPV code (UK only; null for TED) |
| `contractType` | goods, services or works (TED's supplies is saved as goods) |
| `procedureType` | UK: the procedure as published (such as Open procedure (below threshold)). EU: the TED code (such as open, restricted, neg-wo-call) |
| `valueAmount` | Estimated value. UK: the notice value as published (valueMin holds the lower figure when the notice gives one). EU: the procedure value, else the sum of the lot values when they share one currency. Null when missing or 0 |
| `valueMin` | Lower bound when the UK notice gives a range; null otherwise and for TED |
| `currency` | Currency of the values, such as GBP or EUR |
| `publishedAt` | UK: publication time (ISO 8601, UTC). EU: publication date (YYYY-MM-DD) |
| `deadline` | Tender deadline. UK: date and time with offset as published. EU: the earliest lot deadline date (YYYY-MM-DD). Null when the notice gives none |
| `contractStart` | Planned contract start (UK only) |
| `contractEnd` | Planned contract end (UK only) |
| `placesOfPerformance` | UK: delivery regions, countries and postcode districts as published. EU: NUTS and country codes. Without repeats |
| `suitableForSme` | UK: the buyer marked the contract suitable for small and medium businesses. Null for TED |
| `awardedSuppliers` | Award notices: winning organisations whose name carries a company or public-body form (Ltd, GmbH, SA, Council and similar) or a UK company number. Empty on other notices |
| `otherSuppliersCount` | Award notices: winners left out of awardedSuppliers because their name could be a person or sole trader |
| `awardedValue` | UK award notices: sum of the award values in the notice currency. Null otherwise |
| `description` | Notice description as plain text, e-mail addresses and phone numbers removed. Null when off or missing |
| `url` | Official notice page on Contracts Finder or TED |
| `isNew` | True on rows of an only-new run, null when not tracked |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/government-tenders-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~government-tenders-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"source": "both", "noticeType": "tender", "keywords": ["software"], "cpvCodes": ["72000000", "48000000"], "countries": ["DE", "NL", "GB"], "publishedWithinDays": 7, "publishedSince": "2026-12-01", "minValue": 0, "openOnly": false, "onlyNew": false, "includeDescription": true, "maxResultsPerSource": 10, "maxResults": 20}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/government-tenders-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--government-tenders-scraper`.

Input used above:

```json
{
  "source": "both",
  "noticeType": "tender",
  "keywords": [
    "software"
  ],
  "cpvCodes": [
    "72000000",
    "48000000"
  ],
  "countries": [
    "DE",
    "NL",
    "GB"
  ],
  "publishedWithinDays": 7,
  "publishedSince": "2026-12-01",
  "minValue": 0,
  "openOnly": false,
  "onlyNew": false,
  "includeDescription": true,
  "maxResultsPerSource": 10,
  "maxResults": 20
}
```

## Limits

- Contracts Finder covers England and UK-wide bodies. Find a Tender (UK notices above the thresholds) and the Scottish, Welsh and Northern Irish portals are not read. Some above-threshold notices are also published on Contracts Finder and then appear in the UK rows.
- Values are not converted between currencies. Minimum estimated value compares the amount in each notice's own currency.
- TED gives the deadline as a date without time and has no contract dates or SME flag among the fields this Actor reads; those columns are null for EU rows. The main CPV name is only filled for UK rows.
- TED's English titles are machine-made by TED from the country, the CPV name and the original title, which stays in its own language. Descriptions are in the notice's language.
- Award winners whose name has no company or public-body form are left out and counted in otherSuppliersCount, because such a name can be a person or sole trader. Short forms that are also surnames (SA, SE, AS, AD, OU, LP) only count as the last word in capitals after a mixed-case name, so an all-capitals name such as ACME SA is counted, not saved.
- UK keyword, CPV and country filters are applied after download, so a long date range with narrow filters reads many pages: up to 100 notices per request, 2 to 4 seconds each. The UK scan stops after 300 pages (about 30,000 notices) per run with a warning in the log.
- Published since goes back at most 366 days. Maximum results is 1,000 by default.

## Use cases

- Get a daily list of new public tenders in your CPV codes across the UK and the EU.
- Find open tenders above a value in the countries you serve, with their deadlines.
- Study contract awards: which organisations win which public contracts, and for how much (UK values).
- Feed a bid pipeline, CRM or alert channel with tender notices and their official links.
- See planned procurements early, before the tender opens (UK future opportunities, EU prior information notices).
