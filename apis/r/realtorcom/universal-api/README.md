# <img src="https://images.mindcloud.co/apps/icons/realtor-dot-com-icon_1777931014562.png" alt="Realtor.com logo" width="28" height="28"> Realtor.com: Universal API

Access Realtor.com/Move ListHub publisher listing data through the official ListHub Syndication API for property import, listing lookup, metadata, and sync workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/realtorcom/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.realtor.com/
- **Vendor API docs:** https://www.listhub.com/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Properties](actions/list-properties.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realtorcom/actions/list-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metadata](actions/get-metadata.md) | read |  |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Get Property](actions/get-property.md) | read |  |
| [List Properties](actions/list-properties.md) | read |  |

### Property Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Sync Properties](actions/sync-properties.md) | read |  |

