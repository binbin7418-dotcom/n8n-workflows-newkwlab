# NewKwLab n8n Automation Workflows

Production-ready n8n templates connecting **Apify** and **RapidAPI** endpoints built by [NewKwLab](https://newkwlab.com/).

## Included Workflows (5)

| Workflow | Use Case | Target Product / Store |
|---|---|---|
| [`workflows/01-EmailCheck.json`](./workflows/01-EmailCheck.json) | Clean CSV email lists before CRM import (`POST /validate/batch`) | [EmailCheck on RapidAPI](https://rapidapi.com/binbin7418/api/emailcheck-email-validation-api) · [Web Tool](https://newkwlab.com/email/bulk-email-checker/) |
| [`workflows/02-YouTube-Citations.json`](./workflows/02-YouTube-Citations.json) | Export timestamped YouTube captions with clickable source links | [YouTube Transcript on Apify](https://apify.com/bin_ai_tools/youtube-transcript) |
| [`workflows/03-Shopify-Watch.json`](./workflows/03-Shopify-Watch.json) | Track competitor Shopify price drops & restocks to sheets/alerts | [Shopify Price & Stock Monitor](https://apify.com/bin_ai_tools/shopify-price-stock-monitor) · [Daily Digest](https://newkwlab.com/shopify-watch/) · [Chrome Extension](https://chromewebstore.google.com/detail/shopify-product-exporter/innpfdkhcoajoddbehlipcjjogfdhhfp) |
| [`workflows/04-Reels-TikTok-Hooks.json`](./workflows/04-Reels-TikTok-Hooks.json) | Extract Instagram Reels / TikTok 3s hooks, pacing & Whisper transcripts to Sheets | Reels & TikTok Transcript + Hook API |
| [`workflows/10-Contact-Finder.json`](./workflows/10-Contact-Finder.json) | Find a verified contact email from a domain — no Hunter key (`GET /v1/domain-search`, `GET /v1/email-finder`) | [Website Contact Verified Email Finder on RapidAPI](https://rapidapi.com/binbin7418/api/website-contact-verified-email-finder-15-no-key) · Free 25/mo · Pro $15/1,000 · Ultra $39/5,000 |

## Quick Setup
1. Import any `.json` file under `workflows/` into n8n (**Workflows -> Import from File**).
2. Add your Apify API token or RapidAPI key in the HTTP Request node credentials.
3. Run once with the built-in sample input before connecting your production Google Sheet or CRM.
- `06-Website-Contact-Verified-Email.json` — Website Contact & Verified Email Finder (Hunter Alternative · Misses Free)
- `07-Podcast-Transcript-Summary.json` — Podcast Transcript & Key Takeaways (Castmagic Alternative)
- `08-ATS-Fresh-Jobs-to-Sheets.json` — Daily Fresh ATS Hiring Leads (Greenhouse/Lever/Ashby)
- [`workflows/09-Sitemap-to-Markdown.json`](./workflows/09-Sitemap-to-Markdown.json) — Sitemap to Markdown for AI / RAG Ingestion · [Sitemap to Markdown API on RapidAPI](https://rapidapi.com/binbin7418/api/sitemap-to-markdown-api)
- [`workflows/10-Contact-Finder.json`](./workflows/10-Contact-Finder.json) — Find a verified contact email from a domain — no Hunter key, $15 flat · [Website Contact Verified Email Finder on RapidAPI](https://rapidapi.com/binbin7418/api/website-contact-verified-email-finder-15-no-key) (Free 25/mo · Pro $15/1,000 · Ultra $39/5,000)
