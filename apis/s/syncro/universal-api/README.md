# <img src="https://images.mindcloud.co/apps/icons/syncro_1773686860220.png" alt="Syncro logo" width="28" height="28"> Syncro: Universal API

Manage tickets, customers, contacts, invoices, and payments in Syncro

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/syncro/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://syncromsp.com/
- **Vendor API docs:** https://api-docs.syncromsp.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contact](actions/get-contact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syncro/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (25)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets](actions/list-assets.md) | read | Retrieves a list of assets from Syncro. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Ticket Comment](actions/add-ticket-comment.md) | create | Adds a comment to a ticket in Syncro. |
| [List Ticket Comments](actions/list-ticket-comments.md) | read | Retrieves comments for a ticket from Syncro. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Syncro. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Syncro by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Syncro. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Syncro. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Syncro. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Syncro. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Syncro by ID. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Syncro. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in Syncro. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves a list of estimates from Syncro. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Estimate To Invoice](actions/convert-estimate-to-invoice.md) | create | Creates an invoice from an estimate in Syncro. |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Syncro. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Syncro by ID or number. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from Syncro. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Syncro. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Add Ticket Line Item](actions/add-ticket-line-item.md) | create | Creates a ticket line item in Syncro. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves a list of payments from Syncro. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Syncro. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from Syncro by ID. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves a list of tickets from Syncro. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in Syncro. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Timer](actions/create-ticket-timer.md) | create | Creates a ticket timer entry in Syncro. |

