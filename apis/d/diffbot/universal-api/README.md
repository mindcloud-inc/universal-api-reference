# <img src="https://images.mindcloud.co/apps/icons/diffbot-icon_1782393189452.png" alt="Diffbot logo" width="28" height="28"> Diffbot: Universal API

Diffbot extracts structured web content, queries the Knowledge Graph, enriches person and organization records, and manages crawl and bulk extraction jobs through the official Diffbot APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/diffbot/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.diffbot.com/
- **Vendor API docs:** https://docs.diffbot.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffbot/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves Diffbot account details and usage information. |

### Analyzed Page

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Page](actions/analyze-page.md) | read | Analyzes a page and classifies its content with Diffbot. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Article](actions/extract-article.md) | read | Extracts article content from a page with Diffbot. |

### Bulk Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Extract Job](actions/get-bulk-extract-job.md) | read | Retrieves details for a Diffbot bulk extract job. |
| [List Bulk Extract Jobs](actions/list-bulk-extract-jobs.md) | read | Lists bulk extract jobs in Diffbot. |

### Bulk Job Data

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Bulk Extract Job Data](actions/retrieve-bulk-extract-job-data.md) | read | Downloads extracted data for a Diffbot bulk extract job. |

### Collection Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Crawl Or Bulk Job](actions/search-crawl-or-bulk-job.md) | read | Searches a Diffbot crawl or bulk job with DQL. |

### Combined Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Combine Enhancements](actions/combine-enhancements.md) | read | Enriches a person and current employer in Diffbot. |

### Coverage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get DQL Coverage Report By ID](actions/get-dql-coverage-report-by-id.md) | read | Retrieves a DQL coverage report from Diffbot by ID. |
| [Get DQL Coverage Report By Query](actions/get-dql-coverage-report-by-query.md) | read | Retrieves a DQL coverage report from Diffbot by query. |

### Crawl Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crawl Job](actions/get-crawl-job.md) | read | Retrieves details for a Diffbot crawl job. |
| [List Crawl Jobs](actions/list-crawl-jobs.md) | read | Lists available crawl jobs in Diffbot. |

### Crawl Job Data

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Crawl Job Data](actions/retrieve-crawl-job-data.md) | read | Downloads extracted data for a Diffbot crawl job. |

### Custom Api

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Custom APIs](actions/retrieve-custom-apis.md) | read | Retrieves Custom APIs defined on the current Diffbot token. |

### Custom Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract With Custom API](actions/extract-with-custom-api.md) | read | Extracts a page with a named Diffbot Custom API. |

### Discussion

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Discussion](actions/extract-discussion.md) | read | Extracts discussion threads from a page with Diffbot. |

### Enhance Bulk Item

| Action | Operation | Description |
| --- | --- | --- |
| [Download Enhance Bulkjob Result](actions/download-enhance-bulkjob-result.md) | read | Downloads a single result from a Diffbot Enhance bulk job. |

### Enhance Bulk Result

| Action | Operation | Description |
| --- | --- | --- |
| [Download Enhance Bulkjob Results](actions/download-enhance-bulkjob-results.md) | read | Downloads results for a completed Diffbot Enhance bulk job. |
| [Download Enhance Bulkjob Results (POST)](actions/download-enhance-bulkjob-results-post.md) | read | Downloads results for a completed Diffbot Enhance bulk job using POST. |

### Enhance Bulkjob

| Action | Operation | Description |
| --- | --- | --- |
| [List Enhance Bulkjobs](actions/list-enhance-bulkjobs.md) | read | Lists Enhance bulk jobs for the current Diffbot token. |
| [Poll Enhance Bulkjob Status](actions/poll-enhance-bulkjob-status.md) | read | Retrieves the status of a Diffbot Enhance bulk job. |

### Enhance Coverage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Download Enhance Bulkjob Coverage Report](actions/download-enhance-bulkjob-coverage-report.md) | read | Downloads the coverage report for a Diffbot Enhance bulk job. |

### Enhanced Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Enhance Entity](actions/enhance-entity.md) | read | Enhances a person or organization record in Diffbot. |
| [Enhance Entity (POST)](actions/enhance-entity-post.md) | read | Enhances a person or organization record in Diffbot using POST. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Event](actions/extract-event.md) | read | Extracts event details from a page with Diffbot. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Image](actions/extract-image.md) | read | Extracts primary image details from a page with Diffbot. |

### Job Posting

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Job](actions/extract-job.md) | read | Extracts job posting details from a page with Diffbot. |

### Knowledge Graph Query

| Action | Operation | Description |
| --- | --- | --- |
| [Search With DQL](actions/search-with-dql.md) | read | Searches the Diffbot Knowledge Graph with a DQL query. |
| [Search With DQL (POST)](actions/search-with-dql-post.md) | read | Searches the Diffbot Knowledge Graph with DQL using POST. |

### Language Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Process Text](actions/process-text.md) | read | Processes raw text with Diffbot Natural Language API. |

### List Page

| Action | Operation | Description |
| --- | --- | --- |
| [Extract List](actions/extract-list.md) | read | Extracts a structured item list from a page with Diffbot. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Product](actions/extract-product.md) | read | Extracts product details from a page with Diffbot. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Video](actions/extract-video.md) | read | Extracts video details from a page with Diffbot. |

