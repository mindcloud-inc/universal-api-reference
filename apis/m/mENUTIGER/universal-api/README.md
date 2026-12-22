# <img src="https://images.mindcloud.co/apps/icons/favicon_1775068989696.png" alt="MENU TIGER logo" width="28" height="28"> MENU TIGER: Universal API

Access MENU TIGER Zapier integration data such as restaurant status, orders, and customers using a MENU TIGER developer API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mENUTIGER/latest
- **Category:** Commerce
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.menutiger.com/
- **Vendor API docs:** https://menutiger.helpscoutdocs.com/article/41-how-to-integrate-zapier-to-menu-tiger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Integration Status](actions/get-integration-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mENUTIGER/actions/get-integration-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Status](actions/get-integration-status.md) | read |  |

