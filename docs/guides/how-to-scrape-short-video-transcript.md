---
title: "How to extract the hook and transcript of a TikTok video"
description: "Extract the spoken hook and the full transcript of TikTok videos, mp4 and mp3 links. Whisper speech to text with timestamps in about 99 languages."
actor: https://apify.com/lavidarossi.bv/short-video-transcript
---

# How to extract the hook and transcript of a TikTok video

This hook extractor writes down what is said in the first seconds of a video, and the rest of it too. Paste TikTok links or direct links to a video or audio file (mp4, mov, webm, mp3, m4a, wav) and get one row per video with the hook (the words spoken in the first 3 seconds, or the window you set), the full transcript, timestamped segments, the detected language and the duration. Speech to text runs inside the Actor with OpenAI's open Whisper model, so there is no API key and no third-party fee per minute. The hook comes from word timestamps, not from a guess by an AI model. Use it to study which openings work in a niche, or to turn a list of videos into scripts.

Tool: [TikTok Hook Extractor & Video Transcript: Speech to Text](https://apify.com/lavidarossi.bv/short-video-transcript) on Apify. Price: $10.00 per 1,000 transcript rows; extras: extra minute $10.00 per 1,000. No subscription.

## Ready-made examples

Each link opens a filled-in example on Apify. Change the input and start it from there.

- [Turn a TikTok video into a transcript](https://apify.com/lavidarossi.bv/short-video-transcript/examples/tiktok-video-to-transcript): Paste a TikTok link and get the spoken text with timed parts, the language, the first spoken sentence as the hook and the number of words. The example transcribes a NASA video.

## Sample data

Example rows from the Actor's output, trimmed to the main columns:

| URL | Handle | Duration (s) | Language | Hook | Speech starts (s) | Words |
| --- | --- | --- | --- | --- | --- | --- |
| https://www.tiktok.com/@nasa/video/7702504724049743117 | nasa | 108.07 | en | Big things are coming together at NASA and | 0 | 283 |

## What each row contains

| Field | What it is |
| --- | --- |
| `url` | The link from the input |
| `platform` | tiktok or direct (a direct media link) |
| `videoId` | TikTok video ID, or the file name for a direct link |
| `handle` | Public TikTok handle of the uploader (without @). Null for direct links |
| `durationSec` | Length of the audio in seconds |
| `transcribedSec` | Seconds transcribed; lower than the duration when the video is longer than the maximum minutes |
| `truncated` | True when only the first part of a long video was transcribed |
| `language` | Spoken language code, detected by Whisper or taken from the input |
| `transcript` | Full transcript text. Empty when the video has no speech (music only) |
| `hook` | Words that start within the hook window (default the first 3 seconds) |
| `speechStartSec` | Second at which the first spoken segment starts; null when nothing is said. A late start means the video opens without words |
| `wordCount` | Number of words in the transcript |
| `segments` | Timestamped segments: start and end in seconds, and text. Null when segments are turned off |
| `audioSource` | video (the video file) or sound (the TikTok original sound of the same video, a smaller download) |
| `model` | Speech-to-text model used |
| `scrapedAt` | ISO time the row was made |

## Run it in three ways

**In the browser.** Open [the Actor page](https://apify.com/lavidarossi.bv/short-video-transcript), keep the prefilled input, click Start, then export the dataset as CSV, JSON or Excel.

**From the API.** One call starts the run and returns the rows:

```bash
curl -X POST "https://api.apify.com/v2/acts/lavidarossi.bv~short-video-transcript/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"videoUrls":["https://www.tiktok.com/@nasa/video/7702504724049743117"],"language":"auto","hookSeconds":3,"maxDurationMinutes":10,"includeSegments":true,"maxResults":10,"proxyConfiguration":{"useApifyProxy":false}}'
```

**From an AI agent (MCP).** Add `https://mcp.apify.com?tools=lavidarossi.bv/short-video-transcript` as a remote MCP server in Claude, Cursor or another MCP client. The agent gets the tool `lavidarossi-dot-bv--short-video-transcript`.

Input used above:

```json
{
  "videoUrls": [
    "https://www.tiktok.com/@nasa/video/7702504724049743117"
  ],
  "language": "auto",
  "hookSeconds": 3,
  "maxDurationMinutes": 10,
  "includeSegments": true,
  "maxResults": 10,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Limits

- Only public TikTok videos. Private, removed, region-blocked and photo posts are skipped and not charged.
- Instagram and Facebook reel links are skipped; paste a direct media link instead.
- Whisper base makes more mistakes than larger models on names, heavy accents, music under speech and very short clips.
- Videos longer than the maximum minutes are cut at that point (truncated is true).
- TikTok can change its page at any time. The run then fails with a clear error and we fix it.

## Use cases

- Collect the opening lines of top TikToks in a niche and study which hooks work.
- Turn short videos into text for an LLM or AI agent: summaries, topic tagging, script templates.
- Make subtitles or a searchable archive of your own short videos.
- Transcribe podcast clips or webinar snippets from a direct mp3 or mp4 link.
