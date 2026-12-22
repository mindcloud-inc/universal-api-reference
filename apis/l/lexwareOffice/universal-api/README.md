# <img src="https://images.mindcloud.co/apps/icons/lexware-office_1773327629072.png" alt="Lexware Office logo" width="28" height="28"> Lexware Office: Universal API

Create invoices, manage bookkeeping, banking, payroll, and taxes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lexwareOffice/latest
- **Category:** Commerce / Accounting
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://office.lexware.de/
- **Vendor API docs:** https://developers.lexware.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Profile Information](actions/retrieve-profile-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-profile-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a bookkeeping voucher file to Lexware Office. |
| [Upload File to Voucher](actions/upload-file-to-voucher.md) | create | Uploads a file to a voucher in Lexware Office. |

### Company Info

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Profile Information](actions/retrieve-profile-information.md) | read | Retrieves profile information from Lexware Office. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Lexware Office. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Lexware Office. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Lexware Office. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Lexware Office. |

### Credit Note Document

| Action | Operation | Description |
| --- | --- | --- |
| [Render Credit Note Document](actions/render-credit-note-document.md) | read | Retrieves a rendered credit note PDF from Lexware Office. |

### Credit Note File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Credit Note File](actions/download-credit-note-file.md) | read | Downloads a credit note file from Lexware Office. |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credit Note](actions/create-credit-note.md) | create | Creates a new credit note in Lexware Office. |
| [Retrieve Credit Note](actions/retrieve-credit-note.md) | read | Retrieves a credit note from Lexware Office. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a bookkeeping voucher file from Lexware Office. |

### Invoice Document

| Action | Operation | Description |
| --- | --- | --- |
| [Render Invoice Document](actions/render-invoice-document.md) | read | Retrieves a rendered invoice PDF from Lexware Office. |

### Invoice File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Invoice File](actions/download-invoice-file.md) | read | Downloads an invoice file from Lexware Office. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Lexware Office. |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read | Retrieves an invoice from Lexware Office. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates a new article in Lexware Office. |
| [Delete Article](actions/delete-article.md) | delete | Deletes an existing article from Lexware Office. |
| [List Articles](actions/list-articles.md) | read | Retrieves a list of articles from Lexware Office. |
| [Retrieve Article](actions/retrieve-article.md) | read | Retrieves an article from Lexware Office. |
| [Update Article](actions/update-article.md) | update | Updates an existing article in Lexware Office. |

### Order Confirmation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Confirmation](actions/create-order-confirmation.md) | create | Creates a new order confirmation in Lexware Office. |
| [Retrieve Order Confirmation](actions/retrieve-order-confirmation.md) | read | Retrieves an order confirmation from Lexware Office. |

### Order Confirmation Document

| Action | Operation | Description |
| --- | --- | --- |
| [Render Order Confirmation Document](actions/render-order-confirmation-document.md) | read | Retrieves a rendered order confirmation PDF from Lexware Office. |

### Order Confirmation File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Order Confirmation File](actions/download-order-confirmation-file.md) | read | Downloads an order confirmation file from Lexware Office. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Voucher Payments](actions/retrieve-voucher-payments.md) | read | Retrieves payment information for a voucher in Lexware Office. |

### Quotation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quotation](actions/create-quotation.md) | create | Creates a new quotation in Lexware Office. |
| [Retrieve Quotation](actions/retrieve-quotation.md) | read | Retrieves a quotation from Lexware Office. |

### Quotation Document

| Action | Operation | Description |
| --- | --- | --- |
| [Render Quotation Document](actions/render-quotation-document.md) | read | Retrieves a rendered quotation PDF from Lexware Office. |

### Quotation File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Quotation File](actions/download-quotation-file.md) | read | Downloads a quotation file from Lexware Office. |

### Voucher

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voucher](actions/create-voucher.md) | create | Creates a new voucher in Lexware Office. |
| [List Voucher Metadata](actions/list-voucher-metadata.md) | read | Retrieves and filters voucher metadata in Lexware Office. |
| [Retrieve Voucher](actions/retrieve-voucher.md) | read | Retrieves a voucher from Lexware Office. |
| [Update Voucher](actions/update-voucher.md) | update | Updates an existing voucher in Lexware Office. |

