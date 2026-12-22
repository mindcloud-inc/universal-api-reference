# <img src="https://images.mindcloud.co/apps/icons/mapsly_1775749775738.png" alt="Mapsly logo" width="28" height="28"> Mapsly: Universal API

Mapsly offers write-focused API endpoints for creating, updating, and deleting entity records in Mapsly data sources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mapsly/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mapsly.com
- **Vendor API docs:** https://developer.mapsly.com/docs/api/ZG9jOjc1MTcyMDI-introduction-to-mapsly-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Upsert Record Using GET](actions/upsert-record-using-get.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mapsly/actions/upsert-record-using-get/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity": "string",
    "id": "string"
  }
}'
```

## Actions (6)

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Record Using GET](actions/delete-record-using-get.md) | delete | Deletes a record from Mapsly using GET. |
| [Delete Record Using POST](actions/delete-record-using-post.md) | delete | Deletes a record from Mapsly using POST. |
| [Delete Records](actions/delete-records.md) | delete | Deletes records from Mapsly. |
| [Upsert Record Using GET](actions/upsert-record-using-get.md) | update | Creates or updates a record in Mapsly using GET. |
| [Upsert Record Using POST](actions/upsert-record-using-post.md) | update | Creates or updates a record in Mapsly using POST. |
| [Upsert Records](actions/upsert-records.md) | update | Creates or updates records in Mapsly. |

