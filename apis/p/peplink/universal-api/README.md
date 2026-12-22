# <img src="https://images.mindcloud.co/apps/icons/peplink-icon_1782394158080.png" alt="Peplink logo" width="28" height="28"> Peplink: Universal API

Extend your router’s capabilities and enable outdoor use.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peplink/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Products](actions/list-all-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peplink/actions/list-all-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Check Devices](actions/check-devices.md) | read |  |
| [Create Order](actions/create-order.md) | create |  |
| [Create Order PO File](actions/create-order-po-file.md) | create | Create a customer PO File for an order. |
| [Get Order](actions/get-order.md) | read |  |
| [List All Products](actions/list-all-products.md) | read |  |
| [Search Devices](actions/search-devices.md) | read |  |
| [Update customer PO number](actions/update-customer-po-number.md) | create | Update customer PO number for an order. |

