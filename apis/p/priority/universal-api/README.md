# <img src="https://images.mindcloud.co/apps/icons/images-5_1774644999659.png" alt="Priority logo" width="28" height="28"> Priority: Universal API

ERP platform with a REST/OData API for business objects, forms, and operational workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/priority/latest
- **Category:** Commerce / ERP
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.priority-software.com/
- **Vendor API docs:** https://prioritysoftware.github.io/restapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Priority Version](actions/get-priority-version.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-priority-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Ap Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get AP Invoice](actions/get-ap-invoice.md) | read | Retrieves an AP invoice from Priority. |
| [List AP Invoices](actions/list-ap-invoices.md) | read | Retrieves AP invoices from Priority. |

### Ar Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get AR Invoice](actions/get-ar-invoice.md) | read | Retrieves an AR invoice from Priority. |
| [List AR Invoices](actions/list-ar-invoices.md) | read | Retrieves AR invoices from Priority. |

### Bank

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bank](actions/get-bank.md) | read | Retrieves a bank from Priority. |
| [List Banks](actions/list-banks.md) | read | Retrieves banks from Priority. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Priority. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Priority. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country](actions/get-country.md) | read | Retrieves a country from Priority. |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from Priority. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Currency](actions/get-currency.md) | read | Retrieves a currency from Priority. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from Priority. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Priority. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Priority. |

### Customer Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Document](actions/get-customer-document.md) | read | Retrieves a customer document from Priority. |
| [List Customer Documents](actions/list-customer-documents.md) | read | Retrieves customer documents from Priority. |

### Document Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Type](actions/get-document-type.md) | read | Retrieves a document type from Priority. |
| [List Document Types](actions/list-document-types.md) | read | Retrieves document types from Priority. |

### Part

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part](actions/get-part.md) | read | Retrieves a part from Priority. |
| [List Parts](actions/list-parts.md) | read | Retrieves parts from Priority. |

### Part Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part Balance](actions/get-part-balance.md) | read | Retrieves a part balance from Priority. |
| [List Part Balances](actions/list-part-balances.md) | read | Retrieves part balances from Priority. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from Priority. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Priority. |

### Quotation Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quotation Document](actions/get-quotation-document.md) | read | Retrieves a quotation document from Priority. |
| [List Quotation Documents](actions/list-quotation-documents.md) | read | Retrieves quotation documents from Priority. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Priority. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from Priority. |

### Shipper

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipper](actions/get-shipper.md) | read | Retrieves a shipper from Priority. |
| [List Shippers](actions/list-shippers.md) | read | Retrieves shippers from Priority. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get OData Version](actions/get-o-data-version.md) | read | Retrieves the OData version from Priority. |
| [Get Priority Version](actions/get-priority-version.md) | read | Retrieves the Priority version. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier from Priority. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Priority. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Details](actions/get-tenant-details.md) | read | Retrieves tenant details from Priority. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Login Name](actions/get-login-name.md) | read | Retrieves the current login name from Priority. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Priority. |
| [List Users](actions/list-users.md) | read | Retrieves users from Priority. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouse](actions/get-warehouse.md) | read | Retrieves a warehouse from Priority. |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from Priority. |

