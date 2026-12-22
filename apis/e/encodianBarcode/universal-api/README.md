# <img src="https://images.mindcloud.co/apps/icons/encodian_1777474065581.jpeg" alt="Encodian - Barcode logo" width="28" height="28"> Encodian - Barcode: Universal API

Create and read barcodes, QR codes, and Swiss QR codes using Encodian's Barcode API. File inputs are base64 strings; document reads may return an Operation ID for a follow-up status check.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianBarcode/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/flowr/
- **Vendor API docs:** https://api.apps-encodian.com/swagger/Barcode/swagger.json

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Barcode - Read Document Status](actions/barcode-read-document-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/barcode-read-document-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operationId": "string"
  }
}'
```

## Actions (11)

### Barcode Document Status

| Action | Operation | Description |
| --- | --- | --- |
| [Barcode - Read Document Status](actions/barcode-read-document-status.md) | read |  |

### Barcode Image

| Action | Operation | Description |
| --- | --- | --- |
| [Barcode - Create](actions/barcode-create.md) | create |  |

### Barcode Values

| Action | Operation | Description |
| --- | --- | --- |
| [Barcode - Read from Document](actions/barcode-read-from-document.md) | read |  |
| [Barcode - Read from Image](actions/barcode-read-from-image.md) | read |  |

### Qr Code Document Status

| Action | Operation | Description |
| --- | --- | --- |
| [QR Code - Read Document Status](actions/qr-code-read-document-status.md) | read |  |

### Qr Code Image

| Action | Operation | Description |
| --- | --- | --- |
| [QR Code - Create](actions/qr-code-create.md) | create |  |

### Qr Code Values

| Action | Operation | Description |
| --- | --- | --- |
| [QR Code - Read from Document](actions/qr-code-read-from-document.md) | read |  |
| [QR Code - Read from Image](actions/qr-code-read-from-image.md) | read |  |

### Swiss Qr Code Image

| Action | Operation | Description |
| --- | --- | --- |
| [Swiss QR Code - Create](actions/swiss-qr-code-create.md) | create |  |

### Swiss Qr Code Values

| Action | Operation | Description |
| --- | --- | --- |
| [Swiss QR Code - Read from Document](actions/swiss-qr-code-read-from-document.md) | read |  |
| [Swiss QR Code - Read from Image](actions/swiss-qr-code-read-from-image.md) | read |  |

