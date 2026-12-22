# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423559278.png" alt="Disney API logo" width="28" height="28"> Disney API: Universal API

Disney API through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/disneyAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Character](actions/get-character.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/disneyAPI/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (2)

### Character

| Action | Operation | Description |
| --- | --- | --- |
| [Get Character](actions/get-character.md) | read |  |
| [List Characters](actions/list-characters.md) | read |  |

