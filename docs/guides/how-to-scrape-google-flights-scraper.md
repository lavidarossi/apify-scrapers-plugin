---
title: "How to track the airfare price of a route with Google Flights"
description: "Track airfares for a route and date: the flights Google Flights shows, with airline, flight number, times, stops and price, as CSV or JSON. No API key."
actor: https://apify.com/lavidarossi.bv/google-flights-scraper
---

# How to track the airfare price of a route with Google Flights

Airfare price tracker built on Google Flights: give an origin, a destination and a date, and get one row per flight with the airline, flight numbers, departure and arrival time, duration, stops and price. Use a number of days from today instead of a fixed date and a daily schedule keeps the airfares of a route in one place, so you can see whether the fare goes up or down. One-way and return trips, in the currency and language you pick, for one adult in economy. It reads the public Google Flights results page, without a login or an API key. One route and one date per run.

Tool: [Airfare Price Tracker: Google Flights Prices by Route & Date](https://apify.com/lavidarossi.bv/google-flights-scraper) on Apify. Price: $0.60 per 1,000 flight rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Get JFK to LAX flight prices 30 days from now](https://apify.com/lavidarossi.bv/google-flights-scraper/examples/jfk-lax-fares): Returns Google Flights prices from New York JFK to Los Angeles LAX for the day 30 days ahead, with airline, flight number, times, stops and price in USD.
- [Compare London to New York flight prices in pounds](https://apify.com/lavidarossi.bv/google-flights-scraper/examples/london-new-york-flight-prices): Gets Google Flights prices from London Heathrow to New York JFK 45 days ahead, in GBP, with airline, stops, times and duration, sorted the way Google shows them.
- [Get Amsterdam to Barcelona flight prices in euros](https://apify.com/lavidarossi.bv/google-flights-scraper/examples/amsterdam-barcelona-flight-prices): Gets Google Flights prices from Amsterdam Schiphol to Barcelona 45 days ahead, in EUR, with airline, flight number, times and stops. Change the days to look further ahead.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| # | Airlines | Flights | Date | Departs | Arrives | Minutes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ["American"] | ["AA 117"] | 2027-01-04 | 19:00 | 22:31 | 391 |
| 2 | ["American"] | ["AA 302"] | 2027-01-04 | 18:30 | 21:57 | 387 |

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
  -d '{"origin":"JFK","destination":"LAX","daysFromToday":30,"currency":"USD","language":"en","proxyConfiguration":{"useApifyProxy":true}}'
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
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

## Limits

- One search per run: one route, one date and an optional return date. Use several runs or tasks for more routes.
- Prices are for one adult in economy. Other cabins and passenger counts are not supported.
- Only the options the results page lists are read (8 to 48 per search in our tests). Return flights of a round trip are not listed.
- Prices change often and are not a booking offer. Booking links are not included.
- Past dates and dates more than about 11 months ahead are rejected as invalid input.
- A run that saves no rows (unknown airport code, or no flights on that date) ends as Succeeded with the reason in its status message, and no rows are charged.

## Use cases

- Track a fare on a schedule.
- Compare prices over several routes.
- Feed fares into a travel dashboard.
