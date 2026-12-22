# Open AI: Search Vector Store

Searches a vector store in Open AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/openAi/actions/search-vector-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openAi/actions/search-vector-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vector_store_id": "string",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openAi/actions/search-vector-store/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vector_store_id": "string",
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vector_store_id` | string | yes | The ID of the vector store to search. |
| `query` | string | yes | Natural language query used for semantic search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "nextPage": {},
      "object": "string",
      "searchQuery": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean |  |
| `nextPage` | object |  |
| `object` | string |  |
| `searchQuery[]` | string |  |

## Native endpoint

Through the native Open AI API, this operation is `POST v1/vector_stores/:vector_store_id/search` (base URL `https://api.openai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-vector-store.md) for the provider-specific parameters and requirements.

