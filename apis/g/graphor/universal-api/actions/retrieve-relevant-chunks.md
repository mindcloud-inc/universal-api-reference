# Graphor: Retrieve Relevant Chunks

Retrieves relevant document chunks from Graphor by semantic search.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphor/actions/retrieve-relevant-chunks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Graphor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphor/actions/retrieve-relevant-chunks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphor/actions/retrieve-relevant-chunks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `fileIds` | string | no | Optional list of file IDs to scope retrieval to specific documents. |
| `query` | string | yes | The semantic-search query used to retrieve relevant chunks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chunks": [
        {}
      ],
      "query": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chunks` | array<object> |  |
| `query` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Graphor API, this operation is `POST /prebuilt-rag` (base URL `https://sources.graphorlm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-relevant-chunks.md) for the provider-specific parameters and requirements.

