# <img src="https://images.mindcloud.co/apps/icons/news-dataio_1776872255005.png" alt="NewsData.io logo" width="28" height="28"> NewsData.io: Universal API

NewsData.io provides real-time, historical, crypto, market, and source-metadata news APIs backed by a single API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/newsDataio/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://newsdata.io
- **Vendor API docs:** https://newsdata.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Latest News](actions/list-latest-news.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/list-latest-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Archived News Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Archived News](actions/list-archived-news.md) | read |  |

### Crypto News Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Crypto News](actions/list-crypto-news.md) | read |  |

### Crypto News Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Crypto News](actions/count-crypto-news.md) | read |  |

### Market News Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Market News](actions/list-market-news.md) | read |  |

### Market News Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Market News](actions/count-market-news.md) | read |  |

### News Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Latest News](actions/list-latest-news.md) | read |  |

### News Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Archived News](actions/count-archived-news.md) | read |  |

### News Source

| Action | Operation | Description |
| --- | --- | --- |
| [List News Sources](actions/list-news-sources.md) | read |  |

