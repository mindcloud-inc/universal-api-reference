# Tecsys: Universal API

Search item master records in Tecsys DMS using the itopia web service.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tecsys/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Customers](actions/search-customers.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/tecsys/latest/actions/search-customers?connectionId=$CONNECTION_ID&customer=string" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (4)

### Customers

| Action | Method | Description |
| --- | --- | --- |
| [Search Customers](actions/search-customers.md) | GET |  |

### Inventory Items

| Action | Method | Description |
| --- | --- | --- |
| [Search Items](actions/search-items.md) | GET |  |

### Orders

| Action | Method | Description |
| --- | --- | --- |
| [Create or Update Staging Order](actions/create-or-update-staging-order.md) | POST |  |
| [Create Staging Order](actions/new-action1.md) | POST |  |

