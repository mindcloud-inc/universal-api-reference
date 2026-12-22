# <img src="https://images.mindcloud.co/apps/icons/scrap-fly_1774552406821.png" alt="ScrapFly logo" width="28" height="28"> ScrapFly: Universal API

Scrape pages, capture screenshots, and extract structured web data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapFly/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scrapfly.io
- **Vendor API docs:** https://scrapfly.io/docs/openapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Scrape URL](actions/scrape-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/scrape-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://web-scraping.dev/product/1"
  }
}'
```

## Actions (18)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Screenshot](actions/capture-screenshot.md) | read | Retrieves a webpage screenshot from ScrapFly. |
| [Download Screenshot](actions/download-screenshot.md) | read | Retrieves a screenshot attachment from ScrapFly. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Crawl Contents](actions/batch-crawl-contents.md) | read | Retrieves batched crawl contents from ScrapFly. |
| [Extract With Model](actions/extract-with-model.md) | read | Retrieves extracted data from ScrapFly using AI extraction. |
| [Extract With Prompt](actions/extract-with-prompt.md) | read | Retrieves extracted data from ScrapFly using an LLM prompt. |
| [Extract With Template](actions/extract-with-template.md) | read | Retrieves extracted data from ScrapFly using a template. |
| [Get Crawl Contents](actions/get-crawl-contents.md) | read | Retrieves crawl contents from ScrapFly. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Crawl Artifact](actions/download-crawl-artifact.md) | read | Retrieves a crawl artifact from ScrapFly. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Crawl](actions/cancel-crawl.md) | delete | Cancels an existing crawl job in ScrapFly. |
| [Get Crawl Status](actions/get-crawl-status.md) | read | Retrieves crawl job status from ScrapFly. |
| [Start Crawl](actions/start-crawl.md) | create | Creates a new crawl job in ScrapFly. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Crawled URLs](actions/list-crawled-ur-ls.md) | read | Retrieves crawled URLs from ScrapFly. |
| [Scrape URL](actions/scrape-url.md) | read | Retrieves a scraped page from ScrapFly. |
| [Scrape URL via PATCH](actions/scrape-url-via-patch.md) | update | Updates an existing page scrape in ScrapFly. |
| [Scrape URL via POST](actions/scrape-url-via-post.md) | create | Creates a new page scrape in ScrapFly. |
| [Scrape URL via PUT](actions/scrape-url-via-put.md) | update | Updates an existing page scrape in ScrapFly. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monitoring Metrics](actions/get-monitoring-metrics.md) | read | Retrieves monitoring metrics from ScrapFly. |
| [Get Target Metrics](actions/get-target-metrics.md) | read | Retrieves target monitoring metrics from ScrapFly. |

