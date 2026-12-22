# FlowiseAI: Delete Document Store Vector Store

Deletes vector store data from a FlowiseAI document store.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/delete-document-store-vector-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FlowiseAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/delete-document-store-vector-store/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/delete-document-store-vector-store/run', {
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
| `id` | string | yes | Document store ID for vector store deletion. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native FlowiseAI API returns.

## Native endpoint

Through the native FlowiseAI API, this operation is `DELETE /document-store/vectorstore/{id}` (base URL `https://cloud.flowiseai.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-document-store-vector-store.md) for the provider-specific parameters and requirements.

