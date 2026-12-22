# Picnie: Transcribe Image

Retrieves OCR text from an image in Picnie.

```
POST https://connect.mindcloud.co/v2/universal/apps/picnie/actions/transcribe-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picnie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/transcribe-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "imageUrl": "https://example.com",
    "method": "Original",
    "language": "Original"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picnie/actions/transcribe-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "imageUrl": "https://example.com",
      "method": "Original",
      "language": "Original"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project ID for the OCR operation. |
| `imageUrl` | string | yes | Image URL to transcribe. |
| `method` | string | yes | OCR method. The docs example uses Original. Default: `Original`. |
| `language` | string | yes | OCR language. The docs example uses Original. Default: `Original`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "message": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | boolean |  |
| `message` | string |  |
| `text` | string |  |

## Native endpoint

Through the native Picnie API, this operation is `POST /transcribe-image` (base URL `https://picnie.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transcribe-image.md) for the provider-specific parameters and requirements.

