# api4ai: Extract Text with OCR from File

Extracts text from an image file in api4ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/extract-text-with-ocr-from-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a api4ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/extract-text-with-ocr-from-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/extract-text-with-ocr-from-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image` | file | yes | Image file to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": {
        "entities": {
          "kind": "string",
          "name": "Ava Chen",
          "objects": [
            {}
          ]
        },
        "height": 1,
        "md5": "string",
        "name": "Ava Chen",
        "status": {
          "code": "string",
          "message": "string"
        },
        "width": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | OCR results. |
| `results.entities.kind` | string | Detected entity kind. |
| `results.entities.name` | string | Detected entity name. |
| `results.entities.objects` | array<object> | Detected text objects. |
| `results.height` | number | Input image height in pixels. |
| `results.md5` | string | Processed image content hash. |
| `results.name` | string | Processed image name. |
| `results.status.code` | string | Processing status code. |
| `results.status.message` | string | Processing status message. |
| `results.width` | number | Input image width in pixels. |

## Native endpoint

Through the native api4ai API, this operation is `POST /ocr/v1/results` (base URL `https://api4ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text-with-ocr-from-file.md) for the provider-specific parameters and requirements.

