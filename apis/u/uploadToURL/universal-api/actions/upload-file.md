# Upload to URL: Upload File



```
POST https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/upload-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Upload to URL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/upload-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/upload-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | The file to upload (multipart form-data). |
| `expiryDays` | string | no | Number of days before the file expires. Default is 30. Default: `30`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits_remaining": 1,
      "expires_at": "2026-05-07T12:00:00.000Z",
      "filename": "Ava Chen",
      "id": "string",
      "size": 1,
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_remaining` | number |  |
| `expires_at` | date |  |
| `filename` | string |  |
| `id` | string |  |
| `size` | number |  |
| `status` | string |  |
| `url` | string | Public CDN URL of uploaded file |

## Native endpoint

Through the native Upload to URL API, this operation is `POST /api/upload` (base URL `https://uploadtourl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-file.md) for the provider-specific parameters and requirements.

