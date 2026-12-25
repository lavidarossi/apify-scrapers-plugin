---
title: "How to extract PDF text page by page as JSON"
description: "Extract the text of each page from a list of PDF links as JSON or CSV, with page numbers and metadata. Scanned or broken PDFs are reported, not charged."
actor: https://apify.com/lavidarossi.bv/pdf-text-extractor
---

# How to extract PDF text page by page as JSON

This PDF page extractor takes a list of PDF links and returns the text of each page with its page number, as JSON, CSV or Excel. Each PDF is one row with a status (ok, no_text or error), the page count, the title, language, PDF version and dates. That makes it a simple PDF parser for reports, manuals, filings and other files you want to search, quote by page or feed to an LLM. It reads the text layer of a PDF and does not do OCR: a scanned PDF is reported as no_text and costs nothing. It returns text, not split PDF files.

Tool: [PDF Page Extractor & PDF Parser: Text per Page as JSON](https://apify.com/lavidarossi.bv/pdf-text-extractor) on Apify. Price: $3.00 per 1,000 PDF with text rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Extract the text of a PDF page by page](https://apify.com/lavidarossi.bv/pdf-text-extractor/examples/irs-form-w9-text): Downloads a public PDF and returns its text page by page as JSON, with the number of pages and file details. The example reads the W-9 form of the IRS.
- [Turn a research paper PDF into text for AI](https://apify.com/lavidarossi.bv/pdf-text-extractor/examples/research-paper-pdf-to-text): Gives the text of an arXiv paper page by page, so you can quote the right page or load it into a RAG pipeline. The example reads Attention Is All You Need, 15 pages.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| URL | Status | Pages | Title | Pages without text | Truncated | Message |
| --- | --- | --- | --- | --- | --- | --- |
| https://www.irs.gov/pub/irs-pdf/fw9.pdf | ok | 6 | Form W-9 (Rev. March 2024) | 0 | false |  |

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
  -d '{"pdfUrls":["https://www.irs.gov/pub/irs-pdf/fw9.pdf"]}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/pdf-text-extractor` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--pdf-text-extractor`.

Input used above:

```json
{
  "pdfUrls": [
    "https://www.irs.gov/pub/irs-pdf/fw9.pdf"
  ]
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
- A run ends as Failed only when no PDF gave text and at least one could not be read. Links without a PDF and scans without text give a Succeeded run with the reason per row, not charged.

## Use cases

- Prepare documents for search or an LLM pipeline.
- Turn published reports or manuals into rows you can filter.
- Check which PDFs in a list are scans without a text layer.
