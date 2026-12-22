# PDF4me Image: Read Barcode from Image

Retrieves barcode data from an image in PDF4me Image.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/read-barcode-from-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF4me Image `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/read-barcode-from-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docContent": "string",
    "docName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/read-barcode-from-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docContent": "string",
      "docName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docContent` | string | yes | Base64-encoded source image content. |
| `docName` | string | yes | Filename for the source image. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "barcode": "string",
      "jobId": "string",
      "traceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `barcode` | string | Decoded barcode or QR code value. |
| `jobId` | string | Provider job identifier when available. |
| `traceId` | string | Provider trace identifier for the scan request. |

## Native endpoint

Through the native PDF4me Image API, this operation is `POST /ReadBarcodesfromImage` (base URL `https://api.pdf4me.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-barcode-from-image.md) for the provider-specific parameters and requirements.

