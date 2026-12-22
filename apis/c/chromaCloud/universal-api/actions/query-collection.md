# Chroma Cloud: Query collection

Queries a collection in Chroma Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/query-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chroma Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/query-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "queryEmbeddings[]": [
      [
        "string"
      ]
    ]
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chromaCloud/actions/query-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "queryEmbeddings[]": [["string"]]
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | Collection UUID. |
| `queryEmbeddings[]` | array<array> | yes | Query embedding vectors. |
| `nResults` | number | no |  |
| `include[]` | array<string> | no |  |
| `where` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "distances": [
        [
          "string"
        ]
      ],
      "documents": [
        [
          "string"
        ]
      ],
      "embeddings": [
        [
          "string"
        ]
      ],
      "ids": [
        [
          "string"
        ]
      ],
      "include": [
        "string"
      ],
      "metadatas": [
        [
          "string"
        ]
      ],
      "uris": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `distances` | array<array> |  |
| `documents` | array<array> |  |
| `embeddings` | array<array> |  |
| `ids` | array<array> |  |
| `include` | array<string> |  |
| `metadatas` | array<array> |  |
| `uris` | array<array> |  |

## Native endpoint

Through the native Chroma Cloud API, this operation is `POST /api/v2/tenants/:tenant/databases/:database/collections/:collection_id/query` (base URL `https://api.trychroma.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/query-collection.md) for the provider-specific parameters and requirements.

