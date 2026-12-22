# <img src="https://images.mindcloud.co/apps/icons/invoiless-icon_1776973310274.png" alt="Invoiless logo" width="28" height="28"> Invoiless: Universal API

Create, send, and manage invoices and customers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/invoiless/latest
- **Category:** Commerce / Accounting
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://invoiless.com
- **Vendor API docs:** https://docs.invoiless.com/guide/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Invoices](actions/list-invoices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiless/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Invoiless. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Invoiless. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Invoiless. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Invoiless. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Invoiless. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Invoiless. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Invoiless. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from Invoiless. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Invoiless. |
| [Send Invoice](actions/send-invoice.md) | update | Sends an invoice to a customer in Invoiless. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Invoiless. |

