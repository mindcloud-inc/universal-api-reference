# Chroma Vector Store: Get Records

Retrieves collection records from Chroma by ID or metadata filter.

```
POST https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/get-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chroma Vector Store `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/get-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "database": "string",
    "tenant": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chromaVectorStore/actions/get-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "database": "string",
      "tenant": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes |  |
| `database` | string | yes |  |
| `ids[]` | array<string> | no | Optional IDs to fetch |
| `include[]` | array<string> | no | Optional record fields to include |
| `tenant` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documents": [
        "string"
      ],
      "embeddings": [
        [
          "string"
        ]
      ],
      "ids": [
        "string"
      ],
      "include": [
        "string"
      ],
      "metadatas": [
        {}
      ],
      "uris": [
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
| `documents` | array<string> |  |
| `embeddings` | array<array> |  |
| `ids` | array<string> |  |
| `include` | array<string> |  |
| `metadatas` | array<object> |  |
| `uris` | array<string> |  |

## Native endpoint

Through the native Chroma Vector Store API, this operation is `POST /api/v2/tenants/:tenant/databases/:database/collections/:collection_id/get` (base URL `https://api.trychroma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-records.md) for the provider-specific parameters and requirements.

