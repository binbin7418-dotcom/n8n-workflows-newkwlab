# How 30 AI tutorial clips open

**Try it on one public video:** [IG Reels TikTok Transcript Hook API on RapidAPI](https://rapidapi.com/binbin7418/api/ig-reels-tiktok-transcript-hook-15-no-cookie-key) — RapidAPI account/key required; may incur charges, check current pricing. The sample below needs no key or purchase.

[Download the sample for Sheets](sample.csv) · No API key needed. Import as CSV and filter by pattern. Compare rows 4 and 5 (cost objections) with 26 and 29 (working demos). Which framing would you test for the same tool? Manual analysis: Filter pattern to Outcome first. Row 26 shows a Claude dashboard. Row 29 shows a restaurant booking system built with Sheets. Both could also lead into a how-to. For this sample we chose one primary label per clip. To compare hybrids, add a secondary label column in your copy.

30 selected TikTok clips from 28 accounts, across several languages. Each row links to the original. Labels and English paraphrases are editorial additions based on automatic transcripts. Two uncertain examples remain unclassified. Tool claims are unverified. This sample covers TikTok only. It cannot estimate success rates, predict performance or establish a creator baseline. Publication dates were unavailable.

| Opening pattern | Clips | Median snapshot views |
| --- | ---: | ---: |
| Contrast or challenge | 8 | 752,200.0 |
| List | 8 | 157,250.0 |
| Unclear | 2 | 911,800.0 |
| Time pressure | 1 | 713 |
| How-to | 7 | 163,600 |
| Outcome first | 3 | 10,800 |
| Question | 1 | 144,700 |

## What does the three-second window mean?

The opening can include text beyond 3 seconds. In 20 of 30 clips even the first segment ended after 3 seconds (maximum 10.30s). Segment end is measured from video start. Use these patterns for research, not frame-accurate editing.

## Does one broken URL stop the batch?

In one separate three-URL backend test, HTTP 200 returned two successes and one failure. The invalid URL was marked FAILED and billable=false. Both the spoken tutorial and a music clip were marked billable=true. The music clip produced 49 characters of transcription, which could include recognition errors. The response header reported Videos=2. We did not verify a marketplace invoice or test every failure mode. The 30 examples were selected from individual runs.

To generate your own sample, try the [IG Reels TikTok Transcript Hook API on RapidAPI](https://rapidapi.com/binbin7418/api/ig-reels-tiktok-transcript-hook-15-no-cookie-key). Using the API may incur charges depending on your RapidAPI plan and usage; check the current pricing before subscribing or calling it.

**Download the raw CSV:** [sample.csv (raw)](https://raw.githubusercontent.com/binbin7418-dotcom/n8n-workflows-newkwlab/main/examples/ai-hooks-30/sample.csv) — import it into Sheets/Excel, no API key needed.

**Test it on your own public video:** using the RapidAPI entry above, send one public TikTok or Instagram Reels URL as `POST /v1/transcript` with JSON body `{"url": "https://www.tiktok.com/@you/video/..."}` (or `GET /v1/transcript?url=...`). No Instagram/TikTok cookie or extra API key is needed beyond your RapidAPI key. As shown on the public RapidAPI page on 2026-12-30, the free BASIC plan includes 5 single-video requests/month; check that page for current pricing before subscribing or calling.
