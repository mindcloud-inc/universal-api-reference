# FlowiseAI: List Document Store Chunks

Retrieves chunks from a FlowiseAI document loader.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/list-document-store-chunks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FlowiseAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/list-document-store-chunks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "loaderId": "string",
    "pageNo": 1,
    "storeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/list-document-store-chunks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "loaderId": "string",
      "pageNo": 1,
      "storeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `loaderId` | string | yes | Document loader ID within the document store. |
| `pageNo` | number | yes | Pagination number for document store chunks. |
| `storeId` | string | yes | Document store ID for chunk listing. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chunks": [
        {}
      ],
      "count": 1,
      "currentPage": 1,
      "description": "string",
      "file": {},
      "storeName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chunks` | array<object> |  |
| `count` | number |  |
| `currentPage` | number |  |
| `description` | string |  |
| `file` | object |  |
| `storeName` | string |  |

## Native endpoint

Through the native FlowiseAI API, this operation is `GET /document-store/chunks/{storeId}/{loaderId}/{pageNo}` (base URL `https://cloud.flowiseai.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-document-store-chunks.md) for the provider-specific parameters and requirements.

