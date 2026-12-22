# <img src="https://images.mindcloud.co/apps/icons/b-illspend-expense_1782829833332.png" alt="BILL Spend & Expense logo" width="28" height="28"> BILL Spend & Expense: Universal API

Manage BILL Spend & Expense budgets, users, cards, transactions, and reimbursements.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bILLSpendExpense/latest
- **Category:** Commerce / Procurement
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bill.com/
- **Vendor API docs:** https://developer.bill.com/docs/spend-expense-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Transactions](actions/list-transactions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bILLSpendExpense/actions/list-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Budget](actions/create-budget.md) | create | Creates a new budget in BILL Spend & Expense. |
| [Get Budget](actions/get-budget.md) | read | Retrieves a budget from BILL Spend & Expense. |
| [List Budgets](actions/list-budgets.md) | read | Retrieves budgets from BILL Spend & Expense. |
| [Update Budget](actions/update-budget.md) | update | Updates an existing budget in BILL Spend & Expense. |

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Budget Member](actions/delete-budget-member.md) | delete | Deletes an existing budget member from BILL Spend & Expense. |
| [List Budget Members](actions/list-budget-members.md) | read | Retrieves members for a budget in BILL Spend & Expense. |
| [Add or Update Budget Member](actions/upsert-budget-member.md) | update | Adds or updates a budget member in BILL Spend & Expense. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card](actions/get-card.md) | read | Retrieves a vendor card from BILL Spend & Expense. |
| [List Cards](actions/list-cards.md) | read | Retrieves vendor cards from BILL Spend & Expense. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reimbursement Upload URL](actions/create-reimbursement-upload-url.md) | create | Creates a reimbursement upload URL in BILL Spend & Expense. |
| [Create Vendor Card](actions/create-vendor-card.md) | create | Creates a new vendor card in BILL Spend & Expense. |

### Reimbursement

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reimbursement](actions/create-reimbursement.md) | create | Creates a new reimbursement in BILL Spend & Expense. |
| [Get Reimbursement](actions/get-reimbursement.md) | read | Retrieves a reimbursement from BILL Spend & Expense. |
| [List Reimbursements](actions/list-reimbursements.md) | read | Retrieves reimbursements from BILL Spend & Expense. |

### Reimbursements

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reimbursement Receipt](actions/add-reimbursement-receipt.md) | create | Adds a receipt to a reimbursement in BILL Spend & Expense. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from BILL Spend & Expense. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from BILL Spend & Expense. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in BILL Spend & Expense. |
| [Get User](actions/get-user.md) | read | Retrieves a user from BILL Spend & Expense. |
| [List Users](actions/list-users.md) | read | Retrieves users from BILL Spend & Expense. |
| [Update User](actions/update-user.md) | update | Updates an existing user in BILL Spend & Expense. |

