# <img src="https://images.mindcloud.co/apps/icons/qdrant_1776079839602.png" alt="Qdrant logo" width="28" height="28"> Qdrant: Universal API

Qdrant: Store, search, and manage vector collections

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qdrant/latest
- **Category:** IT Operations / Database
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://qdrant.tech
- **Vendor API docs:** https://api.qdrant.tech/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Collections](actions/list-collections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qdrant/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves all existing collections from Qdrant. |

