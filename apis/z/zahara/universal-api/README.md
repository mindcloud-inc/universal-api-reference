# <img src="https://images.mindcloud.co/apps/icons/zahara_1774544291926.png" alt="Zahara logo" width="28" height="28"> Zahara: Universal API

Manage Zahara invoices, purchase orders, suppliers, projects, users, and tenancy data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zahara/latest
- **Category:** Commerce / Procurement
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zaharasoftware.com
- **Vendor API docs:** https://ask.zaharasoftware.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users (Business Unit)](actions/list-users-business-unit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zahara/actions/list-users-business-unit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Business Unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Units](actions/list-business-units.md) | read | Retrieves business units from a Zahara tenancy. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves available currencies from the Zahara tenancy. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Zahara. |
| [Get Invoice By ID](actions/get-invoice-by-id.md) | read | Retrieves an invoice by ID from Zahara. |
| [List Invoices After Date](actions/list-invoices-after-date.md) | read | Retrieves invoices from Zahara after a specific date. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Zahara. |
| [Upload Invoice PDF](actions/upload-invoice-pdf.md) | update | Updates an invoice in Zahara by uploading its PDF. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Zahara. |
| [Get Project By ID](actions/get-project-by-id.md) | read | Retrieves a project by ID from Zahara. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Zahara business unit. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Zahara. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Zahara. |
| [Get Purchase Order By ID](actions/get-purchase-order-by-id.md) | read | Retrieves a purchase order by ID from Zahara. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from a Zahara business unit. |
| [List Purchase Orders After Date](actions/list-purchase-orders-after-date.md) | read | Retrieves purchase orders from Zahara after a specific date. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in Zahara. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create | Creates a new supplier in Zahara. |
| [Get Supplier By ID](actions/get-supplier-by-id.md) | read | Retrieves a supplier by ID from Zahara. |
| [List Suppliers After Date](actions/list-suppliers-after-date.md) | read | Retrieves suppliers from Zahara after a specific date. |
| [Search Suppliers](actions/search-suppliers.md) | read | Finds suppliers in Zahara by search term. |
| [Update Supplier](actions/update-supplier.md) | update | Updates an existing supplier in Zahara. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users (Business Unit)](actions/list-users-business-unit.md) | read | Retrieves users from a Zahara business unit. |
| [List Users (Tenancy)](actions/list-users-tenancy.md) | read | Retrieves users from a Zahara tenancy. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from a Zahara business unit. |

