# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423607365.png" alt="Insult API logo" width="28" height="28"> Insult API: Universal API

Insult API through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/insultAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Adjective](actions/get-adjective.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-adjective/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Adjective

| Action | Operation | Description |
| --- | --- | --- |
| [Get Adjective](actions/get-adjective.md) | read |  |
| [Get Adjective HTML](actions/get-adjective-html.md) | read |  |
| [Get Adjective JSON](actions/get-adjective-json.md) | read |  |

### Insult

| Action | Operation | Description |
| --- | --- | --- |
| [Get Insult](actions/get-insult.md) | read |  |
| [Get Insult HTML](actions/get-insult-html.md) | read |  |
| [Get Insult JSON](actions/get-insult-json.md) | read |  |

