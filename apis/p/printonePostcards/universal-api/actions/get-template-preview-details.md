# Print.one Postcards: Get Template Preview Details

Retrieves template preview details from Print.one Postcards.

```
POST https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-template-preview-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Print.one Postcards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-template-preview-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "previewId": "string",
    "asPdf": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printonePostcards/actions/get-template-preview-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "previewId": "string",
      "asPdf": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `previewId` | string | yes | The ID of the preview |
| `asPdf` | boolean | yes | Whether the preview was rendered as a PDF |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        "string"
      ],
      "id": "string",
      "imageUrl": "https://example.com",
      "templateId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> |  |
| `id` | string |  |
| `imageUrl` | string |  |
| `templateId` | string |  |

## Native endpoint

Through the native Print.one Postcards API, this operation is `GET /v2/storage/template/preview/[:previewId]/details` (base URL `https://api.print.one`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-preview-details.md) for the provider-specific parameters and requirements.

