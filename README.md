# apify-scrapers: Claude Code plugin

Ten pay-per-result scrapers on Apify, available to Claude Code as MCP tools, and a skill that tells Claude which one fits
the question (Google Ads Transparency, TikTok Shop, TikTok top ads, Taobao and Tmall, 1688 image search, keyword
autocomplete, website tech stack, Google Play, YouTube and TikTok transcripts).

## Install

You need an Apify account and an API token (Apify Console, Settings, API & Integrations). Runs are billed to your Apify
account per result; each Actor page lists its price.

```bash
export APIFY_TOKEN=...          # your own token, in your shell profile or a secrets manager
```

In Claude Code:

```
/plugin marketplace add lavidarossi/apify-scrapers-plugin
/plugin install apify-scrapers@lavidarossi-apify
```

Without the plugin, add only the MCP server:

```bash
claude mcp add --transport http apify-scrapers "$(jq -r '.mcpServers["apify-scrapers"].url' plugins/apify-scrapers/.mcp.json)" --header "Authorization: Bearer $APIFY_TOKEN"
```

## What is inside

- `plugins/apify-scrapers/.mcp.json`: the Apify MCP server (`https://mcp.apify.com`) limited to these ten Actors. The
  token comes from `APIFY_TOKEN` in your environment; nothing is stored in this repo.
- `plugins/apify-scrapers/skills/apify-scrapers/SKILL.md`: which Actor to use for which question, example inputs, and
  how to read the results.

The MCP server is Apify's own hosted server. This repo only selects the tools.

## Guides

One "how to scrape" page per Actor, with sample rows, fields, an API call and the MCP tool name:
https://lavidarossi.github.io/apify-scrapers-plugin/ (sources in `docs/guides/`). `docs/llms.txt` and `docs/actors.json`
list all ten Actors for LLM crawlers and scripts.

`server.json` is the entry for the official MCP Registry.
