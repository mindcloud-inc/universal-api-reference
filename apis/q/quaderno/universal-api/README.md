# <img src="https://images.mindcloud.co/apps/icons/favicon_1773946710515.png" alt="Quaderno logo" width="28" height="28"> Quaderno: Universal API

Quaderno is tax compliance software that automates sales tax, VAT, and GST calculations, invoicing, and reporting for SaaS, ecommerce, and digital businesses worldwide.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quaderno/latest
- **Category:** Commerce / Accounting
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quaderno.io/
- **Vendor API docs:** https://developers.quaderno.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tax Codes](actions/list-tax-codes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quaderno/actions/list-tax-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Quaderno. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Quaderno. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from Quaderno. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact record from Quaderno. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Quaderno. |

### Credit Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credit Note](actions/create-credit-note.md) | create | Creates a credit note for an invoice in Quaderno. |
| [List Credit Notes](actions/list-credit-notes.md) | read | Retrieves credit notes from Quaderno. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Quaderno. |
| [Deliver Invoice](actions/deliver-invoice.md) | read | Delivers an invoice to the customer by email in Quaderno. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Quaderno. |
| [Mark Invoice Uncollectible](actions/mark-invoice-uncollectible.md) | update | Marks an invoice as uncollectible in Quaderno. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves an invoice from Quaderno. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Quaderno. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Record Invoice Payment](actions/record-invoice-payment.md) | create | Records a payment for an invoice in Quaderno. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Quaderno. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Quaderno. |
| [List Products](actions/list-products.md) | read | Retrieves product records from Quaderno. |
| [Retrieve Product](actions/retrieve-product.md) | read | Retrieves a product record from Quaderno. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Quaderno. |

### Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Receipt](actions/create-receipt.md) | create | Creates a paid receipt in Quaderno. |
| [Deliver Receipt](actions/deliver-receipt.md) | read | Delivers a receipt to the customer by email in Quaderno. |
| [List Receipts](actions/list-receipts.md) | read | Retrieves receipts from Quaderno. |
| [Retrieve Receipt](actions/retrieve-receipt.md) | read | Retrieves a receipt from Quaderno. |

### Recurring Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recurring Document](actions/create-recurring-document.md) | create | Creates a recurring billing document in Quaderno. |
| [List Recurring Documents](actions/list-recurring-documents.md) | read | Retrieves recurring billing documents from Quaderno. |

### Tax Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Codes](actions/list-tax-codes.md) | read | Retrieves supported tax codes from Quaderno. |

### Tax Id

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax ID](actions/create-tax-id.md) | create | Creates a registered tax ID in Quaderno. |
| [List Tax IDs](actions/list-tax-ids.md) | read | Retrieves registered tax IDs from Quaderno. |
| [Validate Tax ID](actions/validate-tax-id.md) | read | Validates a tax ID in Quaderno. |

