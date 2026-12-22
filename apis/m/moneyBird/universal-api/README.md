# <img src="https://images.mindcloud.co/apps/icons/money-bird_1773333158308.png" alt="MoneyBird logo" width="28" height="28"> MoneyBird: Universal API

Manage contacts, invoices, estimates, products, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moneyBird/latest
- **Category:** Commerce / Accounting
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.moneybird.com/
- **Vendor API docs:** https://developer.moneybird.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Administrations](actions/list-administrations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/list-administrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [List Administrations](actions/list-administrations.md) | read | Retrieves administrations from MoneyBird. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in MoneyBird. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from MoneyBird. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from MoneyBird. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in MoneyBird. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create General Document](actions/create-general-document.md) | create | Creates a new general document in MoneyBird. |
| [Get General Document](actions/get-general-document.md) | read | Retrieves a general document from MoneyBird. |
| [List General Documents](actions/list-general-documents.md) | read | Retrieves general documents from MoneyBird. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Invoice](actions/create-sales-invoice.md) | create | Creates a new sales invoice in MoneyBird. |
| [Get Sales Invoice](actions/get-sales-invoice.md) | read | Retrieves a sales invoice from MoneyBird. |
| [List Sales Invoices](actions/list-sales-invoices.md) | read | Retrieves sales invoices from MoneyBird. |
| [Send Sales Invoice](actions/send-sales-invoice.md) | update | Sends an existing sales invoice from MoneyBird. |
| [Update Sales Invoice](actions/update-sales-invoice.md) | update | Updates an existing sales invoice in MoneyBird. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in MoneyBird. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from MoneyBird. |
| [List Products](actions/list-products.md) | read | Retrieves products from MoneyBird. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in MoneyBird. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create | Creates a new estimate in MoneyBird. |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves an estimate from MoneyBird. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves estimates from MoneyBird. |
| [Send Estimate](actions/send-estimate.md) | update | Sends an existing estimate from MoneyBird. |
| [Update Estimate](actions/update-estimate.md) | update | Updates an existing estimate in MoneyBird. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in MoneyBird. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from MoneyBird. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in MoneyBird. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from MoneyBird. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from MoneyBird. |

