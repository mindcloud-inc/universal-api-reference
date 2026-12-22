# Pinecone: Describe Restore Job

Retrieves details for a restore job from Pinecone.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-restore-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-restore-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "7df5ef34-c22d-4bbc-89fb-2706f450fe53"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-restore-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "7df5ef34-c22d-4bbc-89fb-2706f450fe53"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The ID of the restore job to describe. Example: `7df5ef34-c22d-4bbc-89fb-2706f450fe53`. |

## Response

```json
{
  "success": true,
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
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backup_id` | string |  |
| `completed_at` | date |  |
| `created_at` | date |  |
| `percent_complete` | number |  |
| `restore_job_id` | string |  |
| `status` | string |  |
| `target_index_id` | string |  |
| `target_index_name` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET /restore-jobs/:job_id` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-restore-job.md) for the provider-specific parameters and requirements.

