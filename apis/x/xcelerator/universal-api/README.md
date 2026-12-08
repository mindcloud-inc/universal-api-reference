# <img src="https://images.mindcloud.co/apps/icons/xcelerator-icon_1782394779094.jpg" alt="Xcelerator logo" width="28" height="28"> Xcelerator: Universal API

The Definitive Delivery Management and Optimization Solution

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xcelerator/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.keysoftwaresystems.com/xcelerator-courier-software/
- **Vendor API docs:** https://linear.app/mindcloud/document/project-details-96ddeacd4215

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Orders](actions/get-all-orders.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-all-orders?connectionId=$CONNECTION_ID&limit=25&offset=0&fromDate=2026-05-07T12%3A00%3A00.000Z&toDate=2026-05-07T12%3A00%3A00.000Z" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (11)

### Other

| Action | Method | Description |
| --- | --- | --- |
| [Create Orders](actions/create-orders.md) | POST |  |
| [Get All Orders](actions/get-all-orders.md) | GET | Get all orders for a given date range (max 7 days) |
| [Get Invoice](actions/get-invoice.md) | GET |  |
| [Get Invoices](actions/get-invoices.md) | GET |  |
| [Get Order](actions/get-order.md) | GET |  |
| [Get Package Types](actions/get-package-types.md) | GET |  |
| [Get Service Types](actions/get-service-types.md) | GET |  |
| [Get Vehicle Types](actions/get-vehicle-types.md) | GET |  |

### Sales Orders

| Action | Method | Description |
| --- | --- | --- |
| [Get Order Image](actions/get-order-image.md) | GET | Get order Image |

### Shipping Label

| Action | Method | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | GET |  |

### Shpping

| Action | Method | Description |
| --- | --- | --- |
| [Get Completed Orders](actions/get-completed-orders.md) | GET | Get all completed orders |

