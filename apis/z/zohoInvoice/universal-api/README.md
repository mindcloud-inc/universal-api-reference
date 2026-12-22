# <img src="https://images.mindcloud.co/apps/icons/608f5d206e590b696d06e2e54409efe1_1775228350649.png" alt="Zoho Invoice logo" width="28" height="28"> Zoho Invoice: Universal API

Create invoices, track expenses, and manage projects and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoInvoice/latest
- **Category:** Commerce / Accounting
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/invoice/
- **Vendor API docs:** https://www.zoho.com/invoice/api/v3/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Zoho Invoice. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Zoho Invoice. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Zoho Invoice. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Zoho Invoice. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates an estimate in Zoho Invoice. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves an estimate from Zoho Invoice. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from Zoho Invoice. |
| [Update Estimate](actions/update-estimate.md) | update | Updates an estimate in Zoho Invoice. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates an expense in Zoho Invoice. |
| [Get Expense](actions/get-expense.md) | read | Retrieves an expense from Zoho Invoice. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from Zoho Invoice. |
| [Update Expense](actions/update-expense.md) | update | Updates an expense in Zoho Invoice. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in Zoho Invoice. |
| [Email Invoice](actions/email-invoice.md) | create | Emails an invoice from Zoho Invoice. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Zoho Invoice. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Zoho Invoice. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an invoice in Zoho Invoice. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates an item in Zoho Invoice. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from Zoho Invoice. |
| [List Items](actions/list-items.md) | read | Retrieves items from Zoho Invoice. |
| [Update Item](actions/update-item.md) | update | Updates an item in Zoho Invoice. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Zoho Invoice. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a payment in Zoho Invoice. |
| [List Customer Payments](actions/list-customer-payments.md) | read | Retrieves customer payments from Zoho Invoice. |
| [Retrieve Payment](actions/retrieve-payment.md) | read | Retrieves a payment from Zoho Invoice. |

