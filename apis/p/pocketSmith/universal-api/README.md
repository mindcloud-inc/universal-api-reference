# <img src="https://images.mindcloud.co/apps/icons/favicon-20_1775595119704.png" alt="PocketSmith logo" width="28" height="28"> PocketSmith: Universal API

Track budgets, accounts, transactions, and cashflow forecasts with PocketSmith personal finance software.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pocketSmith/latest
- **Category:** Commerce / Accounting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pocketsmith.com/
- **Vendor API docs:** https://developers.pocketsmith.com/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authorised User](actions/get-authorised-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/get-authorised-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts In User](actions/list-accounts-in-user.md) | read | Retrieves accounts for a PocketSmith user. |

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [List Budget For User](actions/list-budget-for-user.md) | read | Retrieves budget entries for a PocketSmith user. |

### Budget Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Budget Summary For User](actions/get-budget-summary-for-user.md) | read | Retrieves a budget summary for a PocketSmith user. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category In User](actions/create-category-in-user.md) | create | Creates a category for a PocketSmith user. |
| [Delete Category](actions/delete-category.md) | delete | Deletes a PocketSmith category. |
| [Get Category](actions/get-category.md) | read | Retrieves a PocketSmith category. |
| [List Categories In User](actions/list-categories-in-user.md) | read | Retrieves categories for a PocketSmith user. |
| [Update Category](actions/update-category.md) | update | Updates a PocketSmith category. |

### Category Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category Rule In Category](actions/create-category-rule-in-category.md) | create | Creates a category rule for a PocketSmith category. |
| [List Category Rules In User](actions/list-category-rules-in-user.md) | read | Retrieves category rules for a PocketSmith user. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Currency](actions/get-currency.md) | read | Retrieves a PocketSmith currency. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves PocketSmith currencies. |

### Forecast Cache

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Forecast Cache For User](actions/delete-forecast-cache-for-user.md) | delete | Deletes the forecast cache for a PocketSmith user. |

### Institution

| Action | Operation | Description |
| --- | --- | --- |
| [Create Institution In User](actions/create-institution-in-user.md) | create | Creates an institution for a PocketSmith user. |
| [Delete Institution](actions/delete-institution.md) | delete | Deletes a PocketSmith institution. |
| [Get Institution](actions/get-institution.md) | read | Retrieves a PocketSmith institution. |
| [List Institutions In User](actions/list-institutions-in-user.md) | read | Retrieves institutions for a PocketSmith user. |
| [Update Institution](actions/update-institution.md) | update | Updates a PocketSmith institution. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions In Categories](actions/list-transactions-in-categories.md) | read | Retrieves transactions for PocketSmith categories. |
| [List Transactions In User](actions/list-transactions-in-user.md) | read | Retrieves transactions for a PocketSmith user. |

### Transaction Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Transaction Accounts In User](actions/list-transaction-accounts-in-user.md) | read | Retrieves transaction accounts for a PocketSmith user. |

### Trend Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trend Analysis For User](actions/get-trend-analysis-for-user.md) | read | Retrieves trend analysis for a PocketSmith user. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authorised User](actions/get-authorised-user.md) | read | Retrieves the authorised PocketSmith user. |
| [Get User](actions/get-user.md) | read | Retrieves a PocketSmith user. |

