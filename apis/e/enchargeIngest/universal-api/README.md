# Encharge Ingest: Universal API

Encharge Ingest sends people updates and event data from your backend into Encharge through the single-endpoint Ingest API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/enchargeIngest/latest
- **Category:** Marketing
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://encharge.io/
- **Vendor API docs:** https://docs.encharge.io/getting-started/connecting-your-app-to-encharge/ingest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Alias Person](actions/alias-person.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enchargeIngest/actions/alias-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": {}
  }
}'
```

## Actions (4)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Send Event](actions/send-event.md) | create |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Alias Person](actions/alias-person.md) | update |  |
| [Group Object](actions/group-object.md) | create |  |
| [Identify Person](actions/identify-person.md) | update |  |

