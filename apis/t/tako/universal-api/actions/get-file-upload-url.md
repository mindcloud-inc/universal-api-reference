# Tako: Get File Upload URL

Retrieves a file upload URL from Tako.

```
POST https://connect.mindcloud.co/v2/universal/apps/tako/actions/get-file-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tako `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/get-file-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tako/actions/get-file-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileName` | string | yes | Name of the file you plan to upload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fields": {},
      "file_id": "string",
      "key": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fields` | object | Form fields required to complete the upload. |
| `file_id` | string | Generated Tako file ID. |
| `key` | string | Storage key for the uploaded file. |
| `url` | string | Presigned upload URL. |

## Native endpoint

Through the native Tako API, this operation is `GET /v1/beta/file_upload_url` (base URL `https://tako.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-upload-url.md) for the provider-specific parameters and requirements.

