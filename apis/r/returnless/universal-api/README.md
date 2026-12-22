# <img src="https://images.mindcloud.co/apps/icons/returnless_1775143532434.png" alt="Returnless logo" width="28" height="28"> Returnless: Universal API

Returnless REST API for operational return management, customers, shipments, products, and related support workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/returnless/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.returnless.com/
- **Vendor API docs:** https://docs.returnless.com/docs/api-rest-reference/64548cf9032b4

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/returnless/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account from Returnless. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Returnless. |
| [List Customer Addresses](actions/list-customer-addresses.md) | read | Retrieves customer addresses from Returnless. |
| [List Customer Groups](actions/list-customer-groups.md) | read | Retrieves customer groups from Returnless. |
| [List Customer Return Orders](actions/list-customer-return-orders.md) | read | Retrieves customer return orders from Returnless. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Returnless. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Returnless. |
| [List Products](actions/list-products.md) | read | Retrieves products from Returnless. |

### Return Order

| Action | Operation | Description |
| --- | --- | --- |
| [Add Return Order Item](actions/add-return-order-item.md) | update | Adds an item to a return order in Returnless. |
| [Add Return Order Note](actions/add-return-order-note.md) | update | Adds a note to a return order in Returnless. |
| [Add Return Order Shipment](actions/add-return-order-shipment.md) | update | Adds a shipment to a return order in Returnless. |
| [Approve Return Order](actions/approve-return-order.md) | update | Approves a return order in Returnless. |
| [Attach Return Order Tags](actions/attach-return-order-tags.md) | update | Attaches tags to a return order in Returnless. |
| [Create Return Order](actions/create-return-order.md) | create | Creates a new return order in Returnless. |
| [Detach Return Order Tags](actions/detach-return-order-tags.md) | delete | Detaches tags from a return order in Returnless. |
| [Get Return Order](actions/get-return-order.md) | read | Retrieves a return order from Returnless. |
| [List Return Order Items](actions/list-return-order-items.md) | read | Retrieves return order items from Returnless. |
| [List Return Order Metadata](actions/list-return-order-metadata.md) | read | Retrieves return order metadata from Returnless. |
| [List Return Order Notes](actions/list-return-order-notes.md) | read | Retrieves return order notes from Returnless. |
| [List Return Order Shipments](actions/list-return-order-shipments.md) | read | Retrieves return order shipments from Returnless. |
| [List Return Order Tags](actions/list-return-order-tags.md) | read | Retrieves return order tags from Returnless. |
| [List Return Orders](actions/list-return-orders.md) | read | Retrieves return orders from Returnless. |
| [Reject Return Order](actions/reject-return-order.md) | update | Rejects a return order in Returnless. |
| [Update Return Order Metadata](actions/update-return-order-metadata.md) | update | Updates return order metadata in Returnless. |
| [Update Return Order Status](actions/update-return-order-status.md) | update | Updates a return order status in Returnless. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Returnless. |
| [List Sales Order Items](actions/list-sales-order-items.md) | read | Retrieves sales order items from Returnless. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from Returnless. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Returnless. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Returnless. |

