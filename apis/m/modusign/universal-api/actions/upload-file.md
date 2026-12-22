# Modusign: Upload File

Uploads a file to Modusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/modusign/actions/upload-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modusign/actions/upload-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modusign/actions/upload-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "filename": "Ava Chen",
      "id": "string",
      "mimeType": "string",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | The creation timestamp. |
| `filename` | string | The uploaded file name. |
| `id` | string | The uploaded file ID. |
| `mimeType` | string | The uploaded file MIME type. |
| `size` | number | The uploaded file size in bytes. |

## Native endpoint

Through the native Modusign API, this operation is `POST /files` (base URL `https://api.modusign.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-file.md) for the provider-specific parameters and requirements.

