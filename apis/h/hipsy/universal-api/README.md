# <img src="https://images.mindcloud.co/apps/icons/hipsy_1774376978389.png" alt="Hipsy logo" width="28" height="28"> Hipsy: Universal API

Manage Hipsy organisations, events, and ticket orders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hipsy/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hipsy.nl
- **Vendor API docs:** https://docs.hipsy.nl/api-reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organisations](actions/list-organisations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hipsy/actions/list-organisations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from a Hipsy organisation. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from a Hipsy organisation. |

### Organisation

| Action | Operation | Description |
| --- | --- | --- |
| [List Organisations](actions/list-organisations.md) | read | Retrieves organisations from Hipsy. |

