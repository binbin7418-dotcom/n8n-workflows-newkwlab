# NewKwLab n8n Automation Workflows

Production-ready n8n templates connecting **Apify** and **RapidAPI** endpoints built by [NewKwLab](https://newkwlab.com/).

## Included Workflows (10)

| Workflow | Use Case | Target Product / Store |
|---|---|---|
| [`workflows/01-EmailCheck.json`](./workflows/01-EmailCheck.json) | Clean CSV email lists before CRM import (`POST /validate/batch`) | [EmailCheck on RapidAPI](https://rapidapi.com/binbin7418/api/emailcheck-email-verification-api) · [Web Tool](https://newkwlab.com/email/bulk-email-checker/) |
| [`workflows/02-YouTube-Citations.json`](./workflows/02-YouTube-Citations.json) | Export timestamped YouTube captions with clickable source links | [YouTube Transcript on Apify](https://apify.com/bin_ai_tools/youtube-transcript) |
| [`workflows/03-Shopify-Watch.json`](./workflows/03-Shopify-Watch.json) | Track competitor Shopify price drops & restocks to sheets/alerts | [Shopify Price & Stock Monitor](https://apify.com/bin_ai_tools/shopify-price-stock-monitor) · [Daily Digest](https://newkwlab.com/shopify-watch/) · [Chrome Extension](https://chromewebstore.google.com/detail/shopify-product-exporter/innpfdkhcoajoddbeblipcjjogfdhhfp) |
| [`workflows/04-Reels-TikTok-Hooks.json`](./workflows/04-Reels-TikTok-Hooks.json) | Extract Instagram Reels / TikTok hooks & Whisper transcripts to Sheets (`POST /v1/transcript`, body `{"url": ...}`) | [IG Reels TikTok Transcript Hook on RapidAPI](https://rapidapi.com/binbin7418/api/ig-reels-tiktok-transcript-hook-15-no-cookie-key) |
| [`06-Website-Contact-Verified-Email.json`](./06-Website-Contact-Verified-Email.json) | Website Contact & Verified Email Finder (Hunter Alternative · Misses Free) | [Website Contact Verified Email Finder on RapidAPI](https://rapidapi.com/binbin7418/api/website-contact-verified-email-finder-15-no-key) · check current pricing on RapidAPI |
| [`07-Podcast-Transcript-Summary.json`](./07-Podcast-Transcript-Summary.json) | Podcast show notes / episode description & key takeaways (published show notes, not speech-to-text) | [Podcast Transcript API on RapidAPI](https://rapidapi.com/binbin7418/api/podcast-transcript-api-spotify-apple-rss-15) |
| [`08-ATS-Fresh-Jobs-to-Sheets.json`](./08-ATS-Fresh-Jobs-to-Sheets.json) | Daily Fresh ATS Hiring Leads (Greenhouse/Lever/Ashby) | ATS Fresh Jobs API |
| [`workflows/09-Sitemap-to-Markdown.json`](./workflows/09-Sitemap-to-Markdown.json) | Sitemap to Markdown for AI / RAG Ingestion | [Sitemap to Markdown API on RapidAPI](https://rapidapi.com/binbin7418/api/sitemap-to-markdown-api) |
| [`workflows/10-Contact-Finder.json`](./workflows/10-Contact-Finder.json) | Find a verified contact email from a domain (`GET /v1/domain-search`, `GET /v1/email-finder`) | [Website Contact Verified Email Finder on RapidAPI](https://rapidapi.com/binbin7418/api/website-contact-verified-email-finder-15-no-key) · check current pricing on RapidAPI |
| [`09-Meta-Ad-Library-Monitor.json`](./09-Meta-Ad-Library-Monitor.json) | Monitor Meta Ad Library ads by page ID (BLOCKED: RapidAPI endpoint returns 404, do not run until fixed) | [Meta Ad Library Scraper on RapidAPI](https://rapidapi.com/binbin7418/api/meta-ad-library-scraper-12-no-cookie)

> Path note (aligned 2026-12-28): `01`–`04`, `09` (Sitemap), `10` live under `workflows/`; `06`–`08` and `09-Meta` live at the repository root. All links above point to the actual file locations. Root-level 01-04 files are synced copies of the workflows/ versions. There is no 05 workflow in this pack; 09 appears twice (Sitemap in workflows/, Meta monitor at root, BLOCKED).

## Quick Setup
1. Import any `.json` file linked above into n8n (**Workflows -> Import from File**).
2. Add your Apify API token or RapidAPI key in the HTTP Request node credentials.
3. Run once with the built-in sample input before connecting your production Google Sheet or CRM.

## First-run notes

- **All workflows import inactive (`active: false`).** Test manually first, then activate schedules yourself.
- **07 Podcast / 08 ATS:** the Google Sheets node ships **disabled** (no sheet ID is baked in); add your credential and sheet ID, then enable it. 08 is schedule-triggered, so use Test workflow for the first run.

- **Keys:** RapidAPI workflows read `={{ $env.RAPIDAPI_KEY }}` (set `RAPIDAPI_KEY` on self-hosted n8n; on n8n Cloud replace it with your key or a Header Auth credential). Apify workflows use a Header Auth credential (`Authorization: Bearer <your Apify token>`). Never commit a real key or token into a workflow JSON.
- **03 Shopify Watch:** imports inactive. Run **Test workflow** once manually to establish the baseline (the first run may return no change rows), then activate it to run on the built-in **every-6-hours** schedule.
- **06 Website Contact / 10 Contact Finder:** both call `GET /v1/domain-search?domain=...` (10 also `GET /v1/email-finder?...`) with no request body. Demo seeds use real domains (`newkwlab.com`, `apify.com`, `stripe.com`) - replace them with your targets. In 10, the Google Sheets node ships **disabled**; add your credential and sheet ID, then enable it.
- **09 Sitemap to Markdown:** `POST /v1/bulk` with `{ url, max_pages, respect_robots }` starts an async job. The workflow waits 5 seconds and polls `GET /v1/bulk/{jobId}` in a loop until the job is `completed` or `failed`, so one Test run returns the Markdown pages.
