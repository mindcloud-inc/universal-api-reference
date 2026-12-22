# <img src="https://images.mindcloud.co/apps/icons/evil_1785427022391.png" alt="Evil Insult logo" width="28" height="28"> Evil Insult: Universal API

Generate intentionally insulting/offensive phrases in a selected supported language and response format.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/evilInsult/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://evilinsult.com/
- **Vendor API docs:** https://evilinsult.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Insult (JSON)](actions/generate-insult-json.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evilInsult/actions/generate-insult-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Insult (JSON)](actions/generate-insult-json.md) | read |  |
| [Generate Insult (Text)](actions/generate-insult-text.md) | read |  |
| [Generate Insult (XML)](actions/generate-insult-xml.md) | read |  |

