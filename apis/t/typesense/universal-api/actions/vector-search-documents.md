# Typesense: Vector Search Documents

Finds documents in Typesense using vector search.

```
POST https://connect.mindcloud.co/v2/universal/apps/typesense/actions/vector-search-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typesense `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typesense/actions/vector-search-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collection": "string",
    "q": "*",
    "queryBy": "string",
    "vectorQuery": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typesense/actions/vector-search-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collection": "string",
      "q": "*",
      "queryBy": "string",
      "vectorQuery": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collection` | string | yes | Collection name. |
| `q` | string | yes | Text query, often * for vector-only search. Default: `*`. |
| `queryBy` | string | yes | Fields to search. |
| `vectorQuery` | string | yes | Typesense vector_query parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "found": 1,
      "hits": [
        {}
      ],
      "out_of": 1,
      "response": {},
      "search_time_ms": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `found` | number |  |
| `hits` | array<object> |  |
| `out_of` | number |  |
| `response` | object |  |
| `search_time_ms` | number |  |

## Native endpoint

Through the native Typesense API, this operation is `GET /collections/{{collection}}/documents/search` (base URL `https://5brh8vz1lictf0jop-1.a2.typesense.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/vector-search-documents.md) for the provider-specific parameters and requirements.

