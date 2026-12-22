# <img src="https://images.mindcloud.co/apps/icons/firecrawl_1773692705572.png" alt="Firecrawl logo" width="28" height="28"> Firecrawl: Universal API

Extract, crawl, search, and map web content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/firecrawl/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://firecrawl.dev
- **Vendor API docs:** https://docs.firecrawl.dev/api-reference/v2-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Scrape URL](actions/scrape-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/scrape-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (24)

### Agent Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Agent](actions/cancel-agent.md) | delete | Cancels an agent job in Firecrawl. |
| [Get Agent Status](actions/get-agent-status.md) | read | Retrieves agent job status from Firecrawl. |
| [Start Agent](actions/start-agent.md) | create | Creates an agent job in Firecrawl. |

### Batch Scrape Job

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Scrape URLs](actions/batch-scrape-urls.md) | create | Creates a batch scrape job in Firecrawl. |
| [Cancel Batch Scrape](actions/cancel-batch-scrape.md) | delete | Cancels a batch scrape job in Firecrawl. |
| [Get Batch Scrape Errors](actions/get-batch-scrape-errors.md) | read | Retrieves batch scrape errors from Firecrawl. |
| [Get Batch Scrape Status](actions/get-batch-scrape-status.md) | read | Retrieves batch scrape job status from Firecrawl. |

### Browser Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Browser Session](actions/create-browser-session.md) | create | Creates a browser session in Firecrawl. |
| [Delete Browser Session](actions/delete-browser-session.md) | delete | Deletes a browser session from Firecrawl. |
| [Execute Browser Code](actions/execute-browser-code.md) | update | Executes code in a Firecrawl browser session. |
| [List Browser Sessions](actions/list-browser-sessions.md) | read | Retrieves browser sessions from Firecrawl. |

### Crawl Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Crawl](actions/cancel-crawl.md) | delete | Cancels a crawl job in Firecrawl. |
| [Get Active Crawls](actions/get-active-crawls.md) | read | Retrieves active crawls from Firecrawl. |
| [Get Crawl Errors](actions/get-crawl-errors.md) | read | Retrieves crawl errors from Firecrawl. |
| [Get Crawl Status](actions/get-crawl-status.md) | read | Retrieves crawl job status from Firecrawl. |
| [Start Crawl](actions/start-crawl.md) | create | Creates a crawl job in Firecrawl. |

### Extract Job

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data](actions/extract-data.md) | create | Creates a data extraction job in Firecrawl. |
| [Get Extract Status](actions/get-extract-status.md) | read | Retrieves extraction job status from Firecrawl. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape URL](actions/scrape-url.md) | read | Scrapes a single URL with Firecrawl. |

### Queue Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Queue Status](actions/get-queue-status.md) | read | Retrieves queue status from Firecrawl. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Web](actions/search-web.md) | read | Finds web results with Firecrawl. |

### Team Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Usage](actions/get-credit-usage.md) | read | Retrieves credit usage from Firecrawl. |
| [Get Token Usage](actions/get-token-usage.md) | read | Retrieves token usage from Firecrawl. |

### Url Map

| Action | Operation | Description |
| --- | --- | --- |
| [Map Website](actions/map-website.md) | read | Retrieves website URLs from Firecrawl. |

