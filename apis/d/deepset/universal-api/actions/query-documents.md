# Deepset: Query Documents

Queries documents in a Deepset index.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepset/actions/query-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepset/actions/query-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexName": "Ava Chen",
    "query": "string",
    "workspaceName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepset/actions/query-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexName": "Ava Chen",
      "query": "string",
      "workspaceName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexName` | string | yes | deepset index name. |
| `query` | string | yes | Document query payload. |
| `workspaceName` | string | yes | deepset workspace name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "id": "string",
      "score": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `id` | string |  |
| `score` | number |  |

## Native endpoint

Through the native Deepset API, this operation is `POST /api/v1/workspaces/:workspace_name/indexes/:index_name/documents-query` (base URL `https://api.cloud.deepset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-documents.md) for the provider-specific parameters and requirements.

