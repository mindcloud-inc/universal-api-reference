# <img src="https://images.mindcloud.co/apps/icons/bexio_1773341910490.png" alt="Bexio logo" width="28" height="28"> Bexio: Universal API

Manage contacts, quotes, invoices, and accounting in Bexio

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bexio/latest
- **Category:** Commerce / ERP
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bexio.com/
- **Vendor API docs:** https://docs.bexio.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bexio/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "1"
  }
}'
```

## Actions (25)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [List Bills](actions/list-bills.md) | read | Retrieves bills from Bexio. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Bexio. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Bexio. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Bexio. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Bexio by search criteria. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Bexio. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Create Expense](actions/create-expense.md) | create | Creates an expense in Bexio. |
| [Get Expense](actions/get-expense.md) | read | Retrieves an expense from Bexio. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from Bexio. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in Bexio. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Bexio. |
| [Issue Invoice](actions/issue-invoice.md) | update | Issues an invoice in Bexio. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Bexio. |
| [Send Invoice](actions/send-invoice.md) | update | Sends an invoice from Bexio by email. |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice Payment](actions/create-invoice-payment.md) | create | Creates an invoice payment in Bexio. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a quote in Bexio. |
| [Get Quote](actions/get-quote.md) | read | Retrieves a quote from Bexio. |
| [Issue Quote](actions/issue-quote.md) | update | Issues a quote in Bexio. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves quotes from Bexio. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a purchase order in Bexio. |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves a purchase order from Bexio. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Bexio. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in Bexio. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Bexio. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Bexio. |

