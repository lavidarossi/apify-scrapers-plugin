---
title: "How to extract text from PDFs per page"
description: "PDF to text and PDF to JSON: extract text per page and metadata from PDF URLs, exported as JSON or CSV. Failed and scanned PDFs are reported and not charged. No OCR."
actor: https://apify.com/lavidarossi.bv/pdf-text-extractor
---

# How to extract text from PDFs per page

A PDF to text and PDF to JSON parser: text per page from PDF URLs. Give this Actor a list of PDF URLs. It downloads each file, reads its text layer and saves one row per PDF with the text split by page and basic metadata. It does not do OCR: a scanned PDF without a text layer is reported as no_text and is not charged.

Tool: [PDF Text Extractor: PDF to Text, PDF to JSON & PDF Parser](https://apify.com/lavidarossi.bv/pdf-text-extractor) on Apify. Price: $3.00 per 1,000 pdf with text rows. No subscription.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| `url` | `status` | `message` | `finalUrl` | `pageCount` | `pagesExtracted` |
| --- | --- | --- | --- | --- | --- |
| https://www.irs.gov/pub/irs-pdf/fw9.pdf | ok |  | https://www.irs.gov/pub/irs-pdf/fw9.pdf | 6 | 6 |

## What each row contains

| Field | What it is |
| --- | --- |
| `url` | URL as you gave it |
| `status` | ok, no_text or error. Only ok is charged |
| `message` | Why the PDF has no text or failed, or what was cut |
| `finalUrl` | URL after redirects |
| `pageCount` | Pages in the document |
| `pagesExtracted` | Pages read into the pages field |
| `pagesWithoutText` | Read pages with no text, often scanned images |
| `truncated` | True when a page or output size limit cut the text |
| `pages` | List of {page, text} |
| `title` | Title stored in the PDF |
| `subject` | Subject stored in the PDF |
| `keywords` | Keywords stored in the PDF |
| `producer` | Software that wrote the PDF file |
| `language` | Language declared by the PDF |
| `pdfVersion` | PDF format version |
| `createdAt` | Creation date stored in the PDF (ISO 8601) |
| `modifiedAt` | Modification date stored in the PDF (ISO 8601) |
| `fileSizeBytes` | Downloaded size in bytes |
| `scrapedAt` | When the row was made (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/pdf-text-extractor), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~pdf-text-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"pdfUrls": ["https://www.irs.gov/pub/irs-pdf/fw9.pdf"], "maxPagesPerPdf": 200, "maxFileSizeMb": 20, "maxResults": 10}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/pdf-text-extractor` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--pdf-text-extractor`.

Input used above:

```json
{
  "pdfUrls": [
    "https://www.irs.gov/pub/irs-pdf/fw9.pdf"
  ],
  "maxPagesPerPdf": 200,
  "maxFileSizeMb": 20,
  "maxResults": 10
}
```

## Limits

- No OCR. Scanned pages give no text.
- A PDF counts as ok when at least one read page has any text, even if other pages are scans. pagesWithoutText tells you how many.
- Password-protected PDFs are not opened.
- Only direct links to a PDF file work. Pages that need a login, cookies or a button click are not supported.
- Only ports 80 and 443, no IP addresses as host names, no user names or passwords in the URL, at most 5 redirects.
- Text order follows the PDF content, so columns and tables can come out in a mixed order. Layout, images and tables as structures are not extracted.
- Text is capped at about 6 MB per PDF to fit one dataset row; the row is then marked truncated.
- Each file gets 60 seconds to download and 120 seconds to read.
- A PDF whose content would need more memory than the run has (for example a very large or highly compressed file) is stopped and gets an error row. Give the run more memory for such files.
- No proxy support. A site that blocks Apify's servers gives an error row.
- A run in which no PDF gives text is marked Failed.

## Use cases

- Prepare documents for search or an LLM pipeline.
- Turn published reports or manuals into rows you can filter.
- Check which PDFs in a list are scans without a text layer.
