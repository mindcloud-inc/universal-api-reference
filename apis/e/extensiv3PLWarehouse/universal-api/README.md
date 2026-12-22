# <img src="https://images.mindcloud.co/apps/icons/favicon-www-extensiv-com-64x64_1779139446874.png" alt="Extensiv 3PL Warehouse logo" width="28" height="28"> Extensiv 3PL Warehouse: Universal API

Manage Extensiv 3PL Warehouse Manager customers, items, inventory, receivers, purchase orders, orders, shipments, packages, locations, and warehouse reference data through the 3PL Central REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/extensiv3PLWarehouse/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 47
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.extensiv.com/3pl/products/3pl-warehouse-manager
- **Vendor API docs:** https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/extensiv3PLWarehouse/latest/actions/list-customers?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (47)

### Access Tokens

| Action | Method | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | POST | Creates an access token for Extensiv 3PL Warehouse. |

### Adjustment

| Action | Method | Description |
| --- | --- | --- |
| [Get Adjustment](actions/get-adjustment.md) | GET | Retrieves an adjustment from Extensiv 3PL Warehouse. |
| [List Adjustments](actions/list-adjustments.md) | GET | Retrieves adjustments from Extensiv 3PL Warehouse. |

### Customer

| Action | Method | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | POST | Creates a new customer in Extensiv 3PL Warehouse. |
| [Get Customer](actions/get-customer.md) | GET | Retrieves a customer from Extensiv 3PL Warehouse. |
| [List Customers](actions/list-customers.md) | GET | Retrieves customers from Extensiv 3PL Warehouse. |

### Facility

| Action | Method | Description |
| --- | --- | --- |
| [List Facilities](actions/list-facilities.md) | GET | Retrieves facilities from Extensiv 3PL Warehouse. |

### Inventory

| Action | Method | Description |
| --- | --- | --- |
| [List Inventory](actions/list-inventory.md) | GET | Retrieves inventory from Extensiv 3PL Warehouse. |

### Item

| Action | Method | Description |
| --- | --- | --- |
| [Activate Item](actions/activate-item.md) | PUT | Activates an item in Extensiv 3PL Warehouse. |
| [Create Item](actions/create-item.md) | POST | Creates a new item for a customer in Extensiv 3PL Warehouse. |
| [Get Item](actions/get-item.md) | GET | Retrieves an item for a customer from Extensiv 3PL Warehouse. |
| [Get User](actions/get-user.md) | GET | Retrieves a user's information. |
| [List Items](actions/list-items.md) | GET | Retrieves items for a customer from Extensiv 3PL Warehouse. |
| [Update Item](actions/update-item.md) | PUT | Updates an existing item for a customer in Extensiv 3PL Warehouse. |

### Item Import

| Action | Method | Description |
| --- | --- | --- |
| [Import Items](actions/import-items.md) | POST | Creates an item import job for a customer in Extensiv 3PL Warehouse. |

### Order

| Action | Method | Description |
| --- | --- | --- |
| [Allocate Order](actions/allocate-order.md) | PUT | Allocates an order in Extensiv 3PL Warehouse. |
| [Cancel Order](actions/cancel-order.md) | PUT | Cancels an order in Extensiv 3PL Warehouse. |
| [Confirm Order](actions/confirm-order.md) | PUT | Confirms an order in Extensiv 3PL Warehouse. |
| [Confirm Orders](actions/confirm-orders.md) | PUT | Confirms orders in Extensiv 3PL Warehouse. |
| [Create JTI Shipping Order](actions/create-jti-shipping-order.md) | POST |  |
| [Create Order](actions/create-order.md) | POST | Creates a new order in Extensiv 3PL Warehouse. |
| [Deallocate Order](actions/deallocate-order.md) | PUT | Deallocates an order in Extensiv 3PL Warehouse. |
| [Get Order](actions/get-order.md) | GET | Retrieves an order from Extensiv 3PL Warehouse. |
| [List Order Items](actions/list-order-items.md) | GET | Retrieves order Items from Extensiv 3PL Warehouse. |
| [List Orders](actions/list-orders.md) | GET | Retrieves orders from Extensiv 3PL Warehouse. |
| [Update Order Billing Details](actions/update-order-billing-details.md) | PUT |  |

