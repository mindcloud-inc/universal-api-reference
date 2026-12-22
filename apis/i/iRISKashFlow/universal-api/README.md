# <img src="https://images.mindcloud.co/apps/icons/i-riskash-flow_1774022289243.png" alt="IRIS KashFlow logo" width="28" height="28"> IRIS KashFlow: Universal API

IRIS KashFlow is online accounting software for small businesses and accountants, covering quotes, invoicing, purchases, reporting, payments, and bookkeeping workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iRISKashFlow/latest
- **Category:** Commerce / Accounting
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kashflow.com
- **Vendor API docs:** https://www.kashflow.com/developers/soap-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Details](actions/get-company-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/get-company-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Company Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Details](actions/get-company-details.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer by ID](actions/get-customer-by-id.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read |  |
| [List Customers Modified Since](actions/list-customers-modified-since.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice by ID](actions/get-invoice-by-id.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices for Customer](actions/list-invoices-for-customer.md) | read |  |
| [List Recent Invoices](actions/list-recent-invoices.md) | read |  |
| [List Unpaid Invoices](actions/list-unpaid-invoices.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quote by ID](actions/get-quote-by-id.md) | read |  |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes for Customer](actions/list-quotes-for-customer.md) | read |  |
| [List Recent Quotes](actions/list-recent-quotes.md) | read |  |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier by ID](actions/get-supplier-by-id.md) | read |  |

### Suppliers

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read |  |

