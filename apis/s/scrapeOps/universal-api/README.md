# <img src="https://images.mindcloud.co/apps/icons/scrape-ops_1775752025711.png" alt="ScrapeOps logo" width="28" height="28"> ScrapeOps: Universal API

Generate headers, proxy requests, and monitor and schedule scrapers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapeOps/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scrapeops.io
- **Vendor API docs:** https://scrapeops.io/docs/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Browser Headers](actions/list-browser-headers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-browser-headers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Amazon Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amazon Product](actions/get-amazon-product.md) | read | Retrieves Amazon product data from ScrapeOps. |

### Amazon Product Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Amazon Products](actions/search-amazon-products.md) | read | Retrieves Amazon search results from ScrapeOps. |

### Browser Header

| Action | Operation | Description |
| --- | --- | --- |
| [List Browser Headers](actions/list-browser-headers.md) | read | Retrieves fake browser headers from ScrapeOps. |

### Ebay Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Ebay Categories](actions/list-ebay-categories.md) | read | Retrieves eBay category data from ScrapeOps. |

### Ebay Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [List Ebay Feedback](actions/list-ebay-feedback.md) | read | Retrieves eBay feedback from ScrapeOps. |

### Ebay Listing Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Ebay Listings](actions/search-ebay-listings.md) | read | Retrieves eBay search results from ScrapeOps. |

### Ebay Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ebay Product](actions/get-ebay-product.md) | read | Retrieves eBay product data from ScrapeOps. |

### Ebay Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ebay Store](actions/get-ebay-store.md) | read | Retrieves eBay store data from ScrapeOps. |

### Indeed Company Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Indeed Companies](actions/search-indeed-companies.md) | read | Retrieves Indeed company search results from ScrapeOps. |

### Indeed Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indeed Job](actions/get-indeed-job.md) | read | Retrieves Indeed job details from ScrapeOps. |

### Indeed Job Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Indeed Jobs](actions/search-indeed-jobs.md) | read | Retrieves Indeed job search results from ScrapeOps. |

### Parsed Result

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch And Parse Url With Custom Parser](actions/fetch-and-parse-url-with-custom-parser.md) | read | Fetches and parses a URL with a ScrapeOps custom parser. |
| [Parse Html With Custom Parser](actions/parse-html-with-custom-parser.md) | read | Parses HTML with a ScrapeOps custom parser. |

### Proxy Response

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Url Via Proxy Api Aggregator](actions/fetch-url-via-proxy-api-aggregator.md) | read | Fetches a URL through the ScrapeOps proxy aggregator. |

### Scheduled Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduled Job](actions/create-scheduled-job.md) | create | Creates a scheduled job in ScrapeOps. |
| [Delete Scheduled Job](actions/delete-scheduled-job.md) | delete | Deletes a scheduled job from ScrapeOps. |
| [List All Scheduled Jobs](actions/list-all-scheduled-jobs.md) | read | Retrieves scheduled jobs from ScrapeOps. |

### Server

| Action | Operation | Description |
| --- | --- | --- |
| [List Servers](actions/list-servers.md) | read | Retrieves scraper servers from ScrapeOps. |

### Spider

| Action | Operation | Description |
| --- | --- | --- |
| [List Spiders By Server Id](actions/list-spiders-by-server-id.md) | read | Retrieves spiders for a ScrapeOps server. |

### Spider Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Spider](actions/run-spider.md) | create | Runs a spider on a ScrapeOps server. |

### User Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Fake User Agents](actions/list-fake-user-agents.md) | read | Retrieves fake user agents from ScrapeOps. |

### Walmart Browse Result

| Action | Operation | Description |
| --- | --- | --- |
| [Browse Walmart Products](actions/browse-walmart-products.md) | read | Retrieves Walmart browse results from ScrapeOps. |

### Walmart Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Walmart Categories](actions/list-walmart-categories.md) | read | Retrieves Walmart category data from ScrapeOps. |

### Walmart Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Walmart Product](actions/get-walmart-product.md) | read | Retrieves Walmart product data from ScrapeOps. |

### Walmart Product Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Walmart Products](actions/search-walmart-products.md) | read | Retrieves Walmart search results from ScrapeOps. |

### Walmart Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Walmart Reviews](actions/list-walmart-reviews.md) | read | Retrieves Walmart reviews from ScrapeOps. |

### Walmart Shop Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Walmart Shop Results](actions/list-walmart-shop-results.md) | read | Retrieves Walmart shop results from ScrapeOps. |

