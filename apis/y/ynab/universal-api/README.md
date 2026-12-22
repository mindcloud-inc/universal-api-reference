# <img src="https://images.mindcloud.co/apps/icons/ynab_1776300905938.png" alt="YNAB logo" width="28" height="28"> YNAB: Universal API

Manage budgets, accounts, categories, and transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ynab/latest
- **Category:** Commerce / Accounting
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.ynab.com
- **Vendor API docs:** https://api.ynab.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Plans](actions/list-plans.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from a YNAB plan. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from a YNAB plan. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from a YNAB plan. |
| [Get Month Category](actions/get-month-category.md) | read | Retrieves a category for a specific month in YNAB. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from a YNAB plan. |

### Money Movement

| Action | Operation | Description |
| --- | --- | --- |
| [List Money Movements](actions/list-money-movements.md) | read | Retrieves money movements from a YNAB plan. |
| [List Month Money Movements](actions/list-month-money-movements.md) | read | Retrieves money movements for a month in YNAB. |

### Money Movement Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Money Movement Groups](actions/list-money-movement-groups.md) | read | Retrieves money movement groups from a YNAB plan. |
| [List Month Money Movement Groups](actions/list-month-money-movement-groups.md) | read | Retrieves money movement groups for a month in YNAB. |

### Month

| Action | Operation | Description |
| --- | --- | --- |
| [Get Month](actions/get-month.md) | read | Retrieves a month from a YNAB plan. |
| [List Months](actions/list-months.md) | read | Retrieves months from a YNAB plan. |

### Payee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payee](actions/get-payee.md) | read | Retrieves a payee from a YNAB plan. |
| [List Payees](actions/list-payees.md) | read | Retrieves payees from a YNAB plan. |

### Payee Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payee Location](actions/get-payee-location.md) | read | Retrieves a payee location from a YNAB plan. |
| [List Payee Locations](actions/list-payee-locations.md) | read | Retrieves payee locations from a YNAB plan. |
| [List Payee Locations For Payee](actions/list-payee-locations-for-payee.md) | read | Retrieves payee locations for a payee in YNAB. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read | Retrieves a full plan export from YNAB. |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from YNAB. |

### Plan Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan Settings](actions/get-plan-settings.md) | read | Retrieves plan settings from YNAB. |

### Scheduled Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scheduled Transaction](actions/get-scheduled-transaction.md) | read | Retrieves a scheduled transaction from a YNAB plan. |
| [List Scheduled Transactions](actions/list-scheduled-transactions.md) | read | Retrieves scheduled transactions from a YNAB plan. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from a YNAB plan. |
| [List Account Transactions](actions/list-account-transactions.md) | read | Retrieves transactions for an account in YNAB. |
| [List Category Transactions](actions/list-category-transactions.md) | read | Retrieves transactions for a category in YNAB. |
| [List Month Transactions](actions/list-month-transactions.md) | read | Retrieves transactions for a month in YNAB. |
| [List Payee Transactions](actions/list-payee-transactions.md) | read | Retrieves transactions for a payee in YNAB. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from a YNAB plan. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the authenticated user from YNAB. |

