# <img src="https://images.mindcloud.co/apps/icons/images-9_1774468626125.jpeg" alt="QuickFile logo" width="28" height="28"> QuickFile: Universal API

QuickFile is a cloud accounting platform for invoicing, banking, purchases, suppliers, reporting, and related bookkeeping workflows via the QuickFile API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quickFile/latest
- **Category:** Commerce / Accounting
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quickfile.co.uk/
- **Vendor API docs:** https://api.quickfile.co.uk/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chart Of Accounts](actions/get-chart-of-accounts.md) | read |  |
| [List Bank Account Balances](actions/list-bank-account-balances.md) | read |  |
| [List Bank Accounts](actions/list-bank-accounts.md) | read |  |

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Search Events](actions/search-events.md) | read |  |

### Balance Sheets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance Sheet](actions/get-balance-sheet.md) | read |  |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Get Client](actions/get-client.md) | read |  |
| [Search Clients](actions/search-clients.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase](actions/get-purchase.md) | read |  |
| [Search Purchases](actions/search-purchases.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice PDF](actions/get-invoice-pdf.md) | read |  |

### Income Statements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profit And Loss](actions/get-profit-and-loss.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [Search Invoices](actions/search-invoices.md) | read |  |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Journal](actions/get-journal.md) | read |  |
| [Search Journals](actions/search-journals.md) | read |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create |  |
| [Get Payment](actions/get-payment.md) | read |  |
| [Search Payments](actions/search-payments.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Search Bank Transactions](actions/search-bank-transactions.md) | read |  |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create |  |
| [Get Supplier](actions/get-supplier.md) | read |  |
| [Search Suppliers](actions/search-suppliers.md) | read |  |
| [Update Supplier](actions/update-supplier.md) | update |  |

