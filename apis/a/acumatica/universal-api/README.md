# <img src="https://images.mindcloud.co/apps/icons/brandmark-logo-acumatica-1_1782232690604.png" alt="Acumatica logo" width="28" height="28"> Acumatica: Universal API

An intuitive Cloud ERP system to power your whole business.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/acumatica/latest
- **Category:** Commerce / ERP
- **Actions:** 72
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.acumatica.com/
- **Vendor API docs:** https://help.acumatica.com/Help?ScreenId=ShowWiki&pageid=91dda8ed-5e92-48a5-a176-9a255506d0d6

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Acumatica Endpoints](actions/get-acumatica-erp-endpoints.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-acumatica-erp-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "unusedParam": "endpoints"
  }
}'
```

## Actions (72)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill](actions/get-bill.md) | read |  |
| [List Bills](actions/list-bills.md) | read |  |
| [Reverse Bill](actions/reverse-bill.md) | update |  |

### Case

| Action | Operation | Description |
| --- | --- | --- |
| [List Cases](actions/list-cases.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Contact](actions/create-or-update-contact.md) | update |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Customer](actions/create-or-update-customer.md) | update |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [List Generic Inquiries](actions/list-generic-inquiries.md) | read | Lists Generic Inquiries exposed through OData in the connected Acumatica tenant. |
| [List Generic Inquiry Schemas](actions/list-generic-inquiry-schemas.md) | read | Lists fields, types, keys and parameters for exposed Acumatica Generic Inquiries. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create |  |

### Endpoints & Erp Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Acumatica Endpoints](actions/get-acumatica-erp-endpoints.md) | read | Retrieve the Acumatica ERP Endpoints and the build version. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Inventory Adjustment](actions/inventory-adjustment.md) | update |  |
| [List Stock Items](actions/retrieve-stock-item.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create |  |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Opportunity](actions/create-or-update-opportunity.md) | update |  |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [Invoke Opportunity Action](actions/invoke-opportunity-action.md) | update |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create |  |
| [Get Payment](actions/list-payment-by-id.md) | read |  |
| [List Payments](actions/list-payments.md) | read |  |
| [Release Payment](actions/release-payment.md) | update |  |
| [Void Payment](actions/void-payment.md) | update |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a Payment Link for an Sales Order |

### Project Budget

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Budgets](actions/list-project-budgets.md) | read |  |
| [Project Budget](actions/project-budget.md) | update | Create or update a project budget line, including account group, cost code, type, description, original budgeted quantity, UOM, original… |

### Project Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Task](actions/get-project-task.md) | read |  |
| [List Project Tasks](actions/list-project-tasks.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Project](actions/activate-project.md) | update | Make an existing Acumatica project active by setting Hold to false. |
| [Create Project](actions/create-project.md) | create |  |
| [Create Revenue Budget](actions/create-revenue-budget.md) | create | Create an Income project budget line with account group, cost code, description, original budgeted quantity, UOM, and original budgeted… |
| [Get File](actions/get-file.md) | read | Retrieve a base64 encoded file content using Acumatica the '/files/{id}' Endpoint. |
| [Get Project Balance](actions/get-project-balance.md) | read |  |
| [Get Project by ID](actions/get-project-by-id.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Search By Entity](actions/search-by-entity.md) | read | Search the 'Default' Acumatica Endpoint for a Specific Entity |
| [Search By Generic Inquiry](actions/search-by-generic-inquiry.md) | read | Retrieves results from an Acumatica Generic Inquiry exposed through OData. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read |  |
| [List Purchase Orders](actions/get-purchase-orders-list.md) | read |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create/Update Shipment](actions/create-update-shipment.md) | update |  |
| [Purchase Receipt](actions/purchase-receipt.md) | update |  |
| [Release Purchase Receipt](actions/release-purchase-receipt.md) | update |  |

### Purchase Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Receipt](actions/get-purchase-receipt.md) | read |  |
| [List Purchase Receipts](actions/list-purchase-receipts.md) | read |  |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Sales Order](actions/cancel-sales-order.md) | update |  |
| [Create or Update Sales Order](actions/create-or-update-sales-order.md) | update |  |
| [Delete Sales Order](actions/delete-sales-order.md) | delete |  |
| [Reopen Sales Order](actions/reopen-sales-order.md) | update |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Quantity Available](actions/get-inventory-quantity-available.md) | update |  |
| [Get Sales Order](actions/get-sales-order.md) | read |  |
| [List Sales Orders](actions/list-sales-orders.md) | read |  |
| [Send Inventory Quantity(to Custom Field)](actions/send-inventory-quantityto-custom-field.md) | update |  |
| [Update Sales Order](actions/update-sales-order.md) | update |  |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity Schema](actions/entity-schema.md) | read | Get a specific Entity schema from the 'Default' Acumatica Endpoint. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Shipment](actions/confirm-shipment.md) | update |  |
| [Correct Shipment](actions/correct-shipment.md) | update |  |
| [Get Shipment](actions/get-shipment.md) | read |  |
| [List Shipments](actions/list-shipments.md) | read |  |
| [Prepare Invoice from Shipment](actions/prepare-invoice-from-shipment.md) | create |  |
| [Update Shipment Inventory](actions/update-shipment-inventory.md) | update |  |

### Stock Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Item](actions/get-stock-item.md) | read |  |
| [Update Stock Item Standard Cost](actions/update-stock-item-standard-cost.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Task](actions/create-project-task.md) | create |  |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor](actions/get-vendor.md) | read |  |
| [List Vendors](actions/list-vendors.md) | read |  |

