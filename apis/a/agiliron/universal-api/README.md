# <img src="https://images.mindcloud.co/apps/icons/agiliron_1775071795307.png" alt="Agiliron logo" width="28" height="28"> Agiliron: Universal API

Agiliron is an omnichannel commerce and business management platform for inventory, orders, CRM, and fulfillment operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agiliron/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.agiliron.com
- **Vendor API docs:** https://api.agiliron.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Read Contact](actions/read-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agiliron/actions/read-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Add Account](actions/add-account.md) | create | Creates a new account in Agiliron. |
| [Read Account](actions/read-account.md) | read | Retrieves account records from Agiliron. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Agiliron. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in Agiliron. |
| [Read Contact](actions/read-contact.md) | read | Retrieves contact records from Agiliron. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Agiliron. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product Inventory](actions/add-product-inventory.md) | create | Adds inventory to an existing product in Agiliron. |
| [Read Product Inventory](actions/read-product-inventory.md) | read | Retrieves product inventory records from Agiliron. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead](actions/add-lead.md) | create | Creates a new lead in Agiliron. |
| [Read Lead](actions/read-lead.md) | read | Retrieves lead records from Agiliron. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Agiliron. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product](actions/add-product.md) | create | Creates a new product in Agiliron. |
| [Read Product](actions/read-product.md) | read | Retrieves product records from Agiliron. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Agiliron. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Add PurchaseOrder](actions/add-purchase-order.md) | create | Creates a new purchase order in Agiliron. |
| [Read PurchaseOrder](actions/read-purchase-order.md) | read | Retrieves purchase order records from Agiliron. |
| [Update PurchaseOrder](actions/update-purchase-order.md) | update | Updates an existing purchase order in Agiliron. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Add Quote](actions/add-quote.md) | create | Creates a new quote in Agiliron. |
| [Read Quote](actions/read-quote.md) | read | Retrieves quote records from Agiliron. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Add SalesOrder](actions/add-sales-order.md) | create | Creates a new sales order in Agiliron. |
| [Read SalesOrder](actions/read-sales-order.md) | read | Retrieves sales order records from Agiliron. |
| [Update SalesOrder](actions/update-sales-order.md) | update | Updates an existing sales order in Agiliron. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Add Vendor](actions/add-vendor.md) | create | Creates a new vendor in Agiliron. |
| [Read Vendor](actions/read-vendor.md) | read | Retrieves vendor records from Agiliron. |

