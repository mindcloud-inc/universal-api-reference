# PDFCrowd: Convert HTML String to Image

Creates an image from an HTML string in PDFCrowd.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFCrowd/actions/convert-html-string-to-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDFCrowd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFCrowd/actions/convert-html-string-to-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFCrowd/actions/convert-html-string-to-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Raw HTML markup to convert into an image file. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `outputFormat` | string | no | Image output format such as png, jpg, webp, gif, or tiff. Default: `png`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        [
          1
        ]
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<number> |  |
| `type` | string |  |

## Native endpoint

Through the native PDFCrowd API, this operation is `POST https://api.pdfcrowd.com/convert/24.04/` (base URL `https://api.pdfcrowd.com/convert/24.04/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-html-string-to-image.md) for the provider-specific parameters and requirements.

