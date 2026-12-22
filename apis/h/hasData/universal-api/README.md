# <img src="https://images.mindcloud.co/apps/icons/has-data_1773852149000.png" alt="HasData logo" width="28" height="28"> HasData: Universal API

Extract, monitor, and enrich web data across search and marketplace sites

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hasData/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hasdata.com
- **Vendor API docs:** https://docs.hasdata.com/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Scrape Job](actions/get-batch-scrape-job.md) | read | Retrieves a batch scrape job from HasData. |
| [Submit Batch Scrape Job](actions/submit-batch-scrape-job.md) | read | Submits a batch web scrape job to HasData. |

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Batch Scrape Results](actions/list-batch-scrape-results.md) | read | Retrieves results for a HasData batch scrape job. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Shopify Collections](actions/list-shopify-collections.md) | read | Retrieves Shopify collections from HasData. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Events](actions/search-google-events.md) | read | Retrieves Google Events results from HasData. |

### Flight

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Flights](actions/search-google-flights.md) | read | Retrieves Google Flights results from HasData. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Images](actions/search-google-images.md) | read | Retrieves Google Images results from HasData. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indeed Job](actions/get-indeed-job.md) | read | Retrieves an Indeed job from HasData. |

### Job Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Search Indeed Listings](actions/search-indeed-listings.md) | read | Retrieves Indeed listings from HasData. |

### Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Search Airbnb Listings](actions/search-airbnb-listings.md) | read | Retrieves Airbnb listings from HasData. |
| [Search Redfin Listings](actions/search-redfin-listings.md) | read | Retrieves Redfin listings from HasData. |
| [Search Zillow Listings](actions/search-zillow-listings.md) | read | Retrieves Zillow listings from HasData. |

### News Item

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google News](actions/search-google-news.md) | read | Retrieves Google News results from HasData. |

### Place

| Action | Operation | Description |
| --- | --- | --- |
| [Get Yelp Place](actions/get-yelp-place.md) | read | Retrieves a Yelp place from HasData. |
| [Search Google Maps](actions/search-google-maps.md) | read | Retrieves Google Maps search results from HasData. |
| [Search Yelp Places](actions/search-yelp-places.md) | read | Retrieves Yelp place results from HasData. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Shopify Products](actions/list-shopify-products.md) | read | Retrieves Shopify products from HasData. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Get Airbnb Property](actions/get-airbnb-property.md) | read | Retrieves an Airbnb property from HasData. |
| [Get Redfin Property](actions/get-redfin-property.md) | read | Retrieves a Redfin property from HasData. |
| [Get Zillow Property](actions/get-zillow-property.md) | read | Retrieves a Zillow property from HasData. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Maps Reviews](actions/list-google-maps-reviews.md) | read | Retrieves Google Maps reviews from HasData. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google SERP](actions/search-google-serp.md) | read | Retrieves Google SERP results from HasData. |
| [Search Google SERP Light](actions/search-google-serp-light.md) | read | Retrieves Google SERP Light results from HasData. |

### Trend

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Trends](actions/search-google-trends.md) | read | Retrieves Google Trends results from HasData. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves HasData usage and concurrency details. |

### Web Page

| Action | Operation | Description |
| --- | --- | --- |
| [Scrape Web Page](actions/scrape-web-page.md) | read | Retrieves scraped web page data from HasData. |

