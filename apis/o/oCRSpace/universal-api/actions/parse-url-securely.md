# OCRSpace: Parse URL Securely



```
POST https://connect.mindcloud.co/v2/universal/apps/oCRSpace/actions/parse-url-securely/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OCRSpace `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oCRSpace/actions/parse-url-securely/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://dl.a9t9.com/ocr/solarcell.jpg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oCRSpace/actions/parse-url-securely/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://dl.a9t9.com/ocr/solarcell.jpg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of the remote image or PDF to parse. Default: `https://dl.a9t9.com/ocr/solarcell.jpg`. |
| `language` | string | no | Three-letter OCR language code. Default: `eng`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scale` | boolean | no | Upscale low-resolution scans before OCR. Default: `false`. |
| `detectOrientation` | boolean | no | Auto-rotate the document before OCR when needed. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "IsErroredOnProcessing": true,
      "OCRExitCode": 1,
      "ParsedResults": [
        {}
      ],
      "ProcessingTimeInMilliseconds": "string",
      "SearchablePDFURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `IsErroredOnProcessing` | boolean |  |
| `OCRExitCode` | number |  |
| `ParsedResults` | array<object> |  |
| `ProcessingTimeInMilliseconds` | string |  |
| `SearchablePDFURL` | string |  |

## Native endpoint

Through the native OCRSpace API, this operation is `POST /parse/image` (base URL `https://api.ocr.space`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-url-securely.md) for the provider-specific parameters and requirements.

