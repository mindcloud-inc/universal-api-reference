# <img src="https://images.mindcloud.co/apps/icons/campfire_1773946662982.png" alt="Campfire logo" width="28" height="28"> Campfire: Universal API

Manage cash management, accounting, AP, AR, and settings data in Campfire

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/campfire/latest
- **Category:** Commerce / Accounting
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://meetcampfire.com
- **Vendor API docs:** https://docs.campfire.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Chart Entities](actions/list-chart-entities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/list-chart-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [List Fixed Assets](actions/list-fixed-assets.md) | read | Retrieves fixed assets from Campfire. |
| [Retrieve Fixed Asset](actions/retrieve-fixed-asset.md) | read | Retrieves a fixed asset from Campfire. |

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Retrieves bank accounts from Campfire. |
| [Retrieve Bank Account](actions/retrieve-bank-account.md) | read | Retrieves a bank account from Campfire. |

### Bank Feed Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Bank Transactions](actions/list-bank-transactions.md) | read | Retrieves bank transactions from Campfire. |
| [Retrieve Bank Transaction](actions/retrieve-bank-transaction.md) | read | Retrieves a bank transaction from Campfire. |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounting Bills](actions/list-accounting-bills.md) | read | Retrieves accounting bills from Campfire. |
| [Retrieve Accounting Bill](actions/retrieve-accounting-bill.md) | read | Retrieves an accounting bill from Campfire. |

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [List Budgets](actions/list-budgets.md) | read | Retrieves budgets from Campfire. |
| [Retrieve Budget](actions/retrieve-budget.md) | read | Retrieves a budget from Campfire. |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Credit Memos](actions/list-credit-memos.md) | read | Retrieves credit memos from Campfire. |
| [Retrieve Credit Memo](actions/retrieve-credit-memo.md) | read | Retrieves a credit memo from Campfire. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves departments from Campfire. |
| [Retrieve Department](actions/retrieve-department.md) | read | Retrieves a department from Campfire. |

### General Ledger Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Chart Transactions](actions/list-chart-transactions.md) | read | Retrieves chart transactions from Campfire. |
| [Retrieve Chart Transaction](actions/retrieve-chart-transaction.md) | read | Retrieves a chart transaction from Campfire. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Campfire. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves an invoice from Campfire. |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [List Journal Entries](actions/list-journal-entries.md) | read | Retrieves journal entries from Campfire. |
| [Retrieve Journal Entry](actions/retrieve-journal-entry.md) | read | Retrieves a journal entry from Campfire. |

### Legal Entities

| Action | Operation | Description |
| --- | --- | --- |
| [List Chart Entities](actions/list-chart-entities.md) | read | Retrieves chart entities from Campfire. |
| [Retrieve Chart Entity](actions/retrieve-chart-entity.md) | read | Retrieves a chart entity from Campfire. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity Access](actions/list-entity-access.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read |  |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendors](actions/list-vendors.md) | read | Retrieves vendors from Campfire. |
| [Retrieve Vendor](actions/retrieve-vendor.md) | read | Retrieves a vendor from Campfire. |

