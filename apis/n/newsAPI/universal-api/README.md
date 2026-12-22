# <img src="https://images.mindcloud.co/apps/icons/news-api_1776114017603.png" alt="News API logo" width="28" height="28"> News API: Universal API

Search breaking news headlines, source metadata, and historical articles from News API's REST endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/newsAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://newsapi.org
- **Vendor API docs:** https://newsapi.org/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sources](actions/list-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsAPI/actions/list-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves top-headline news sources from News API. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Headlines](actions/list-top-headlines.md) | read | Finds top headlines in News API by country, category, or source. |
| [Search Everything](actions/search-everything.md) | read | Finds articles in News API by keyword or phrase. |

