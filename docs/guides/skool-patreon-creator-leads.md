# Finding High-MRR Skool Communities & Patreon Creators (HTTP-First APIs)

Whether you are building a B2B agency prospect list (targeting paid Skool community owners) or sourcing creator sponsorships (targeting Patreon creators with proven paid conversion), scraping these platforms with headless browsers is slow and fragile.

Both Actors below run **100% HTTP-first and cookie-free** for public data.

## 1. Skool Community & Owner B2B Leads (`ajengayu89/skool-intelligence-scraper`)

Extracts community metadata, `monthlyPriceUsd`, `annualPriceUsd`, `estimatedMrrMin`, `totalMembers`, and 1-hop enriched owner contacts (`emails`, `whatsappLinks`, `phones`, `linkedinUrls`, `xUrls`, `youtubeUrls`, `websites`).

- **Pricing**: `$2.00 / 1,000` items + `$0.50 / 1,000` website contact enrichments (`$0.005` start).
- **MCP Endpoint**: `https://ajengayu89--skool-intelligence-scraper.apify.actor/mcp`
- **MCP Tools**: `search_skool_communities`, `get_skool_community_details`, `extract_skool_leads`

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("ajengayu89/skool-intelligence-scraper").call(
    run_input={
        "targets": ["AI automation", "https://www.skool.com/makerschool"],
        "mode": "communities",
        "maxItems": 25,
        "enrichWebsiteContacts": True,
    }
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["displayName"], "MRR min:", item["estimatedMrrMin"], "Emails:", item["emails"])
```

## 2. Patreon Creator Revenue & Sponsorship Leads (`ajengayu89/patreon-intelligence-scraper`)

Queries Patreon's public JSON:API (~0.78s per run) using keywords (`searchQueries`), direct URLs, handles, or numeric campaign IDs (`creatorUrls`). Outputs `patronCount`, `paidMemberCount`, `paidConversionRate`, `weightedTierPriceUsd`, `estimatedMonthlyRevenueUsd`, `postsPerMonth`, membership `tiers`, and extracted `emails` + social links.

- **Pricing**: `$3.50 / 1,000` items all-inclusive (`$0.005` start).
- **MCP Endpoint**: `https://ajengayu89--patreon-intelligence-scraper.apify.actor/mcp`
- **MCP Tools**: `find_patreon_creators`, `analyze_creator_revenue`, `get_creator_posts`

```python
run = client.actor("ajengayu89/patreon-intelligence-scraper").call(
    run_input={
        "mode": "creators",
        "searchQueries": ["podcast"],
        "maxItems": 20,
        "enrichContacts": True,
    }
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["creatorName"], "Est. Rev/mo:", item["estimatedMonthlyRevenueUsd"], "Conv%:", item["paidConversionRate"])
```

- [Back to Main Hub](../../README.md)
