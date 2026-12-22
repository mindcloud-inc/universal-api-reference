# <img src="https://images.mindcloud.co/apps/icons/alegra_1773666836795.png" alt="Alegra logo" width="28" height="28"> Alegra: Universal API

Alegra: manage contacts, items, sales invoices, bills, payments, company info, and webhook subscriptions from the Alegra API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/alegra/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.alegra.com
- **Vendor API docs:** https://developer.alegra.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alegra/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill](actions/create-bill.md) | create | Creates a new purchase bill in Alegra. |
| [Get Bill](actions/get-bill.md) | read | Retrieves a purchase bill from Alegra. |
| [List Bills](actions/list-bills.md) | read | Retrieves purchase bills from your Alegra account. |
| [Update Bill](actions/update-bill.md) | update | Updates an existing purchase bill in Alegra. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from your Alegra account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Alegra. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Alegra. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from your Alegra account. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Alegra account. |
| [Restore Contact](actions/restore-contact.md) | update | Restores a deleted contact in Alegra. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Alegra. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new sales invoice in Alegra. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing sales invoice from Alegra. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves a sales invoice from Alegra. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves sales invoices from your Alegra account. |
| [Send Invoice Email](actions/send-invoice-email.md) | create | Sends a sales invoice by email from Alegra. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing sales invoice in Alegra. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in Alegra. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from Alegra. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from your Alegra account. |
| [List Items](actions/list-items.md) | read | Retrieves items from your Alegra account. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Alegra. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in Alegra. |
| [Delete Payment](actions/delete-payment.md) | delete | Deletes an existing payment from Alegra. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from your Alegra account. |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from your Alegra account. |
| [Update Payment](actions/update-payment.md) | update | Updates an existing payment in Alegra. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in Alegra. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from Alegra. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from your Alegra account. |

