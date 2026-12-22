# Needle: Get Collection Stats

Retrieves statistics for a collection from Needle.

```
POST https://connect.mindcloud.co/v2/universal/apps/needle/actions/get-collection-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Needle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/needle/actions/get-collection-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/needle/actions/get-collection-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | ID of the collection to retrieve statistics for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "characters": 1,
      "chunksCount": 1,
      "dataStats": [
        {
          "bytes": 1,
          "files": 1,
          "status": "string"
        }
      ],
      "users": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `characters` | number |  |
| `chunksCount` | number |  |
| `dataStats` | array<object> |  |
| `dataStats[].bytes` | number |  |
| `dataStats[].files` | number |  |
| `dataStats[].status` | string |  |
| `users` | number |  |

## Native endpoint

Through the native Needle API, this operation is `GET /api/v1/collections/:collectionId/stats` (base URL `https://needle.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collection-stats.md) for the provider-specific parameters and requirements.

