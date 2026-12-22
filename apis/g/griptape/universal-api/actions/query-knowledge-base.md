# Griptape: Query Knowledge Base

Queries a knowledge base in Griptape.

```
POST https://connect.mindcloud.co/v2/universal/apps/griptape/actions/query-knowledge-base/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Griptape `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/griptape/actions/query-knowledge-base/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": "string",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/griptape/actions/query-knowledge-base/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": "string",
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
| `knowledgeBaseId` | string | yes | The knowledge base ID to query. |
| `query` | string | yes | The search query to run against the knowledge base. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "created_by": "string",
      "entries": [
        {
          "id": "string",
          "meta": {},
          "namespace": "Ava Chen",
          "score": 1,
          "type": "string",
          "vector": [
            1
          ]
        }
      ],
      "knowledge_base_id": "string",
      "knowledge_base_query_id": "string",
      "query": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `created_by` | string |  |
| `entries[].id` | string |  |
| `entries[].meta` | object |  |
| `entries[].namespace` | string |  |
| `entries[].score` | number |  |
| `entries[].type` | string |  |
| `entries[].vector` | array<number> |  |
| `knowledge_base_id` | string |  |
| `knowledge_base_query_id` | string |  |
| `query` | string |  |

## Native endpoint

Through the native Griptape API, this operation is `POST /api/knowledge-bases/:knowledge_base_id/query` (base URL `https://cloud.griptape.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-knowledge-base.md) for the provider-specific parameters and requirements.

