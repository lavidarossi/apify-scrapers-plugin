---
title: "How to scrape Google Flights prices"
description: "Google Flights scraper and airfare tracker: export Google Flights results for a route and date with airline, times, duration, stops and price. Run it on a schedule to track flight prices."
actor: https://apify.com/lavidarossi.bv/google-flights-scraper
---

# How to scrape Google Flights prices

A Google Flights scraper and airfare tracker for flight prices by route and date. A Google Flights scraper for fare tracking. Give it an origin, a destination and a date and get one row per flight option with airline, flight numbers, times, duration, stops and price. It reads the public Google Flights results page without a login or an API key.

Tool: [Flight Price Tracker & Airfare Tracker: Google Flights Scraper](https://apify.com/lavidarossi.bv/google-flights-scraper) on Apify. Price: $0.60 per 1,000 flight rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `position` | `origin` | `destination` | `departureDate` | `returnDate` | `departureTime` |
| --- | --- | --- | --- | --- | --- |
| 1 | JFK | LAX | 2027-01-09 |  | 07:00 |
| 2 | JFK | LAX | 2027-01-09 |  | 09:00 |

## What each row contains

| Field | What it is |
| --- | --- |
| `position` | Place in the Google Flights list |
| `origin` | Departure airport code |
| `destination` | Arrival airport code |
| `departureDate` | Departure date |
| `returnDate` | Return date |
| `airlines` | Airline names |
| `flightNumbers` | Flight numbers, one per leg |
| `departureTime` | Local departure time (HH:MM) |
| `arrivalDate` | Local arrival date |
| `arrivalTime` | Local arrival time (HH:MM) |
| `durationMinutes` | Total duration |
| `stops` | Number of stops |
| `price` | Price for one adult in economy, null when none is shown. Round-trip price on a return search |
| `currency` | Currency Google priced in |
| `url` | Google Flights page the row came from |
| `scrapedAt` | When the row was read (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/google-flights-scraper), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~google-flights-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"origin": "JFK", "destination": "LAX", "daysFromToday": 30, "currency": "USD", "language": "en", "maxResults": 10, "proxyConfiguration": {"useApifyProxy": false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/google-flights-scraper` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--google-flights-scraper`.

Input used above:

```json
{
  "origin": "JFK",
  "destination": "LAX",
  "daysFromToday": 30,
  "currency": "USD",
  "language": "en",
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- One search per run: one route, one date and an optional return date. Use several runs or tasks for more routes.
- Prices are for one adult in economy. Other cabins and passenger counts are not supported.
- Only the options the results page lists are read (8 to 48 per search in our tests). Return flights of a round trip are not listed.
- Prices change often and are not a booking offer. Booking links are not included.
- Past dates and dates more than about 11 months ahead are rejected as invalid input.
- A run that saves no rows (unknown airport code, or no flights on that date) is marked Failed with the reason, and no rows are charged.

## Use cases

- Track a fare on a schedule.
- Compare prices over several routes.
- Feed fares into a travel dashboard.
