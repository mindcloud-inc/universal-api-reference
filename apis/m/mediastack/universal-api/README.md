# <img src="https://images.mindcloud.co/apps/icons/mediastack-icon_1777560228217.png" alt="Mediastack logo" width="28" height="28"> Mediastack: Universal API

Access worldwide live and historical news articles and news-source metadata from Mediastack's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mediastack/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mediastack.com
- **Vendor API docs:** https://mediastack.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search News](actions/search-news.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (3)

### News Article

| Action | Operation | Description |
| --- | --- | --- |
| [Search Historical News](actions/search-historical-news.md) | read | Finds historical news articles in Mediastack. |
| [Search News](actions/search-news.md) | read | Finds news articles in Mediastack. |

### News Source

| Action | Operation | Description |
| --- | --- | --- |
| [Search News Sources](actions/search-news-sources.md) | read | Finds news sources in Mediastack. |

