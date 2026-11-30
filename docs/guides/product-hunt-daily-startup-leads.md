# Automate Daily Product Hunt Startup Leads & Founder Emails into Google Sheets (n8n)

Manually checking Product Hunt every morning and clicking through redirects to find founder emails does not scale. [`ajengayu89/producthunt-intelligence-scraper`](https://apify.com/ajengayu89/producthunt-intelligence-scraper) uses a GraphQL primary engine combined with 1-hop HTTP website enrichment to deliver `outreachReady` startup leads directly into n8n.

## What Gets Extracted

- **Launch Metrics**: `dailyRank`, `weeklyRank`, `monthlyRank`, `votesCount`, `launchDayScore`, `commentsCount`, `topics`, and a computed `tractionScore` (`0–100`).
- **Resolved Startup URL**: Follows Product Hunt 301 redirects to the real `websiteUrl`.
- **1-Hop Contact Enrichment**: Fetches the startup's homepage and `/contact` page to extract `emails`, `xUrls`, `linkedinUrls`, `discordUrls`, and `githubUrls`, setting `outreachReady: true` when actionable contacts are found.
- **Incremental Delta Mode (`incrementalMode: true`)**: Uses `stateKey: "ph-delta-state"` so daily cron runs only emit new or updated launches.

## Pricing

- **Actor Start (`apify-actor-start`)**: `$0.005` per run
- **Dataset Item (`apify-default-dataset-item`)**: `$2.50 / 1,000` launches (platform usage included)
- **Contact Enrichment (`startup-contact-enriched`)**: `$0.50 / 1,000` (charged **only** when new email or social contact data is discovered)

## n8n Workflow Architecture

1. **Daily Schedule Trigger**: Runs at `08:00`.
2. **HTTP Request (`POST`)**: Calls `https://api.apify.com/v2/acts/ajengayu89~producthunt-intelligence-scraper/run-sync-get-dataset-items` with `mode: "leaderboard"`, `period: "daily"`, `enrichStartupContacts: true`, `incrementalMode: true`, and `proxyConfiguration: { "useApifyProxy": true }`.
3. **Filter Node**: Keeps only records where `outreachReady === true`.
4. **Google Sheets (Append Row)**: Appends `dailyRank`, `name`, `websiteUrl`, `tractionScore`, `emails`, and social URLs.

## MCP Standby Endpoint (Claude Desktop / Cursor)

```json
{
  "mcpServers": {
    "producthunt-intelligence": {
      "url": "https://ajengayu89--producthunt-intelligence-scraper.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

Exposed tools: `get_producthunt_leaderboard`, `analyze_producthunt_launch`, `find_startup_leads`.

- [Download n8n Product Hunt Daily Leads JSON](../../n8n-workflows/producthunt-daily-startup-leads-to-sheets.json)
- [Back to Main Hub](../../README.md)
