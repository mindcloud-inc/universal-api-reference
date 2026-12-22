# <img src="https://images.mindcloud.co/apps/icons/scraping-dog_1775756940944.png" alt="ScrapingDog logo" width="28" height="28"> ScrapingDog: Universal API

ScrapingDog helps agents scrape webpages, search SERPs, and extract structured results across Google, Maps, News, Scholar, Amazon, YouTube, and other supported search surfaces.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scrapingDog/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scrapingdog.com/
- **Vendor API docs:** https://docs.scrapingdog.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from ScrapingDog. |

### Ai Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google AI Overview](actions/get-google-ai-overview.md) | read | Retrieves Google AI Overview results through ScrapingDog. |

### Ai Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google AI Mode](actions/get-google-ai-mode.md) | read | Retrieves Google AI Mode results through ScrapingDog. |

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Scholar Author](actions/get-google-scholar-author.md) | read | Retrieves Google Scholar author details through ScrapingDog. |

### Citation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Scholar Author Citation](actions/get-google-scholar-author-citation.md) | read | Retrieves Google Scholar author citations through ScrapingDog. |
| [Get Google Scholar Citation Formats](actions/get-google-scholar-citation-formats.md) | read | Retrieves Google Scholar citation formats through ScrapingDog. |

### Finance Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Finance](actions/get-google-finance.md) | read | Retrieves Google Finance data through ScrapingDog. |

### Flight

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Flights](actions/search-google-flights.md) | read | Retrieves Google Flights search results through ScrapingDog. |

### Headline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google News Headlines](actions/get-google-news-headlines.md) | read | Retrieves Google News headlines through ScrapingDog. |

### Hotel

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Hotels](actions/search-google-hotels.md) | read | Retrieves Google Hotels search results through ScrapingDog. |

### Image Match

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Lens](actions/search-google-lens.md) | read | Retrieves Google Lens results through ScrapingDog. |

### Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Images](actions/search-google-images.md) | read | Retrieves Google Images search results through ScrapingDog. |

### Job Posting

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Jobs](actions/search-google-jobs.md) | read | Retrieves Google Jobs search results through ScrapingDog. |

### News Article

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google News](actions/search-google-news.md) | read | Retrieves Google News search results through ScrapingDog. |

### Photo

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Maps Photos](actions/list-google-maps-photos.md) | read | Retrieves Google Maps photos through ScrapingDog. |

### Place

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Maps Place Details](actions/get-google-maps-place-details.md) | read | Retrieves Google Maps place details through ScrapingDog. |
| [Search Google Local](actions/search-google-local.md) | read | Retrieves Google Local search results through ScrapingDog. |
| [Search Google Maps](actions/search-google-maps.md) | read | Retrieves Google Maps search results through ScrapingDog. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Maps Posts](actions/list-google-maps-posts.md) | read | Retrieves Google Maps posts through ScrapingDog. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Amazon Product](actions/get-amazon-product.md) | read | Retrieves Amazon product details through ScrapingDog. |
| [Get Google Product](actions/get-google-product.md) | read | Retrieves Google product details through ScrapingDog. |
| [Search Amazon](actions/search-amazon.md) | read | Retrieves Amazon search results through ScrapingDog. |
| [Search Google Shopping](actions/search-google-shopping.md) | read | Retrieves Google Shopping search results through ScrapingDog. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Amazon Reviews](actions/list-amazon-reviews.md) | read | Retrieves Amazon product reviews through ScrapingDog. |
| [List Google Maps Reviews](actions/list-google-maps-reviews.md) | read | Retrieves Google Maps reviews through ScrapingDog. |

### Scholar Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Scholar Profiles](actions/search-google-scholar-profiles.md) | read | Retrieves Google Scholar profiles through ScrapingDog. |

### Scholar Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Scholar](actions/search-google-scholar.md) | read | Retrieves Google Scholar search results through ScrapingDog. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Screenshot](actions/capture-screenshot.md) | read | Captures a webpage screenshot through ScrapingDog. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run Universal Search](actions/run-universal-search.md) | read | Retrieves universal search results through ScrapingDog. |
| [Search Bing](actions/search-bing.md) | read | Retrieves Bing search results through ScrapingDog. |
| [Search DuckDuckGo](actions/search-duck-duck-go.md) | read | Retrieves DuckDuckGo search results through ScrapingDog. |
| [Search Google](actions/search-google.md) | read | Retrieves Google search results through ScrapingDog. |

### Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Google](actions/autocomplete-google.md) | read | Retrieves Google autocomplete suggestions through ScrapingDog. |
| [Autocomplete Google Trends](actions/autocomplete-google-trends.md) | read | Retrieves Google Trends autocomplete suggestions through ScrapingDog. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Transcripts](actions/get-you-tube-transcripts.md) | read | Retrieves YouTube transcripts through ScrapingDog. |

### Trend

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Trends Trending Now](actions/list-google-trends-trending-now.md) | read | Retrieves trending-now topics from Google Trends through ScrapingDog. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Search YouTube](actions/search-you-tube.md) | read | Retrieves YouTube search results through ScrapingDog. |

### Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Videos](actions/search-google-videos.md) | read | Retrieves Google Videos search results through ScrapingDog. |

### Web Page

| Action | Operation | Description |
| --- | --- | --- |
| [Post Through Scrape](actions/post-through-scrape.md) | read | Sends a POST request through ScrapingDog. |
| [Scrape Web Page](actions/scrape-web-page.md) | read | Retrieves webpage content through ScrapingDog. |

