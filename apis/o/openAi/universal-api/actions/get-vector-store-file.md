# Open AI: Get Vector Store File

Retrieves a vector store file from Open AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/openAi/actions/get-vector-store-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openAi/actions/get-vector-store-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file_id": "file-9iKAYkbraQ7QHGmqhYnapo",
    "vector_store_id": "vs_69d92f86b7a48191ae62c4728fca7740"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openAi/actions/get-vector-store-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file_id": "file-9iKAYkbraQ7QHGmqhYnapo",
      "vector_store_id": "vs_69d92f86b7a48191ae62c4728fca7740"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file_id` | string | yes | Vector store file ID to retrieve. Default: `file-9iKAYkbraQ7QHGmqhYnapo`. |
| `vector_store_id` | string | yes | Vector store ID that owns the file. Default: `vs_69d92f86b7a48191ae62c4728fca7740`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "id": "string",
      "last_error": {},
      "object": "string",
      "status": "string",
      "usage_bytes": 1,
      "vector_store_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number | Creation timestamp. |
| `id` | string | Vector store file ID. |
| `last_error` | object | Last indexing error. |
| `object` | string | Object type. |
| `status` | string | Indexing status. |
| `usage_bytes` | number | Storage usage in bytes. |
| `vector_store_id` | string | Owning vector store ID. |

## Native endpoint

Through the native Open AI API, this operation is `GET v1/vector_stores/:vector_store_id/files/:file_id` (base URL `https://api.openai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vector-store-file.md) for the provider-specific parameters and requirements.

