# PDF.co: Read Barcodes

Reads barcodes from a file in PDF.co.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/read-barcodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/read-barcodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/barcode.png"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFco/actions/read-barcodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/barcode.png"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of image or PDF containing barcodes. Example: `https://example.com/barcode.png`. |
| `types` | string | no | Optional list of barcode types to detect. Example: `Code128`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "barcodes": [
        {}
      ],
      "credits": 1,
      "duration": 1,
      "error": true,
      "pageCount": 1,
      "remainingCredits": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `barcodes` | array<object> |  |
| `credits` | number |  |
| `duration` | number |  |
| `error` | boolean |  |
| `pageCount` | number |  |
| `remainingCredits` | number |  |
| `status` | number |  |

## Native endpoint

Through the native PDF.co API, this operation is `POST /barcode/read/from/url` (base URL `https://api.pdf.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-barcodes.md) for the provider-specific parameters and requirements.

