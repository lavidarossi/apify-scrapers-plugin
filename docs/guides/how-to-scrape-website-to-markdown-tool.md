---
title: "How to crawl docs and websites to Markdown for RAG"
description: "Crawl a documentation site or website and get clean Markdown per page for RAG, LLMs and AI agents, with token estimates. Save only the pages that changed."
actor: https://apify.com/lavidarossi.bv/website-to-markdown-tool
---

# How to crawl docs and websites to Markdown for RAG

A docs crawler for RAG and LLM projects: give it the start URL of a documentation site, help center, knowledge base or any website, and it saves every page as clean Markdown. It reads robots.txt and the sitemap, crawls the pages under the start folder, keeps the main content (headings, lists, tables, code blocks with their language) and drops navigation, footers, sidebars and scripts. Each row has the URL, title, meta description, Markdown, headings, links, word count, a token estimate and a content hash. Turn on Changed pages only and a scheduled run saves and charges only the pages that are new or whose text changed, so you re-embed only what you need. Plain HTTP requests: pages that need JavaScript to show their text are skipped.

Tool: [Docs Crawler for RAG: Website & Documentation to Markdown](https://apify.com/lavidarossi.bv/website-to-markdown-tool) on Apify. Price: $1.50 per 1,000 page crawled rows. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Turn a documentation site into Markdown for RAG](https://apify.com/lavidarossi.bv/website-to-markdown-tool/examples/documentation-to-markdown-for-rag): Crawls a documentation section and returns clean Markdown per page with title, headings, word count and a token estimate, ready for a vector database. The example reads five pages of the Python docs.
- [Convert one web page to Markdown for ChatGPT](https://apify.com/lavidarossi.bv/website-to-markdown-tool/examples/web-page-to-markdown-for-chatgpt): Give one link and get the page as clean Markdown with headings, tables and links kept, without menus and scripts. Paste it into ChatGPT or Claude, or fetch it through the API.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| URL | Title | Markdown | Words | Tokens (estimate) | Change | Depth |
| --- | --- | --- | --- | --- | --- | --- |
| https://crawlee.dev/js/docs/guides/custom-http-client | Using a custom HTTP client (Experimental) \| Crawlee for JavaScript ... | # Using a custom HTTP client (Experimental)  The [`BasicCrawler`](h... | 342 | 738 | new | 0 |
| https://docs.python.org/3/library/netdata.html | Internet Data Handling — Python 3.15.3 documentation | # Internet Data Handling  This chapter describes modules which supp... | 228 | 1445 |  | 1 |

## What each row contains

| Field | What it is |
| --- | --- |
| `url` | Page URL after redirects, without the #fragment |
| `title` | The page's title tag, or its first h1 when the title is empty; null when neither exists |
| `description` | Meta description (or og:description); null when missing |
| `language` | The lang attribute of the page's html element, for example en or de-DE; null when missing |
| `markdown` | Main content of the page as markdown |
| `headings` | Headings of the main content in order: level (1 to 6) and text |
| `links` | Absolute http(s) links in the main content, in order, each once, without #fragments and without links to the page itself |
| `wordCount` | Words in the markdown (runs of letters or digits), link targets not counted |
| `tokensEstimate` | Estimated LLM tokens of the markdown: characters divided by 4, rounded up |
| `contentHash` | SHA-256 of the markdown (hex); the same text gives the same hash |
| `changeType` | new or changed with Changed pages only on, otherwise null |
| `depth` | Links followed from a start URL or sitemap URL (0 for those URLs themselves) |
| `foundVia` | start, sitemap or link |
| `httpLastModified` | The page's HTTP Last-Modified header as ISO 8601; null when the server does not send it |
| `crawledAt` | When the page was fetched (ISO 8601) |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/website-to-markdown-tool), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~website-to-markdown-tool/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"startUrls":["https://docs.python.org/3/library/json.html"],"maxCrawlDepth":1,"maxResults":5}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/website-to-markdown-tool` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--website-to-markdown-tool`.

Input used above:

```json
{
  "startUrls": [
    "https://docs.python.org/3/library/json.html"
  ],
  "maxCrawlDepth": 1,
  "maxResults": 5
}
```

## Limits

- No browser: content that a page builds with JavaScript after loading is not seen.
- Sites with bot protection (Cloudflare challenge, DataDome and similar) may refuse server requests with HTTP 403 or 503. The Actor does not try to get around a refusal and has no proxy option.
- Pages are read up to 10 MB of HTML. Markdown longer than 2,000,000 characters is cut at a line break before that length.
- Sitemaps: at most 20 sitemap files per host, index files nested at most 3 levels deep, 50 MB per file.
- Changed pages only does not report removed pages, and remembers at most 200,000 pages per input.
- Up to 4 pages are fetched at the same time for the whole run. Crawl-delay lines in robots.txt are not read.

## Use cases

- Load a documentation site, help center or blog into a vector database for retrieval-augmented generation (RAG).
- Give an AI agent the text of a website as markdown it can read within its context window, with a token estimate per page.
- Re-crawl a knowledge base every night and re-embed only the pages that changed.
- Turn a website into markdown files for a custom GPT, a Claude project or fine-tuning data.
- Collect the headings and outgoing links of a site section for a content audit.
