# Pinecone: List Restore Jobs

Retrieves restore jobs for Pinecone backups.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-restore-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-restore-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-restore-jobs/run', {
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
          "completed_at": "2026-05-07T12:00:00.000Z",
          "created_at": "2026-05-07T12:00:00.000Z",
          "percent_complete": 1,
          "restore_job_id": "string",
          "status": "string",
          "target_index_id": "string",
          "target_index_name": "Ava Chen"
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
| `data[].completed_at` | date |  |
| `data[].created_at` | date |  |
| `data[].percent_complete` | number |  |
| `data[].restore_job_id` | string |  |
| `data[].status` | string |  |
| `data[].target_index_id` | string |  |
| `data[].target_index_name` | string |  |
| `pagination.next` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET /restore-jobs` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-restore-jobs.md) for the provider-specific parameters and requirements.

