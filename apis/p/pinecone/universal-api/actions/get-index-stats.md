# Pinecone: Get Index Stats

Retrieves statistics for a Pinecone index.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/get-index-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/get-index-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/get-index-stats/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | object | no | A metadata filter to limit returned stats on supported indexes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dimension": 1,
      "indexFullness": 1,
      "memoryFullness": 1,
      "metric": "string",
      "storageFullness": 1,
      "totalVectorCount": 1,
      "vectorType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dimension` | number |  |
| `indexFullness` | number |  |
| `memoryFullness` | number |  |
| `metric` | string |  |
| `storageFullness` | number |  |
| `totalVectorCount` | number |  |
| `vectorType` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `POST {{credentials.indexHost}}/describe_index_stats` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-index-stats.md) for the provider-specific parameters and requirements.

