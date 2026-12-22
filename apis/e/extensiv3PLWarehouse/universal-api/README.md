# <img src="https://images.mindcloud.co/apps/icons/favicon-www-extensiv-com-64x64_1779139446874.png" alt="Extensiv 3PL Warehouse logo" width="28" height="28"> Extensiv 3PL Warehouse: Universal API

Manage Extensiv 3PL Warehouse Manager customers, items, inventory, receivers, purchase orders, orders, shipments, packages, locations, and warehouse reference data through the 3PL Central REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/extensiv3PLWarehouse/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 47
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.extensiv.com/3pl/products/3pl-warehouse-manager
- **Vendor API docs:** https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (47)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create | Creates an access token for Extensiv 3PL Warehouse. |

### Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Adjustment](actions/get-adjustment.md) | read | Retrieves an adjustment from Extensiv 3PL Warehouse. |
| [List Adjustments](actions/list-adjustments.md) | read | Retrieves adjustments from Extensiv 3PL Warehouse. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Extensiv 3PL Warehouse. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Extensiv 3PL Warehouse. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Extensiv 3PL Warehouse. |

### Facility

| Action | Operation | Description |
| --- | --- | --- |
| [List Facilities](actions/list-facilities.md) | read | Retrieves facilities from Extensiv 3PL Warehouse. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory](actions/list-inventory.md) | read | Retrieves inventory from Extensiv 3PL Warehouse. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Item](actions/activate-item.md) | update | Activates an item in Extensiv 3PL Warehouse. |
| [Create Item](actions/create-item.md) | create | Creates a new item for a customer in Extensiv 3PL Warehouse. |
| [Get Item](actions/get-item.md) | read | Retrieves an item for a customer from Extensiv 3PL Warehouse. |
| [Get User](actions/get-user.md) | read | Retrieves a user's information. |
| [List Items](actions/list-items.md) | read | Retrieves items for a customer from Extensiv 3PL Warehouse. |
| [Update Item](actions/update-item.md) | update | Updates an existing item for a customer in Extensiv 3PL Warehouse. |

### Item Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Items](actions/import-items.md) | create | Creates an item import job for a customer in Extensiv 3PL Warehouse. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Allocate Order](actions/allocate-order.md) | update | Allocates an order in Extensiv 3PL Warehouse. |
| [Cancel Order](actions/cancel-order.md) | update | Cancels an order in Extensiv 3PL Warehouse. |
| [Confirm Order](actions/confirm-order.md) | update | Confirms an order in Extensiv 3PL Warehouse. |
| [Confirm Orders](actions/confirm-orders.md) | update | Confirms orders in Extensiv 3PL Warehouse. |
| [Create JTI Shipping Order](actions/create-jti-shipping-order.md) | create |  |
| [Create Order](actions/create-order.md) | create | Creates a new order in Extensiv 3PL Warehouse. |
| [Deallocate Order](actions/deallocate-order.md) | update | Deallocates an order in Extensiv 3PL Warehouse. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Extensiv 3PL Warehouse. |
| [List Order Items](actions/list-order-items.md) | read | Retrieves order Items from Extensiv 3PL Warehouse. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Extensiv 3PL Warehouse. |
| [Update Order Billing Details](actions/update-order-billing-details.md) | update |  |

### Order Fulfillment Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Fulfillment Inventory](actions/get-order-fulfillment-inventory.md) | read | Retrieves fulfillment inventory for an order from Extensiv 3PL Warehouse. |
| [Update Order Fulfillment Inventory](actions/update-order-fulfillment-inventory.md) | update |  |

### Order Package

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Packages](actions/get-order-packages.md) | read | Retrieves packages for an order from Extensiv 3PL Warehouse. |
| [Update Order Packages](actions/update-order-packages.md) | update | Updates packages for an order in Extensiv 3PL Warehouse. |

### Order Routing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Routing](actions/get-order-routing.md) | read | Retrieves routing details for an order from Extensiv 3PL Warehouse. |
| [Update Order Routing](actions/update-order-routing.md) | update | Updates routing details for an order in Extensiv 3PL Warehouse. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Extensiv 3PL Warehouse. |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from Extensiv 3PL Warehouse. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Extensiv 3PL Warehouse. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in Extensiv 3PL Warehouse. |

### Receiver

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Receivers](actions/confirm-receivers.md) | update | Confirms receivers in Extensiv 3PL Warehouse. |
| [Create JTI Expected Receipt](actions/create-jti-expected-receipt.md) | create |  |
| [Create Receiver](actions/create-receiver.md) | create | Creates a new receiver in Extensiv 3PL Warehouse. |
| [Get Receiver](actions/get-receiver.md) | read | Retrieves a receiver from Extensiv 3PL Warehouse. |
| [List Receivers](actions/list-receivers.md) | read | Retrieves receivers from Extensiv 3PL Warehouse. |
| [Update Receiver](actions/update-receiver.md) | update | Updates an existing receiver in Extensiv 3PL Warehouse. |

### Retailer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Retailers](actions/list-customer-retailers.md) | read | Retrieves retailers for a customer from Extensiv 3PL Warehouse. |

### Return

| Action | Operation | Description |
| --- | --- | --- |
| [List Returns](actions/list-returns.md) | read | Retrieves returns from Extensiv 3PL Warehouse. |

### Sku Alias

| Action | Operation | Description |
| --- | --- | --- |
| [List SKU Union Aliases](actions/list-sku-union-aliases.md) | read | Retrieves SKU union aliases for a customer from Extensiv 3PL Warehouse. |

### Stock Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock Details](actions/list-stock-details.md) | read | Retrieves stock details from Extensiv 3PL Warehouse. |

### Stock Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock Summaries](actions/list-stock-summaries.md) | read | Retrieves stock summaries from Extensiv 3PL Warehouse. |

