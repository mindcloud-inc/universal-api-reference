# Pinecone: List Index Backups

Retrieves backups for a Pinecone index.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-index-backups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-index-backups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-index-backups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "backup_id": "string",
          "cloud": "string",
          "created_at": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "dimension": 1,
          "name": "Ava Chen",
          "namespace_count": 1,
          "record_count": 1,
          "region": "string",
          "size_bytes": 1,
          "source_index_id": "string",
          "source_index_name": "Ava Chen",
          "status": "string"
        }
      ],
      "pagination": {
        "next": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].backup_id` | string |  |
| `data[].cloud` | string |  |
| `data[].created_at` | date |  |
| `data[].description` | string |  |
| `data[].dimension` | number |  |
| `data[].name` | string |  |
| `data[].namespace_count` | number |  |
| `data[].record_count` | number |  |
| `data[].region` | string |  |
| `data[].size_bytes` | number |  |
| `data[].source_index_id` | string |  |
| `data[].source_index_name` | string |  |
| `data[].status` | string |  |
| `pagination.next` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET /indexes/:index_name/backups` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-index-backups.md) for the provider-specific parameters and requirements.

