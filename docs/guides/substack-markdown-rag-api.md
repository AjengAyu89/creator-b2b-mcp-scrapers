# Substack to Markdown Scraper API for AI/RAG Pipelines (No Headless Browsers)

Extracting Substack articles for Retrieval-Augmented Generation (RAG) or sponsorship research usually runs into two issues with browser-based scrapers: slow Playwright/Chromium cold starts and noisy HTML filled with subscribe widgets, tracking pixels, and footer chrome.

[`ajengayu89/substack-intelligence-scraper`](https://apify.com/ajengayu89/substack-intelligence-scraper) solves both using an HTTP-first pipeline (~0.53s per run, cookie-free) that converts post `body_html` into clean `bodyMarkdown` and extracts `outboundDomains` and `/about` sponsorship emails.

## Key Capabilities

- **Clean AI/RAG Markdown (`bodyMarkdown`)**: Strips subscribe modals, script tags, and UI boilerplate.
- **Custom Domain Support**: Works identically on `*.substack.com` and custom domains (`https://www.lennysnewsletter.com`, `stratechery.com`).
- **Sponsor & Brand Intelligence (`outboundDomains`)**: Lists external domains linked inside each article alongside publication `emails` and `subscriberSignal`.
- **Incremental Delta Mode (`incrementalMode: true`)**: Persists hashes in Apify `KeyValueStore` (`stateKey: "substack-delta-state"`) so scheduled runs only emit new or updated posts.

## Pricing

- **Actor Start (`apify-actor-start`)**: `$0.005` per run
- **Dataset Item (`apify-default-dataset-item`)**: `$1.50 / 1,000` records (platform usage included)

## Python Example (`apify-client`)

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run = client.actor("ajengayu89/substack-intelligence-scraper").call(
    run_input={
        "mode": "posts",
        "targets": ["https://www.lennysnewsletter.com"],
        "maxItems": 10,
        "includeMarkdown": True,
        "onlyFree": True,
        "enrichContacts": True,
        "incrementalMode": True,
    }
)

for post in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(post["title"], f"({post['readingTimeMinutes']} min)")
    print("Outbound sponsors/links:", post["outboundDomains"])
    # post["bodyMarkdown"] is ready for chunking & embedding
```

## MCP Standby Endpoint (Claude Desktop / Cursor)

```json
{
  "mcpServers": {
    "substack-intelligence": {
      "url": "https://ajengayu89--substack-intelligence-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

Exposed tools: `search_substack_publications`, `get_substack_posts`, `extract_substack_sponsors`.

- [Download n8n Substack RAG & Sponsor Tracker JSON](../../n8n-workflows/substack-rag-and-sponsor-tracker.json)
- [Back to Main Hub](../../README.md)
