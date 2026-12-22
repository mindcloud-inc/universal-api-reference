# Tecsys: Universal API

Search item master records in Tecsys DMS using the itopia web service.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tecsys/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Customers](actions/search-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tecsys/actions/search-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customer": "string"
  }
}'
```

## Actions (4)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Search Customers](actions/search-customers.md) | read |  |

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [Search Items](actions/search-items.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Staging Order](actions/create-or-update-staging-order.md) | create |  |
| [Create Staging Order](actions/new-action1.md) | create |  |

