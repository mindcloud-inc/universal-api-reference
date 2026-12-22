# FlowiseAI: Get Document Store

Retrieves a specific document store from FlowiseAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/get-document-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FlowiseAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/get-document-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/get-document-store/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Document store ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "embeddingConfig": "string",
      "id": "string",
      "loaders": "string",
      "name": "Ava Chen",
      "recordManagerConfig": "string",
      "status": "string",
      "updatedDate": "2026-05-07T12:00:00.000Z",
      "vectorStoreConfig": "string",
      "whereUsed": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDate` | date |  |
| `description` | string |  |
| `embeddingConfig` | string |  |
| `id` | string |  |
| `loaders` | string |  |
| `name` | string |  |
| `recordManagerConfig` | string |  |
| `status` | string |  |
| `updatedDate` | date |  |
| `vectorStoreConfig` | string |  |
| `whereUsed` | string |  |

## Native endpoint

Through the native FlowiseAI API, this operation is `GET /document-store/store/{id}` (base URL `https://cloud.flowiseai.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-store.md) for the provider-specific parameters and requirements.

