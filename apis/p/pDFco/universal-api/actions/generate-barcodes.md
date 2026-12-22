# PDF.co: Generate Barcodes

Creates barcodes in PDF.co.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/generate-barcodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/generate-barcodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "Code128",
    "value": "1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/generate-barcodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "Code128",
      "value": "1234567890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | Barcode symbology type. Example: `Code128`. |
| `value` | string | yes | Value to encode into barcode. Example: `1234567890`. |
| `name` | string | no | Optional output image file name. Example: `barcode.png`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits": 1,
      "duration": 1,
      "error": true,
      "name": "Ava Chen",
      "outputLinkValidTill": "https://example.com",
      "remainingCredits": 1,
      "status": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | number |  |
| `duration` | number |  |
| `error` | boolean |  |
| `name` | string |  |
| `outputLinkValidTill` | string |  |
| `remainingCredits` | number |  |
| `status` | number |  |
| `url` | string |  |

## Native endpoint

Through the native PDF.co API, this operation is `POST /barcode/generate` (base URL `https://api.pdf.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-barcodes.md) for the provider-specific parameters and requirements.

