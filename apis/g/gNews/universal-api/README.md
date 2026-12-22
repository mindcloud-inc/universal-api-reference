# <img src="https://images.mindcloud.co/apps/icons/g-news_1776794822206.png" alt="GNews logo" width="28" height="28"> GNews: Universal API

Search news articles and track top headlines

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gNews/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gnews.io
- **Vendor API docs:** https://docs.gnews.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Top Headlines](actions/list-top-headlines.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gNews/actions/list-top-headlines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (2)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Headlines](actions/list-top-headlines.md) | read | Retrieves current top news headlines from GNews. |
| [Search Articles](actions/search-articles.md) | read | Searches GNews for news articles by keyword. |

