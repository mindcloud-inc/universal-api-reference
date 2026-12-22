# <img src="https://images.mindcloud.co/apps/icons/serp-api_1774539354166.png" alt="SerpApi logo" width="28" height="28"> SerpApi: Universal API

SerpApi provides structured search engine results and related search APIs across Google, Bing, Amazon, YouTube, and other supported engines.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/serpApi/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://serpapi.com
- **Vendor API docs:** https://serpapi.com/search-engine-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Google](actions/search-google.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Ai Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google AI Mode](actions/search-google-ai-mode.md) | read | Retrieves Google AI Mode results from SerpApi. |
| [Search Google AI Overview](actions/search-google-ai-overview.md) | read | Retrieves Google AI Overview results from SerpApi. |

### Event Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Events](actions/search-google-events.md) | read | Retrieves Google event results from SerpApi. |

### Finance Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Finance](actions/search-google-finance.md) | read | Retrieves Google Finance results from SerpApi. |

### Forum Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Forums](actions/search-google-forums.md) | read | Retrieves Google forum results from SerpApi. |

### Image Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Bing Images](actions/search-bing-images.md) | read | Retrieves Bing image results from SerpApi. |
| [Search Google Images](actions/search-google-images.md) | read | Retrieves Google image results from SerpApi. |

### Job Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Jobs](actions/search-google-jobs.md) | read | Retrieves Google job results from SerpApi. |

### Local Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Local](actions/search-google-local.md) | read | Retrieves Google local results from SerpApi. |

### Map Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Maps](actions/search-google-maps.md) | read | Retrieves Google Maps results from SerpApi. |

### News Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google News](actions/search-google-news.md) | read | Retrieves Google News results from SerpApi. |

### Patent Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Patents](actions/search-google-patents.md) | read | Retrieves Google patent results from SerpApi. |

### Product Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Shopping](actions/search-google-shopping.md) | read | Retrieves Google Shopping results from SerpApi. |

### Scholar Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Scholar](actions/search-google-scholar.md) | read | Retrieves Google Scholar results from SerpApi. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Bing Web](actions/search-bing-web.md) | read | Retrieves Bing web search results from SerpApi. |
| [Search DuckDuckGo Light](actions/search-duckduckgo-light.md) | read | Retrieves DuckDuckGo Light search results from SerpApi. |
| [Search DuckDuckGo Web](actions/search-duckduckgo-web.md) | read | Retrieves DuckDuckGo web search results from SerpApi. |
| [Search Google](actions/search-google.md) | read | Retrieves Google search results from SerpApi. |
| [Search Google Light](actions/search-google-light.md) | read | Retrieves Google Light search results from SerpApi. |
| [Search Yahoo Web](actions/search-yahoo-web.md) | read | Retrieves Yahoo web search results from SerpApi. |

### Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Google](actions/autocomplete-google.md) | read | Retrieves Google autocomplete suggestions from SerpApi. |

### Trend Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Trends](actions/search-google-trends.md) | read | Retrieves Google Trends results from SerpApi. |

### Video Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Google Videos](actions/search-google-videos.md) | read | Retrieves Google video results from SerpApi. |
| [Search YouTube](actions/search-youtube.md) | read | Retrieves YouTube search results from SerpApi. |

