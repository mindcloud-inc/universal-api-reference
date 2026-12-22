# Upload to URL: Get File Information



```
POST https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/get-file-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Upload to URL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/get-file-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/get-file-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The unique identifier of the file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expires_at": "2026-05-07T12:00:00.000Z",
      "file_size": 1,
      "filename": "Ava Chen",
      "id": "string",
      "is_expired": true,
      "mime_type": "string",
      "public_url": "https://example.com",
      "retention_days": 1,
      "uploaded_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expires_at` | date |  |
| `file_size` | number |  |
| `filename` | string |  |
| `id` | string |  |
| `is_expired` | boolean |  |
| `mime_type` | string |  |
| `public_url` | string |  |
| `retention_days` | number |  |
| `uploaded_at` | date |  |

## Native endpoint

Through the native Upload to URL API, this operation is `GET /api/file/:file_id` (base URL `https://uploadtourl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-information.md) for the provider-specific parameters and requirements.

