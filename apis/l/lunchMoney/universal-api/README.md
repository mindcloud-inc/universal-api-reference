# <img src="https://images.mindcloud.co/apps/icons/lunch-money_1775833535813.png" alt="Lunch Money logo" width="28" height="28"> Lunch Money: Universal API

Lunch Money is a personal finance and budgeting platform. This app wraps the official Lunch Money v2 API for budgets, categories, accounts, transactions, tags, recurring items, and account summary data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lunchMoney/latest
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lunchmoney.app
- **Vendor API docs:** https://alpha.lunchmoney.dev/v2/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get current user](actions/get-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a file attachment](actions/delete-transaction-attachment.md) | delete |  |
| [Get transaction attachment download URL](actions/get-transaction-attachment-url.md) | read |  |

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create a manual account](actions/create-manual-account.md) | create |  |
| [Delete a manual account](actions/delete-manual-account.md) | delete |  |
| [Get all manual accounts](actions/get-all-manual-accounts.md) | read |  |
| [Get all accounts synced via Plaid](actions/get-all-plaid-accounts.md) | read |  |
| [Get a single manual account](actions/get-manual-account-by-id.md) | read |  |
| [Update an existing manual account](actions/update-manual-account.md) | update |  |

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete budget](actions/delete-budget.md) | delete |  |
| [Get budget settings](actions/get-budget-settings.md) | read |  |
| [Upsert budget](actions/upsert-budget.md) | update |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new category or category group](actions/create-category.md) | create |  |
| [Delete a category or category group](actions/delete-category.md) | delete |  |
| [Get all categories](actions/get-all-categories.md) | read |  |
| [Get a single category](actions/get-category-by-id.md) | read |  |
| [Update an existing category or category group](actions/update-category.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get budget summary](actions/get-budget-summary.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get all recurring items](actions/get-all-recurring.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new tag](actions/create-tag.md) | create |  |
| [Delete a tag](actions/delete-tag.md) | delete |  |
| [Get all tags](actions/get-all-tags.md) | read |  |
| [Get a single tag](actions/get-tag-by-id.md) | read |  |
| [Update an existing tag](actions/update-tag.md) | update |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Attach a file to a transaction](actions/attach-file-to-transaction.md) | create |  |
| [Create transactions](actions/create-new-transactions.md) | create |  |
| [Delete a transaction](actions/delete-transaction-by-id.md) | delete |  |
| [Bulk delete existing transactions](actions/delete-transactions.md) | delete |  |
| [Get all transactions](actions/get-all-transactions.md) | read |  |
| [Get a single transaction](actions/get-transaction-by-id.md) | read |  |
| [Create a transaction group](actions/group-transactions.md) | create |  |
| [Split a transaction](actions/split-transaction.md) | update |  |
| [Delete a transaction group](actions/ungroup-transactions.md) | delete |  |
| [Unsplit a transaction](actions/unsplit-transaction.md) | delete |  |
| [Update an existing transaction](actions/update-transaction.md) | update |  |
| [Update multiple transactions](actions/update-transactions.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get current user](actions/get-me.md) | read |  |

