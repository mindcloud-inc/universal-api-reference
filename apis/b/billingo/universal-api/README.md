# <img src="https://images.mindcloud.co/apps/icons/billingo_1776739451691.png" alt="Billingo logo" width="28" height="28"> Billingo: Universal API

Billingo is a Hungarian online invoicing and business administration platform. This integration connects to the Billingo API v3 for invoices, partners, products, spending records, bank accounts, organization data, utilities, and related read workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billingo/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.billingo.hu/
- **Vendor API docs:** https://developers.billingo.hu/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Server Time](actions/get-server-time.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-server-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bank Account](actions/get-bank-account.md) | read | Retrieves a bank account from Billingo. |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Retrieves bank account records from Billingo. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document record from Billingo. |
| [Get Document By Vendor ID](actions/get-document-by-vendor-id.md) | read | Retrieves a document from Billingo by vendor ID. |
| [List Documents](actions/list-documents.md) | read | Retrieves document records from your Billingo account. |

### Document Block

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Blocks](actions/list-document-blocks.md) | read | Retrieves document blocks from your Billingo account. |

### Document Export

| Action | Operation | Description |
| --- | --- | --- |
| [Poll Document Export](actions/poll-document-export.md) | read | Retrieves a document export status from Billingo. |

### Document Export File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Document Export](actions/download-document-export.md) | read | Retrieves an exported document file from Billingo. |

### Document Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Download Document](actions/download-document.md) | read | Retrieves a document PDF from Billingo. |

### Document Public Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Public URL](actions/get-document-public-url.md) | read | Retrieves a public document download URL from Billingo. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Document](actions/copy-document.md) | create | Creates a copy of a document in Billingo. |
| [Create Document From Proforma](actions/create-document-from-proforma.md) | create | Creates a document from a proforma in Billingo. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Send Document](actions/send-document.md) | create | Sends a document to email recipients in Billingo. |

### Exchange Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Currency Conversion Rate](actions/get-currency-conversion-rate.md) | read | Retrieves currency conversion rates from Billingo. |

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Export](actions/create-document-export.md) | create | Creates a new document export in Billingo. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Inventory Quantity](actions/get-product-inventory-quantity.md) | read | Retrieves product quantity from Billingo's default warehouse. |

### Legacy Id Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Legacy ID](actions/convert-legacy-id.md) | read | Retrieves a Billingo v3 ID from legacy ID. |

### Online Szamla Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Online Szamla Status](actions/get-document-online-szamla-status.md) | read | Retrieves a document Online Szamla status from Billingo. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from your Billingo account. |

### Partner

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner](actions/get-partner.md) | read |  |
| [List Partners](actions/list-partners.md) | read | Retrieves partner records from your Billingo account. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Payments](actions/get-document-payments.md) | read | Retrieves payment history for a document in Billingo. |

### Pos Print Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Print POS Document](actions/print-pos-document.md) | read | Retrieves a printable POS document from Billingo. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product record from Billingo. |
| [List Products](actions/list-products.md) | read | Retrieves product records from your Billingo account. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Reminders](actions/list-document-reminders.md) | read | Retrieves document reminders from Billingo by status. |

### Server Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Server Time](actions/get-server-time.md) | read | Retrieves the current server time from Billingo. |

### Spending

| Action | Operation | Description |
| --- | --- | --- |
| [Get Spending](actions/get-spending.md) | read | Retrieves a spending record from Billingo. |
| [List Spendings](actions/list-spendings.md) | read | Retrieves spending items from Billingo by due date. |

### Tax Number Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Tax Number](actions/check-tax-number.md) | read | Retrieves tax number validation details from Billingo. |

