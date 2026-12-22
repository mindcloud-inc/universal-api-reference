# Relevance AI: Retrieve Knowledge Set Rows



```
POST https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-knowledge-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Relevance AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-knowledge-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeSet": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-knowledge-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeSet": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeSet` | string | yes | The knowledge set id to read rows from. |
| `pageSize` | number | no | Maximum number of rows to return. Default: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "alias": "string",
      "data": {
        "email": "ava@example.com"
      },
      "document_id": "string",
      "insert_date_": "2026-05-07T12:00:00.000Z",
      "is_chunked": true,
      "is_vectorized": true,
      "knowledge_set": "string",
      "update_date_": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | The knowledge row ID. |
| `alias` | string | The row alias. |
| `data.email` | string | The email value stored in the row. |
| `document_id` | string | The document ID. |
| `insert_date_` | date | When the row was inserted. |
| `is_chunked` | boolean | Whether the row has been chunked. |
| `is_vectorized` | boolean | Whether the row has been vectorized. |
| `knowledge_set` | string | The knowledge set name. |
| `update_date_` | date | When the row was last updated. |

## Native endpoint

Through the native Relevance AI API, this operation is `POST /knowledge/list` (base URL `https://api-{{credentials.region}}.stack.tryrelevance.com/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-knowledge-rows.md) for the provider-specific parameters and requirements.

