# <img src="https://images.mindcloud.co/apps/icons/xps-ship-icon_1776714454329.png" alt="XPS Ship logo" width="28" height="28"> XPS Ship: Universal API

XPS Ship is an eCommerce shipping API for retrieving services and quotes, managing eCommerce orders, retrieving shipment and label data, searching shipments, and managing order tags.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xPSShip/latest
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xpsship.com
- **Vendor API docs:** https://xpsshipper.com/restapi/docs/v1-ecommerce/endpoints/overview/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Services](actions/list-services.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Integrated Quoting Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrated Quoting Options](actions/list-integrated-quoting-options.md) | read | Retrieves integrated quoting options from XPS Ship. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from XPS Ship. |
| [Put Order](actions/put-order.md) | update | Creates or updates an order in XPS Ship. |

### Order Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Tags](actions/list-order-tags.md) | read | Retrieves order tags from XPS Ship. |

### Order Tag Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Tags to Order](actions/assign-tags-to-order.md) | update | Assigns tags to an order in XPS Ship. |
| [Unassign Tags from Order](actions/unassign-tags-from-order.md) | update | Unassigns tags from an order in XPS Ship. |

### Request For Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a shipping quote in XPS Ship. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves shipping services from XPS Ship. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Shipment](actions/retrieve-shipment.md) | read | Retrieves a shipment from XPS Ship. |
| [Retrieve Shipments](actions/retrieve-shipments.md) | read | Retrieves shipments from XPS Ship. |
| [Search Shipments](actions/search-shipments.md) | read | Finds booked shipments in XPS Ship by keyword. |

### Shipping Label

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Shipping Label](actions/retrieve-shipping-label.md) | read | Retrieves a shipping label from XPS Ship. |

