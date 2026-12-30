# NewKwLab n8n Automation Workflows

Importable n8n workflow templates connecting Apify and RapidAPI. Configure your own credentials and review each workflow's status and plan requirements before running. Templates have not all been executed in a live n8n instance.com/).

## Included Workflows (10)

| Workflow | Use Case | Target Product / Store |
|---|---|---|
| [`workflows/01-EmailCheck.json`](./workflows/01-EmailCheck.json) | Clean CSV email lists before CRM import (`POST /validate/batch`) | [EmailCheck on RapidAPI](https://rapidapi.com/binbin7418/api/emailcheck-email-validation-api) · [Web Tool](https://newkwlab.com/email/bulk-email-checker/) |
| [`workflows/02-YouTube-Citations.json`](./workflows/02-YouTube-Citations.json) | Export timestamped YouTube captions with clickable source links | [YouTube Transcript on Apify](https://apify.com/bin_ai_tools/youtube-transcript) |
| [`workflows/03-Shopify-Watch.json`](./workflows/03-Shopify-Watch.json) | Review public Shopify catalog price and availability changes. Manual baseline, optional six-hour schedule; 10 products per store in the sample. No automatic alerts or Google Sheets export. Runs can incur Apify charges. | [Shopify Price & Stock Monitor](https://apify.com/bin_ai_tools/shopify-price-stock-monitor) · [Daily Digest](https://newkwlab.com/shopify-watch/) · [Chrome Extension](https://chromewebstore.google.com/detail/shopify-product-exporter/innpfdkhcoajoddbehlipcjjogfdhhfp) |
| Free sample: [30 AI-tutorial TikTok hooks](./examples/ai-hooks-30/) | Compare 30 TikTok openings using editorial labels, English paraphrases, source links and snapshot view counts. | [Download sample.csv](https://raw.githubusercontent.com/binbin7418-dotcom/n8n-workflows-newkwlab/main/examples/ai-hooks-30/sample.csv) |
| [`workflows/04-Reels-TikTok-Hooks.json`](./workflows/04-Reels-TikTok-Hooks.json) | Extract Instagram Reels / TikTok hooks & Whisper transcripts to Sheets (`POST /v1/transcript`, body `{"url": ...}`) | [IG Reels TikTok Transcript Hook on RapidAPI](https://rapidapi.com/binbin7418/api/ig-reels-tiktok-transcript-hook-15-no-cookie-key) |
| [`06-Website-Contact-Verified-Email.json`](./06-Website-Contact-Verified-Email.json) | Discover public business email candidates and domain-level MX signals. Review unverified candidates; mailbox existence is not confirmed. | [Website Contact Verified Email Finder on RapidAPI](https://rapidapi.com/binbin7418/api/website-contact-verified-email-finder-15-no-key) · check current pricing on RapidAPI |
| [`07-Podcast-Transcript-Summary.json`](./07-Podcast-Transcript-Summary.json) | Retrieve published podcast show notes and extract up to three sentences into a Google Sheet. Not audio transcription. Requires Sheets credentials. | [Podcast Transcript API on RapidAPI](https://rapidapi.com/binbin7418/api/podcast-transcript-api-spotify-apple-rss-15) |
| [`08-ATS-Fresh-Jobs-to-Sheets.json`](./08-ATS-Fresh-Jobs-to-Sheets.json) | Daily Fresh ATS Hiring Leads (Greenhouse/Lever/Ashby) | [ATS Fresh Jobs API](https://rapidapi.com/binbin7418/api/fresh-ats-jobs-api-greenhouse-lever-ashby-19) |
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
- **09 Sitemap to Markdown:** `POST /v1/bulk` with `{ url, max_pages, respect_robots }` starts an async job. The workflow submits one conversion job, then polls its status with a bounded wait (at most 6 GET polls, 10 seconds apart); unfinished jobs retain their job ID for a later manual GET. It polls `GET /v1/bulk/{jobId}` until the job is `completed` or `failed`, Live n8n execution has not been verified.

- **04 Reels/TikTok Hooks (upgraded 2026-12-30):** set `follower_count` and `median_views` in the **Set Video URL + Follower Count** node (sample entry unchanged; `median_views` must be supplied from at least 5 valid historical samples and be positive, otherwise `outlier_ratio`/`is_outlier` are not computed). The **Calculate Outlier Ratio** Code node computes `reach_ratio = views / follower_count` and `outlier_ratio = views / median_views` (historical median views), flags `is_outlier` when `outlier_ratio` is 5x or more, and derives a 0-100 `viral_score` from the ratio plus engagement rate; with `follower_count = 0` the ratio and score stay `null` and nothing is flagged. The Google Sheets node now ships **disabled** with `follower_count`, `outlier_ratio`, `viral_score` and `is_outlier` columns mapped - add your credential and sheet ID, create a `Hooks` tab with those headers, then enable it.

