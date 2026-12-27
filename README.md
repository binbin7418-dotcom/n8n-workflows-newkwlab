# NewKwLab n8n Automation Workflows

Production-ready n8n templates connecting **Apify** and **RapidAPI** endpoints built by [NewKwLab](https://newkwlab.com/).

## Included Workflows

| Workflow | Use Case | Endpoint / Store Link |
|---|---|---|
| [`workflows/01-EmailCheck.json`](./workflows/01-EmailCheck.json) | Clean CSV email lists before CRM import (`POST /validate/batch`) | [EmailCheck on RapidAPI](https://rapidapi.com/binbin7418/api/emailcheck-email-validation-api) · [Web Tool](https://newkwlab.com/email/bulk-email-checker/) |
| [`workflows/02-YouTube-Citations.json`](./workflows/02-YouTube-Citations.json) | Export timestamped YouTube captions with clickable source links | [YouTube Transcript on Apify](https://apify.com/bin_ai_tools/youtube-transcript) |
| [`workflows/03-Shopify-Watch.json`](./workflows/03-Shopify-Watch.json) | Track competitor Shopify price drops & restocks to sheets/alerts | [Shopify Price & Stock Monitor](https://apify.com/bin_ai_tools/shopify-price-stock-monitor) · [Daily Digest Service](https://newkwlab.com/shopify-watch/) · [Free Chrome Extension](https://chromewebstore.google.com/detail/shopify-product-exporter/innpfdkhcoajoddbehlipcjjogfdhhfp) |

## Quick Setup
1. Import any `.json` file under `workflows/` into n8n (**Workflows -> Import from File**).
2. Add your Apify API token or RapidAPI key in the HTTP Request node credentials.
3. Run once with the built-in sample input before connecting your production Google Sheet or CRM.
