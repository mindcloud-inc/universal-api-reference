# <img src="https://images.mindcloud.co/apps/icons/xcelerator-icon_1782394779094.jpg" alt="Xcelerator logo" width="28" height="28"> Xcelerator: Universal API

The Definitive Delivery Management and Optimization Solution

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xcelerator/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.keysoftwaresystems.com/xcelerator-courier-software/
- **Vendor API docs:** https://linear.app/mindcloud/document/project-details-96ddeacd4215

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Orders](actions/get-all-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-all-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "2026-05-07T12:00:00.000Z",
    "toDate": "2026-05-07T12:00:00.000Z"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Orders](actions/create-orders.md) | create |  |
| [Get All Orders](actions/get-all-orders.md) | read | Get all orders for a given date range (max 7 days) |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [Get Invoices](actions/get-invoices.md) | read |  |
| [Get Order](actions/get-order.md) | read |  |
| [Get Package Types](actions/get-package-types.md) | read |  |
| [Get Service Types](actions/get-service-types.md) | read |  |
| [Get Vehicle Types](actions/get-vehicle-types.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Image](actions/get-order-image.md) | read | Get order Image |

### Shipping Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | read |  |

### Shpping

| Action | Operation | Description |
| --- | --- | --- |
| [Get Completed Orders](actions/get-completed-orders.md) | read | Get all completed orders |

