# Encodian - Barcode: QR Code - Read from Document



```
POST https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/qr-code-read-from-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Barcode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/qr-code-read-from-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileType": "0",
    "fileContent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/qr-code-read-from-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileType": "0",
      "fileContent": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileType` | string | yes | Source document format, such as PDF or DOCX. One of: `0`, `1`, `2`. |
| `fileContent` | string | yes | Base64 source document file content. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `barcodeReadConfidence` | string | no | Confidence level for QR code detection. |
| `startPage` | number | no | Page number to begin reading from. |
| `endPage` | number | no | Page number to end reading on. |
| `barcodeRemoveControlChars` | boolean | no | Remove recognized control characters from decoded values. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Errors": [
        "string"
      ],
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "OperationId": "string",
      "OperationStatus": "string",
      "qrCodes": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Errors` | array<string> |  |
| `HttpStatusCode` | number |  |
| `HttpStatusMessage` | string |  |
| `OperationId` | string |  |
| `OperationStatus` | string | Encodian operation status. |
| `qrCodes` | array<string> | QR code values detected in the document. |

## Native endpoint

Through the native Encodian - Barcode API, this operation is `POST /api/v1/Barcodes/ReadQrCodeFromDocument` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/qr-code-read-from-document.md) for the provider-specific parameters and requirements.

