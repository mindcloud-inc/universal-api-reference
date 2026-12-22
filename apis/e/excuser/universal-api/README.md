# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423700130.png" alt="Excuser logo" width="28" height="28"> Excuser: Universal API

Excuser through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/excuser/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Excuse By ID](actions/fetch-excuse-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/excuser/actions/fetch-excuse-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (5)

### Excuse

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Excuse By ID](actions/fetch-excuse-by-id.md) | read |  |
| [Fetch Random Excuse](actions/fetch-random-excuse.md) | read |  |
| [Fetch Random Excuse By Category](actions/fetch-random-excuse-by-category.md) | read |  |
| [Fetch Random Excuses](actions/fetch-random-excuses.md) | read |  |
| [Fetch Random Excuses By Category](actions/fetch-random-excuses-by-category.md) | read |  |

