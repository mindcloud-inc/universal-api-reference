# <img src="https://images.mindcloud.co/apps/icons/finmei-icon_1775157084252.png" alt="Finmei logo" width="28" height="28"> Finmei: Universal API

Create invoices, track expenses, and manage business profile data in Finmei.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/finmei/latest
- **Category:** Commerce / Accounting
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.finmei.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Invoices](actions/list-invoices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmei/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Download Expense](actions/download-expense.md) | read |  |
| [Download Invoice](actions/download-invoice.md) | read |  |
| [Replace Expense File](actions/replace-expense-file.md) | update |  |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read |  |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create |  |
| [Delete Expense](actions/delete-expense.md) | delete |  |
| [Get Expense](actions/get-expense.md) | read |  |
| [List Expenses](actions/list-expenses.md) | read |  |
| [Patch Expense](actions/patch-expense.md) | update |  |
| [Update Expense](actions/update-expense.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Delete Invoice](actions/delete-invoice.md) | delete |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [Patch Invoice](actions/patch-invoice.md) | update |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read |  |

