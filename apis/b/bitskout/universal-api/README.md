# <img src="https://images.mindcloud.co/apps/icons/bitskout_1774878283603.png" alt="Bitskout logo" width="28" height="28"> Bitskout: Universal API

Extract data from documents, emails, and text with AI plugins

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bitskout/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bitskout.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/bitskout/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Plugins](actions/list-plugins.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/list-plugins/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Barcode Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Barcode from File](actions/extract-barcode-from-file.md) | create | Extracts barcode values from a file with Bitskout. |

### Bill Of Lading Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data from Bill of Lading](actions/extract-data-from-bill-of-lading.md) | create | Extracts bill of lading data with a Bitskout plugin. |

### Business Card Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data from Business Cards](actions/extract-data-from-business-cards.md) | create | Extracts business card data with a Bitskout plugin. |

### Cold Email Response Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Response to Cold Email](actions/detect-response-to-cold-email.md) | create | Detects responses to cold emails with Bitskout. |

### Document Type Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Document Type](actions/detect-document-type.md) | create | Detects a document type with Bitskout. |

### Haro Query Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data from HARO Query](actions/extract-data-from-haro-query.md) | create | Extracts HARO query data with a Bitskout plugin. |

### Invoice Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data from Invoice](actions/extract-data-from-invoice.md) | create | Extracts invoice data with a Bitskout plugin. |

### Plugin

| Action | Operation | Description |
| --- | --- | --- |
| [List Plugins](actions/list-plugins.md) | read | Retrieves the available plugins from Bitskout. |

### Plugin Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Plugin for File](actions/run-plugin-for-file.md) | create | Runs a Bitskout plugin on a file. |
| [Run Plugin for Text](actions/run-plugin-for-text.md) | create | Runs a Bitskout plugin on text. |

### Purchase Order Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data from Purchase Order](actions/extract-data-from-purchase-order.md) | create | Extracts purchase order data with a Bitskout plugin. |

### Qr Code Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract QR Code from Document](actions/extract-qr-code-from-document.md) | create | Extracts QR code values from a document with Bitskout. |

### Resume Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data from CV](actions/extract-data-from-cv.md) | create | Extracts CV data with a Bitskout plugin. |

