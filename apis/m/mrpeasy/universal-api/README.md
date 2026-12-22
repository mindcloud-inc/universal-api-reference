# <img src="https://images.mindcloud.co/apps/icons/images-4_1774035561553.jpeg" alt="MRPeasy logo" width="28" height="28"> MRPeasy: Universal API

MRPeasy manufacturing ERP app draft scaffolded for one-shot validation. Basic auth uses API key as username and API secret as password.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mrpeasy/latest
- **Category:** Commerce / ERP
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mrpeasy.com/
- **Vendor API docs:** https://www.mrpeasy.com/resources/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Bom

| Action | Operation | Description |
| --- | --- | --- |
| [Create BOM](actions/create-bom.md) | create | Creates a new BOM in MRPeasy. |
| [Delete BOM](actions/delete-bom.md) | delete | Deletes an existing BOM from MRPeasy. |
| [Get BOM](actions/get-bom.md) | read | Retrieves a BOM from MRPeasy. |
| [List BOMs](actions/list-boms.md) | read | Retrieves bills of materials from MRPeasy. |
| [Update BOM](actions/update-bom.md) | update | Updates an existing BOM in MRPeasy. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in MRPeasy. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from MRPeasy. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from MRPeasy. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in MRPeasy. |

### Customer Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Order](actions/create-customer-order.md) | create | Creates a new customer order in MRPeasy. |
| [Get Customer Order](actions/get-customer-order.md) | read | Retrieves a customer order from MRPeasy. |
| [List Customer Orders](actions/list-customer-orders.md) | read | Retrieves customer orders from MRPeasy. |
| [Update Customer Order](actions/update-customer-order.md) | update | Updates an existing customer order in MRPeasy. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new stock item in MRPeasy. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing stock item from MRPeasy. |
| [Get Item](actions/get-item.md) | read | Retrieves a stock item from MRPeasy. |
| [List Items](actions/list-items.md) | read | Retrieves stock items from MRPeasy. |
| [Update Item](actions/update-item.md) | update | Updates an existing stock item in MRPeasy. |

### Manufacturing Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manufacturing Order](actions/create-manufacturing-order.md) | create | Creates a new manufacturing order in MRPeasy. |
| [Delete Manufacturing Order](actions/delete-manufacturing-order.md) | delete | Cancels an existing manufacturing order in MRPeasy. |
| [Get Manufacturing Order](actions/get-manufacturing-order.md) | read | Retrieves a manufacturing order from MRPeasy. |
| [List Manufacturing Orders](actions/list-manufacturing-orders.md) | read | Retrieves manufacturing orders from MRPeasy. |
| [Update Manufacturing Order](actions/update-manufacturing-order.md) | update | Updates an existing manufacturing order in MRPeasy. |

### Product Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Group](actions/get-product-group.md) | read | Retrieves a product group from MRPeasy. |
| [List Product Groups](actions/list-product-groups.md) | read | Retrieves product groups from MRPeasy. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from MRPeasy. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from MRPeasy. |

### Routing

| Action | Operation | Description |
| --- | --- | --- |
| [Create Routing](actions/create-routing.md) | create | Creates a new routing in MRPeasy. |
| [Delete Routing](actions/delete-routing.md) | delete | Deletes an existing routing from MRPeasy. |
| [Get Routing](actions/get-routing.md) | read | Retrieves a routing from MRPeasy. |
| [List Routings](actions/list-routings.md) | read | Retrieves routings from MRPeasy. |
| [Update Routing](actions/update-routing.md) | update | Updates an existing routing in MRPeasy. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from MRPeasy. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from MRPeasy. |

### Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unit](actions/get-unit.md) | read | Retrieves a unit from MRPeasy. |
| [List Units](actions/list-units.md) | read | Retrieves units from MRPeasy. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor](actions/get-vendor.md) | read | Retrieves a vendor from MRPeasy. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves vendors from MRPeasy. |