### Order Fulfillment Inventory

| Action | Method | Description |
| --- | --- | --- |
| [Get Order Fulfillment Inventory](actions/get-order-fulfillment-inventory.md) | GET | Retrieves fulfillment inventory for an order from Extensiv 3PL Warehouse. |
| [Update Order Fulfillment Inventory](actions/update-order-fulfillment-inventory.md) | PUT |  |

### Order Package

| Action | Method | Description |
| --- | --- | --- |
| [Get Order Packages](actions/get-order-packages.md) | GET | Retrieves packages for an order from Extensiv 3PL Warehouse. |
| [Update Order Packages](actions/update-order-packages.md) | PUT | Updates packages for an order in Extensiv 3PL Warehouse. |

### Order Routing

| Action | Method | Description |
| --- | --- | --- |
| [Get Order Routing](actions/get-order-routing.md) | GET | Retrieves routing details for an order from Extensiv 3PL Warehouse. |
| [Update Order Routing](actions/update-order-routing.md) | PUT | Updates routing details for an order in Extensiv 3PL Warehouse. |

### Purchase Order

| Action | Method | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | POST | Creates a new purchase order in Extensiv 3PL Warehouse. |
| [Get Purchase Order](actions/get-purchase-order.md) | GET | Retrieves a purchase order from Extensiv 3PL Warehouse. |
| [List Purchase Orders](actions/list-purchase-orders.md) | GET | Retrieves purchase orders from Extensiv 3PL Warehouse. |
| [Update Purchase Order](actions/update-purchase-order.md) | PUT | Updates an existing purchase order in Extensiv 3PL Warehouse. |

### Receiver

| Action | Method | Description |
| --- | --- | --- |
| [Confirm Receivers](actions/confirm-receivers.md) | PUT | Confirms receivers in Extensiv 3PL Warehouse. |
| [Create JTI Expected Receipt](actions/create-jti-expected-receipt.md) | POST |  |
| [Create Receiver](actions/create-receiver.md) | POST | Creates a new receiver in Extensiv 3PL Warehouse. |
| [Get Receiver](actions/get-receiver.md) | GET | Retrieves a receiver from Extensiv 3PL Warehouse. |
| [List Receivers](actions/list-receivers.md) | GET | Retrieves receivers from Extensiv 3PL Warehouse. |
| [Update Receiver](actions/update-receiver.md) | PUT | Updates an existing receiver in Extensiv 3PL Warehouse. |

### Retailer

| Action | Method | Description |
| --- | --- | --- |
| [List Customer Retailers](actions/list-customer-retailers.md) | GET | Retrieves retailers for a customer from Extensiv 3PL Warehouse. |

### Return

| Action | Method | Description |
| --- | --- | --- |
| [List Returns](actions/list-returns.md) | GET | Retrieves returns from Extensiv 3PL Warehouse. |

### Sku Alias

| Action | Method | Description |
| --- | --- | --- |
| [List SKU Union Aliases](actions/list-sku-union-aliases.md) | GET | Retrieves SKU union aliases for a customer from Extensiv 3PL Warehouse. |

### Stock Detail

| Action | Method | Description |
| --- | --- | --- |
| [List Stock Details](actions/list-stock-details.md) | GET | Retrieves stock details from Extensiv 3PL Warehouse. |

### Stock Summary

| Action | Method | Description |
| --- | --- | --- |
| [List Stock Summaries](actions/list-stock-summaries.md) | GET | Retrieves stock summaries from Extensiv 3PL Warehouse. |

