# SignalWire: Retrieve Chunk

Retrieves a chunk from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/retrieve-chunk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/retrieve-chunk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string",
    "chunkId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/retrieve-chunk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string",
      "chunkId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | Unique ID of the parent Document. |
| `chunkId` | string | yes | Unique ID of a Chunk. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "datasphere_document_id": "string",
      "id": "string",
      "project_id": "string",
      "status": "string",
      "tags": [
        "string"
      ],
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Content of the chunk |
| `created_at` | date | Chunk Creation Date. |
| `datasphere_document_id` | string | Unique ID of the chunk's datasphere document. |
| `id` | string | Unique ID of the chunk. |
| `project_id` | string | Unique ID of the project. |
| `status` | string | Status of the chunk. |
| `tags` | array<string> | The tags of the document associated with the chunk. |
| `updated_at` | date | Chunk Update Date. |

## Native endpoint

Through the native SignalWire API, this operation is `GET /datasphere/documents/{documentId}/chunks/{chunkId}` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-chunk.md) for the provider-specific parameters and requirements.

