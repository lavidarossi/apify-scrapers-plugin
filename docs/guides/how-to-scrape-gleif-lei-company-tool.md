---
title: "How to look up a company hierarchy with GLEIF data"
description: "Look up the parent company, subsidiaries, LEI and ISINs of a list of companies in the GLEIF register, or check EU VAT numbers on VIES. One row per company."
actor: https://apify.com/lavidarossi.bv/gleif-lei-company-tool
---

# How to look up a company hierarchy with GLEIF data

Company hierarchy lookup for KYC, onboarding and supplier checks. Give company names, LEI codes or ISINs and get the direct parent company, the top parent company and, on request, all subsidiaries. The data comes from GLEIF, the official register of Legal Entity Identifiers, so it covers the 3.5 million companies and other entities that have an LEI, not every company in the world. Each row also has the legal name, other names, legal and headquarters address, jurisdiction, legal form, registry number, LEI status, renewal date and BIC codes. Ask for ISINs to list the securities of a company, or turn an ISIN into its issuer. A second lookup checks a list of EU VAT numbers on the official VIES service. No login, no API key.

Tool: [Company Hierarchy Lookup: Parent Company, Subsidiaries, LEI](https://apify.com/lavidarossi.bv/gleif-lei-company-tool) on Apify. Price: $1.50 per 1,000 LEI record rows; extras: parent lookup $2.00 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Find the parent company of a business](https://apify.com/lavidarossi.bv/gleif-lei-company-tool/examples/find-the-parent-company): Type company names and get the direct parent, the top parent and their countries from the public LEI register of GLEIF. The example looks up Audi, SEAT and LinkedIn Ireland.
- [List the subsidiaries of a company](https://apify.com/lavidarossi.bv/gleif-lei-company-tool/examples/list-company-subsidiaries): Start from one LEI and get every direct subsidiary in the public GLEIF register with legal name, country and status. The example lists the direct subsidiaries of Apple Inc.
- [Convert ISIN codes to LEI and company name](https://apify.com/lavidarossi.bv/gleif-lei-company-tool/examples/isin-to-lei-lookup): Paste ISIN codes and get the LEI, legal name, country and registration status of the issuer. The example converts the ISINs of Apple, Microsoft and SAP.
- [Check a list of EU VAT numbers in one run](https://apify.com/lavidarossi.bv/gleif-lei-company-tool/examples/check-eu-vat-numbers): Checks EU VAT numbers against VIES, the official service of the European Commission, and returns valid or invalid with company name and address when the country publishes them.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| Input | LEI | Legal name | Jurisdiction | LEI status | Ultimate parent | Entity status |
| --- | --- | --- | --- | --- | --- | --- |
| 2549008YU9EOMHFUA249 | 2549008YU9EOMHFUA249 | APPLE OPERATIONS INDIA PRIVATE LIMITED | IN | ISSUED | Apple Inc. | ACTIVE |
| Apple Inc | HWUPKR0MPOU8FGXBT394 | Apple Inc. | US-CA | ISSUED |  | ACTIVE |
| US5949181045 | INR2EJN1ERAN0W5ZP974 | MICROSOFT CORPORATION | US-WA | ISSUED |  | ACTIVE |

## What each row contains

| Field | What it is |
| --- | --- |
| `query` | The name, LEI or ISIN you gave (for subsidiary rows: the input that found the parent) |
| `matchedBy` | lei, isin or name: how the input was read |
| `rowType` | match (an entity your input found), direct-subsidiary, group-subsidiary or vat-check |
| `subsidiaryOf` | On subsidiary rows: LEI of the entity your input found. Null on match rows |
| `exactNameMatch` | Name inputs: true when the legal name equals your input, ignoring case, punctuation and spacing. Null for LEI and ISIN inputs and subsidiaries |
| `lei` | Legal Entity Identifier (20 characters, ISO 17442) |
| `legalName` | Legal name as registered with GLEIF |
| `otherNames` | Previous legal names, trading names and other spellings GLEIF lists (empty when none) |
| `entityStatus` | ACTIVE or INACTIVE (the legal entity itself) |
| `entityCategory` | GENERAL, BRANCH, FUND, RESIDENT_GOVERNMENT_ENTITY or INTERNATIONAL_ORGANIZATION |
| `legalForm` | ISO 20275 entity legal form code (ELF, for example H1UM), or the legal form as text when there is no code. VAT check: the legal-form word found in the name (SA, LIMITED) |
| `jurisdiction` | Country or subdivision code of the legal jurisdiction, for example US-CA or DE |
| `registeredAs` | The entity's number in its business register |
| `registeredAtId` | GLEIF registration authority code of that register (RA list), for example RA000598 |
| `legalAddress` | Street lines of the legal (registered) address, joined with ", " |
| `legalCity` | City of the legal address |
| `legalPostalCode` | Postcode of the legal address |
| `legalCountry` | ISO country code of the legal address |
| `hqAddress` | Street lines of the headquarters address, joined with ", " |
| `hqCity` | City of the headquarters address |
| `hqPostalCode` | Postcode of the headquarters address |
| `hqCountry` | ISO country code of the headquarters address |
| `entityCreatedAt` | Date the legal entity was created, when reported |
| `registrationStatus` | ISSUED, LAPSED (not renewed), RETIRED, MERGED, ANNULLED, DUPLICATE and other GLEIF statuses |
| `initialRegistrationDate` | Date the LEI was first issued |
| `lastUpdateDate` | Last change to the LEI record |
| `nextRenewalDate` | Date the LEI must be renewed; past dates mean the LEI lapsed |
| `managingLou` | LEI of the issuing organisation (LOU) that manages the record |
| `corroborationLevel` | How well the data was checked against the register: FULLY_CORROBORATED, PARTIALLY_CORROBORATED, ENTITY_SUPPLIED_ONLY |
| `bic` | SWIFT BIC codes mapped to the LEI (empty when none) |
| `directParentLei` | LEI of the direct accounting parent. Filled for match rows when Resolve parents is on, and for direct-subsidiary rows |
| `directParentName` | Legal name of the direct parent |
| `directParentCountry` | Legal address country of the direct parent |
| `ultimateParentLei` | LEI of the ultimate (top) accounting parent. Filled for match rows when Resolve parents is on, and for group-subsidiary rows |
| `ultimateParentName` | Legal name of the ultimate parent |
| `ultimateParentCountry` | Legal address country of the ultimate parent |
| `ultimateParentException` | When no ultimate parent is reported: GLEIF's reason code, for example NON_CONSOLIDATING, NATURAL_PERSONS, NO_KNOWN_PERSON or NON_PUBLIC |
| `isins` | Up to 200 ISINs linked to the LEI, when Include ISINs is on; null otherwise |
| `isinCount` | Total number of ISINs GLEIF links to the LEI, when Include ISINs is on |
| `recordUrl` | The record in the GLEIF API |
| `gleifDataDate` | Publication time of the GLEIF data set the row was read from |
| `scrapedAt` | When the row was read (ISO 8601) |
| `input` | VAT check only. The line from your list, as you gave it |
| `vatNumber` | VAT check only. The number as checked: country code plus number, without spaces or dots (BE0202239951) |
| `countryCode` | VAT check only. VIES country code (EL for Greece, XI for Northern Ireland). Null when no country could be read |
| `status` | VAT check only. valid, invalid (well-formed but not registered or not active for intra-EU trade), or invalid_format (not checked with VIES; free row) |
| `isValid` | VAT check only. VIES answer: true or false. Null for invalid_format rows, which were not sent to VIES |
| `companyName` | VAT check only. Registered name from the member state, only when detailsStatus is published |
| `companyAddress` | VAT check only. Registered address, lines joined with ", ", only when detailsStatus is published |
| `detailsStatus` | VAT check only. published (name and address kept), withheld (no legal-form word in the name, so it may be a person: left out), not_shared (the member state gave no name or address). Null for invalid and invalid_format rows |
| `formatProblem` | VAT check only. Why the number is malformed, on invalid_format rows. Null otherwise |
| `requestDate` | VAT check only. Date and time VIES gave for the check (ISO 8601, UTC). Null on invalid_format rows |
| `sourceUrl` | VAT check only. The VIES REST request for this number. Null on invalid_format rows |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/gleif-lei-company-tool), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~gleif-lei-company-tool/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"queries":["HWUPKR0MPOU8FGXBT394"],"resolveParents":true,"subsidiaries":"direct","maxResults":20}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/gleif-lei-company-tool` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--gleif-lei-company-tool`.

Input used above:

```json
{
  "queries": [
    "HWUPKR0MPOU8FGXBT394"
  ],
  "resolveParents": true,
  "subsidiaries": "direct",
  "maxResults": 20
}
```

## Limits

- Only entities with an LEI. Most small companies have none; GLEIF covers about 3 million legal entities.
- Company name search is GLEIF's word search on the legal name, so Apple Inc also finds Apple Ford, Inc. Results come in GLEIF's order; in our tests the exact name came first. Use exactNameMatch, or give the LEI, for a single answer.
- Parents are accounting consolidation parents as reported to GLEIF. Owners who are people, and parents the entity did not report, appear only as a reason code in ultimateParentException.
- Subsidiary rows carry the parent fields that follow from the list they came from (the direct parent for direct subsidiaries, the top parent for the whole group); their other parent fields stay empty and are not charged. Subsidiaries are listed only after the entity's own row is saved, so they never take its place. Maximum rows counts them too: with several inputs, the subsidiaries of one entity can use up the maximum before another entity is read. Raise Maximum rows when you ask for subsidiaries.
- Include ISINs saves at most 200 ISINs per entity; isinCount has the full number (Apple Inc. had 956 on 2026-12-12).
- Requests are paced at up to 50 per minute. A name page, a batch of 100 LEIs or one ISIN take one request; each parent, no-parent reason, ISIN list and page of 200 subsidiaries one more. 1,000 LEIs with parents need about 1,000 to 2,000 requests, so plan for 20 to 40 minutes.
- Sole proprietor records are skipped because they describe a person.

## Use cases

- KYC and onboarding: confirm a counterparty's legal name, registered address, registry number and LEI status, and see who owns it.
- Supply-chain and sanctions screening: resolve suppliers to their top parent company before checking the parent.
- Map a corporate group: list every entity with an LEI below a parent company.
- Match securities to issuers: turn ISINs into issuer LEIs, names and countries, or list the ISINs of an issuer.
- Give an AI agent a strict, keyless LEI lookup tool.
- Check the EU VAT numbers of new customers before you send an invoice with reverse charge.
