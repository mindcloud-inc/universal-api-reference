# <img src="https://images.mindcloud.co/apps/icons/vtiger-crm_1774008556650.png" alt="Vtiger CRM logo" width="28" height="28"> Vtiger CRM: Universal API

Connect Vtiger CRM to read and manage CRM records, module metadata, and tenant data through the Vtiger REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vtigerCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vtiger.com/
- **Vendor API docs:** https://vtap.vtiger.com/platform/rest-apis.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in Vtiger CRM. |
| [List Accounts](actions/list-accounts.md) | read | Finds accounts in Vtiger CRM by query. |

### Account Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Accounts](actions/describe-accounts.md) | read | Retrieves account metadata from Vtiger CRM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Vtiger CRM. |
| [List Contacts](actions/list-contacts.md) | read | Finds contacts in Vtiger CRM by query. |

### Contact Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Contacts](actions/describe-contacts.md) | read | Retrieves contact metadata from Vtiger CRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Vtiger CRM. |
| [List Deals](actions/list-deals.md) | read | Finds deals in Vtiger CRM by query. |

### Deal Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Deals](actions/describe-deals.md) | read | Retrieves deal metadata from Vtiger CRM. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Vtiger CRM. |
| [List Invoices](actions/list-invoices.md) | read | Finds invoices in Vtiger CRM by query. |

### Invoice Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Invoices](actions/describe-invoices.md) | read | Retrieves invoice metadata from Vtiger CRM. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Vtiger CRM. |
| [List Leads](actions/list-leads.md) | read | Finds leads in Vtiger CRM by query. |

### Lead Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Leads](actions/describe-leads.md) | read | Retrieves lead metadata from Vtiger CRM. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [List Modules](actions/list-modules.md) | read | Retrieves accessible modules from Vtiger CRM. |

### Module Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Module](actions/describe-module.md) | read | Retrieves module metadata from Vtiger CRM. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Vtiger CRM. |
| [List Products](actions/list-products.md) | read | Finds products in Vtiger CRM by query. |

### Product Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Products](actions/describe-products.md) | read | Retrieves product metadata from Vtiger CRM. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in Vtiger CRM. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Finds purchase orders in Vtiger CRM by query. |

### Purchase Order Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Purchase Orders](actions/describe-purchase-orders.md) | read | Retrieves purchase order metadata from Vtiger CRM. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in Vtiger CRM. |
| [List Quotes](actions/list-quotes.md) | read | Finds quotes in Vtiger CRM by query. |

### Quote Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Quotes](actions/describe-quotes.md) | read | Retrieves quote metadata from Vtiger CRM. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in Vtiger CRM. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from Vtiger CRM. |
| [Query Records](actions/query-records.md) | read | Finds records in Vtiger CRM by query string. |
| [Retrieve Record](actions/retrieve-record.md) | read | Retrieves a record from Vtiger CRM. |
| [Revise Record](actions/revise-record.md) | update | Updates an existing record in Vtiger CRM. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a new sales order in Vtiger CRM. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Finds sales orders in Vtiger CRM by query. |

### Sales Order Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Sales Orders](actions/describe-sales-orders.md) | read | Retrieves sales order metadata from Vtiger CRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user profile from Vtiger CRM. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create | Creates a new vendor in Vtiger CRM. |
| [List Vendors](actions/list-vendors.md) | read | Finds vendors in Vtiger CRM by query. |

### Vendor Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Vendors](actions/describe-vendors.md) | read | Retrieves vendor metadata from Vtiger CRM. |

