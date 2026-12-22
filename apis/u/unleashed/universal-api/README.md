# <img src="https://images.mindcloud.co/apps/icons/unleashed_1775770826916.png" alt="Unleashed logo" width="28" height="28"> Unleashed: Universal API

Manage inventory, products, customers, orders, and warehouses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unleashed/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.unleashedsoftware.com
- **Vendor API docs:** https://apidocs.unleashedsoftware.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unleashed/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Unleashed. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from your Unleashed customer directory. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from your Unleashed customer directory. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Unleashed. |

### Customer Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Contacts](actions/list-customer-contacts.md) | read | Retrieves customer contacts from Unleashed by customer. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Unleashed. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from your Unleashed inventory catalog. |
| [List Products](actions/list-products.md) | read | Retrieves products from your Unleashed inventory catalog. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Unleashed. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Unleashed. |
| [Delete Purchase Order](actions/delete-purchase-order.md) | delete | Deletes an existing purchase order from Unleashed. |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from your Unleashed account. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from your Unleashed account. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in Unleashed. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a new sales order in Unleashed. |
| [Delete Sales Order](actions/delete-sales-order.md) | delete | Deletes an existing sales order from Unleashed. |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from your Unleashed account. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from your Unleashed account. |
| [Update Sales Order](actions/update-sales-order.md) | update | Updates an existing sales order in Unleashed. |

### Sales Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Shipment](actions/create-sales-shipment.md) | create | Creates a new sales shipment in Unleashed. |
| [Delete Sales Shipment](actions/delete-sales-shipment.md) | delete | Deletes an existing sales shipment from Unleashed. |
| [Get Sales Shipment](actions/get-sales-shipment.md) | read | Retrieves a sales shipment from your Unleashed account. |
| [List Sales Shipments](actions/list-sales-shipments.md) | read | Retrieves sales shipments from your Unleashed account. |
| [Update Sales Shipment](actions/update-sales-shipment.md) | update | Updates an existing sales shipment in Unleashed. |

### Stock On Hand

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock On Hand](actions/list-stock-on-hand.md) | read | Retrieves stock-on-hand records from your Unleashed account. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from your Unleashed supplier directory. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from your Unleashed account. |

