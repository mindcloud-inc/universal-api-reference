# <img src="https://images.mindcloud.co/apps/icons/adalo_1773262932591.png" alt="Adalo logo" width="28" height="28"> Adalo: Universal API

Manage Adalo app data and send push notifications

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/adalo/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.adalo.com
- **Vendor API docs:** https://help.adalo.com/integrations/the-adalo-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Collection Records](actions/list-collection-records.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adalo/actions/list-collection-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "collectionId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (1)

### Collection Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Collection Records](actions/list-collection-records.md) | read | Retrieves records from a specific Adalo collection. |

