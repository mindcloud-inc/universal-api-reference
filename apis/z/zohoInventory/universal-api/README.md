# <img src="https://images.mindcloud.co/apps/icons/zoho-inventory_1773673837048.png" alt="Zoho Inventory logo" width="28" height="28"> Zoho Inventory: Universal API

Manage inventory catalog, contacts, sales orders, packages, shipments, and invoices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoInventory/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/inventory/
- **Vendor API docs:** https://www.zoho.com/inventory/api/v1/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Zoho Inventory. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Zoho Inventory. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Zoho Inventory. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Zoho Inventory. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Zoho Inventory. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Zoho Inventory. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Zoho Inventory. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Zoho Inventory. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in Zoho Inventory. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from Zoho Inventory. |
| [List Items](actions/list-items.md) | read | Retrieves items from Zoho Inventory. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Zoho Inventory. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Zoho Inventory. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Create Package](actions/create-package.md) | create | Creates a new package in Zoho Inventory. |
| [Get Package](actions/get-package.md) | read | Retrieves a package from Zoho Inventory. |
| [List Packages](actions/list-packages.md) | read | Retrieves packages from Zoho Inventory. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Sales Order](actions/confirm-sales-order.md) | update | Marks a sales order as confirmed in Zoho Inventory. |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a new sales order in Zoho Inventory. |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Zoho Inventory. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from Zoho Inventory. |
| [Update Sales Order](actions/update-sales-order.md) | update | Updates an existing sales order in Zoho Inventory. |

### Shipment Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipment Order](actions/create-shipment-order.md) | create | Creates a new shipment order in Zoho Inventory. |
| [Get Shipment Order](actions/get-shipment-order.md) | read | Retrieves a shipment order from Zoho Inventory. |
| [Mark Shipment Order Delivered](actions/mark-shipment-order-delivered.md) | update | Marks a shipment order as delivered in Zoho Inventory. |

