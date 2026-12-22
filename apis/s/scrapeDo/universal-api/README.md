# <img src="https://images.mindcloud.co/apps/icons/favicon-scrape-do-48x48_1777036992672.png" alt="Scrape do logo" width="28" height="28"> Scrape do: Universal API

Scrape.do is a web scraping API for fetching raw webpages, structured search results, Google Trends data, Amazon marketplace data, and asynchronous scraping jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapeDo/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scrape.do/
- **Vendor API docs:** https://scrape.do/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get usage statistics](actions/get-usage-statistics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-usage-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Amazon Html

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amazon raw HTML](actions/get-amazon-raw-html.md) | read | Retrieves Amazon raw HTML with Scrape do. |

### Amazon Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amazon offers](actions/get-amazon-offers.md) | read | Retrieves Amazon offers with Scrape do. |

### Amazon Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amazon product details](actions/get-amazon-product-details.md) | read | Retrieves Amazon product details with Scrape do. |
| [Search Amazon products](actions/search-amazon-products.md) | read | Finds Amazon products with Scrape do. |

### Async Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get async user info](actions/get-async-user-info.md) | read | Retrieves async user information from Scrape do. |

### Async Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel async job](actions/cancel-async-job.md) | delete | Cancels an async job in Scrape do. |
| [Create async scraping job](actions/create-async-scraping-job.md) | create | Creates a new async scraping job in Scrape do. |
| [Get async job details](actions/get-async-job-details.md) | read | Retrieves async job details from Scrape do. |
| [List async jobs](actions/list-async-jobs.md) | read | Retrieves async jobs from Scrape do. |

### Async Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get async task details](actions/get-async-task-details.md) | read | Retrieves async task details from Scrape do. |

### Google Ai Mode

| Action | Operation | Description |
| --- | --- | --- |
| [Use Google AI mode](actions/use-google-ai-mode.md) | read | Retrieves Google AI Mode results with Scrape do. |

### Google Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google](actions/search-google.md) | read | Finds Google search results with Scrape do. |

### Google Trending Now

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google trending now](actions/get-google-trending-now.md) | read | Retrieves Google trending searches with Scrape do. |

### Google Trends

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google trends data](actions/get-google-trends-data.md) | read | Retrieves Google Trends data with Scrape do. |

### Http Response

| Action | Operation | Description |
| --- | --- | --- |
| [Send DELETE request](actions/send-delete-request.md) | delete | Sends a DELETE request with Scrape do. |
| [Send PATCH request](actions/send-patch-request.md) | update | Sends a PATCH request with Scrape do. |
| [Send POST request](actions/send-post-request.md) | create | Sends a POST request with Scrape do. |
| [Send PUT request](actions/send-put-request.md) | update | Sends a PUT request with Scrape do. |

### Usage Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get usage statistics](actions/get-usage-statistics.md) | read | Retrieves usage statistics from Scrape do. |

### Web Page

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch webpage](actions/fetch-webpage.md) | read | Retrieves webpage content with Scrape do. |

