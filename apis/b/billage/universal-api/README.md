# <img src="https://images.mindcloud.co/apps/icons/billage_1774547296460.png" alt="Billage logo" width="28" height="28"> Billage: Universal API

Manage contacts, invoices, budgets, products, and spendings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billage/latest
- **Category:** Commerce / Accounting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getbillage.com
- **Vendor API docs:** https://app.getbillage.com/api/documentation.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billage/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in Billage. |
| [Get Account](actions/get-account.md) | read | Retrieves an account record from Billage. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves account records from Billage by criteria. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Billage. |

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Budget](actions/create-budget.md) | create | Creates a new budget in Billage. |
| [Get Budget](actions/get-budget.md) | read | Retrieves a budget record from Billage. |
| [List Budgets](actions/list-budgets.md) | read | Retrieves budget records from Billage by code or date. |
| [Update Budget](actions/update-budget.md) | update | Updates an existing budget in Billage. |

### Company Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Info](actions/get-company-info.md) | read | Retrieves company profile information from Billage. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Billage. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact record from Billage. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from Billage by criteria. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Billage. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Billage. |
| [Get Invoice by Reference](actions/get-invoice-by-reference.md) | read | Retrieves an invoice from Billage by reference code. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoice records from Billage by code or date. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Billage. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Billage. |
| [List Products](actions/list-products.md) | read | Retrieves product records from Billage by alias or name. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Billage. |

### Spending

| Action | Operation | Description |
| --- | --- | --- |
| [Create Spending](actions/create-spending.md) | create | Creates a new spending in Billage. |
| [Get Spending by Reference](actions/get-spending-by-reference.md) | read | Retrieves a spending from Billage by reference code. |
| [List Spendings](actions/list-spendings.md) | read | Retrieves spending records from Billage by code or date. |
| [Update Spending](actions/update-spending.md) | update | Updates an existing spending in Billage. |

