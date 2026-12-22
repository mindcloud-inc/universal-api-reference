# Milvus Vector Store: List Collections

Retrieves collections from Milvus Vector Store.

```
POST https://connect.mindcloud.co/v2/universal/apps/milvusVectorStore/actions/list-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Milvus Vector Store `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/milvusVectorStore/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/milvusVectorStore/actions/list-collections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dbName` | string | no | Database name that owns the collections to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": [
        "string"
      ],
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Response code. |
| `data` | array<string> | List of collection names. |
| `message` | string | Error message when the request fails. |

## Native endpoint

Through the native Milvus Vector Store API, this operation is `POST /v2/vectordb/collections/list` (base URL `https://{{credentials.clusterEndpoint}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collections.md) for the provider-specific parameters and requirements.

