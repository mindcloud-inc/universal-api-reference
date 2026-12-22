# <img src="https://images.mindcloud.co/apps/icons/envelope-budget_1774902359764.png" alt="EnvelopeBudget logo" width="28" height="28"> EnvelopeBudget: Universal API

Track budgets, manage envelopes, and sync transactions with EnvelopeBudget

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/envelopeBudget/latest
- **Category:** Commerce / Accounting
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://envelopebudget.com
- **Vendor API docs:** https://envelopebudget.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Budgets](actions/list-budgets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envelopeBudget/actions/list-budgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Delete Account](actions/delete-account.md) | delete |  |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [Get Budget](actions/get-budget.md) | read |  |
| [List Budgets](actions/list-budgets.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [Delete Category](actions/delete-category.md) | delete |  |
| [Get Category](actions/get-category.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |
| [Update Category](actions/update-category.md) | update |  |

### Envelope

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Envelope](actions/delete-envelope.md) | delete |  |
| [Get Envelope](actions/get-envelope.md) | read |  |
| [List Envelopes](actions/list-envelopes.md) | read |  |
| [Update Envelope](actions/update-envelope.md) | update |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create |  |
| [Delete Transaction](actions/delete-transaction.md) | delete |  |
| [Get Transaction](actions/get-transaction.md) | read |  |
| [List Transactions](actions/list-transactions.md) | read |  |
| [Patch Transaction](actions/patch-transaction.md) | update |  |

