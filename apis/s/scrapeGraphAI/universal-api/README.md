# <img src="https://images.mindcloud.co/apps/icons/scrape-graph-ai_1774377874842.png" alt="ScrapeGraphAI logo" width="28" height="28"> ScrapeGraphAI: Universal API

Scrape websites and extract structured data with AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapeGraphAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scrapegraphai.com
- **Vendor API docs:** https://docs.scrapegraphai.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeGraphAI/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Crawltask

| Action | Operation | Description |
| --- | --- | --- |
| [Get SmartCrawler Status](actions/get-smartcrawler-status.md) | read | Retrieves SmartCrawler task status from ScrapeGraphAI. |
| [Start SmartCrawler](actions/start-smartcrawler.md) | create | Starts a SmartCrawler crawl job in ScrapeGraphAI. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves current credit balance from ScrapeGraphAI. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Feedback](actions/submit-feedback.md) | create | Submits rating feedback for a ScrapeGraphAI request. |

### Markdownifyrequest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Markdownify Status](actions/get-markdownify-status.md) | read | Retrieves Markdownify request status from ScrapeGraphAI. |
| [Start Markdownify](actions/start-markdownify.md) | create | Starts a Markdownify conversion job in ScrapeGraphAI. |

### Searchscraperrequest

| Action | Operation | Description |
| --- | --- | --- |
| [Get SearchScraper Status](actions/get-searchscraper-status.md) | read | Retrieves SearchScraper request status from ScrapeGraphAI. |
| [Start SearchScraper](actions/start-searchscraper.md) | create | Starts a SearchScraper search job in ScrapeGraphAI. |

### Sitemaprequest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sitemap Status](actions/get-sitemap-status.md) | read | Retrieves sitemap request status from ScrapeGraphAI. |
| [Start Sitemap](actions/start-sitemap.md) | create | Starts a sitemap extraction job in ScrapeGraphAI. |

### Smartscraperrequest

| Action | Operation | Description |
| --- | --- | --- |
| [Get SmartScraper Status](actions/get-smartscraper-status.md) | read | Retrieves SmartScraper request status from ScrapeGraphAI. |
| [Start SmartScraper](actions/start-smartscraper.md) | create | Starts a SmartScraper extraction job in ScrapeGraphAI. |

