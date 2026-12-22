# Nightfall.ai: Upload File Chunk

Uploads a file chunk to Nightfall.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/upload-file-chunk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nightfall.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/upload-file-chunk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string",
    "uploadOffset": 1,
    "chunk": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/upload-file-chunk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string",
      "uploadOffset": 1,
      "chunk": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The upload UUID returned when the file upload was created. |
| `uploadOffset` | number | yes | Zero-based byte offset where this chunk should be written. |
| `chunk` | file | yes | Binary file chunk to upload. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Nightfall.ai API returns.

## Native endpoint

Through the native Nightfall.ai API, this operation is `PATCH /v3/upload/:fileId` (base URL `https://api.nightfall.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-file-chunk.md) for the provider-specific parameters and requirements.

