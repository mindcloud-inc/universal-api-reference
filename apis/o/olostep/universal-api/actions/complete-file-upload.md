# Olostep: Complete File Upload

Completes a file upload in Olostep.

```
POST https://connect.mindcloud.co/v2/universal/apps/olostep/actions/complete-file-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Olostep `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/olostep/actions/complete-file-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "file_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/olostep/actions/complete-file-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "file_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The ID of the uploaded file to finalize. Example: `file_123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bytes": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "filename": "Ava Chen",
      "id": "string",
      "object": "string",
      "purpose": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bytes` | number | The uploaded file size in bytes. |
| `created` | date | Unix timestamp when the file was created. |
| `filename` | string | The uploaded filename. |
| `id` | string | The file ID. |
| `object` | string | The returned object type. |
| `purpose` | string | The file purpose. |
| `status` | string | The file processing status. |

## Native endpoint

Through the native Olostep API, this operation is `POST /v1/files/[:file_id]/complete` (base URL `https://api.olostep.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/complete-file-upload.md) for the provider-specific parameters and requirements.

