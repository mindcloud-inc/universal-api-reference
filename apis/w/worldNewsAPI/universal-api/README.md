# <img src="https://images.mindcloud.co/apps/icons/world-news-api-icon-square_1776182663099.png" alt="World News API logo" width="28" height="28"> World News API: Universal API

Access World News API for real-time and historical news search, top headlines, front pages, source discovery, article extraction, and geolocation utilities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/worldNewsAPI/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://worldnewsapi.com
- **Vendor API docs:** https://worldnewsapi.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search News](actions/search-news.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/search-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Search News Sources](actions/search-news-sources.md) | read | Finds news sources in World News API by filter criteria. |
| [Suggest News Source](actions/suggest-news-source.md) | create | Creates a news source suggestion in World News API. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Extract News](actions/extract-news.md) | read | Extracts a news article from a URL using World News API. |
| [Extract News Links](actions/extract-news-links.md) | read | Extracts news article links from a website using World News API. |
| [Get Geo Coordinates](actions/get-geo-coordinates.md) | read | Retrieves geo coordinates for a location from World News API. |
| [Retrieve Front Page](actions/retrieve-front-page.md) | read | Retrieves a newspaper front page from World News API. |
| [Retrieve News](actions/retrieve-news.md) | read | Retrieves news articles from World News API by ID. |
| [Search News](actions/search-news.md) | read | Finds news articles in World News API by filter criteria. |
| [Top News](actions/top-news.md) | read | Retrieves top news headlines from World News API. |
| [Website to RSS Feed](actions/website-to-rss-feed.md) | read | Converts a website to an RSS feed using World News API. |

