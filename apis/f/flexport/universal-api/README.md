# <img src="https://images.mindcloud.co/apps/icons/flexport-icon_1776719782973.png" alt="Flexport logo" width="28" height="28"> Flexport: Universal API

Flexport is a logistics platform for managing shipments, bookings, purchase orders, products, invoices, documents, customs data, and network resources through Flexport's public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flexport/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.flexport.com
- **Vendor API docs:** https://apidocs.flexport.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Shipments](actions/list-shipments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexport/actions/list-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from your Flexport account. |
| [Retrieve Booking](actions/retrieve-booking.md) | read | Retrieves a booking from your Flexport account. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Flexport. |
| [List Products](actions/list-products.md) | read | Retrieves products for a client from Flexport. |
| [Retrieve Product](actions/retrieve-product.md) | read | Retrieves a product from your Flexport account. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Flexport. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [List Containers](actions/list-containers.md) | read | Retrieves containers from your Flexport account. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from your Flexport account. |
| [Retrieve Container](actions/retrieve-container.md) | read | Retrieves a container from your Flexport account. |
| [Retrieve Shipment](actions/retrieve-shipment.md) | read | Retrieves a shipment from your Flexport account. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in Flexport. |

