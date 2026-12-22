# Xodo Sign: Get Bulk Job Status

Retrieves bulk job status from Xodo Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/get-bulk-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xodo Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/get-bulk-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulkSendingJobId": 1,
    "business_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/get-bulk-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulkSendingJobId": 1,
      "business_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulkSendingJobId` | number | yes | The bulk sending job ID to retrieve. |
| `business_id` | string | yes | The Xodo Sign business ID that owns the bulk job. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bulk_job_created_at": "2026-05-07T12:00:00.000Z",
      "bulk_job_owner": {},
      "cancelled_documents": 1,
      "completed_documents": 1,
      "document_count": 1,
      "in_progress_documents": 1,
      "origin_template": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bulk_job_created_at` | date | Creation timestamp of the bulk job in UTC. |
| `bulk_job_owner` | object | Owner metadata for the bulk job. |
| `cancelled_documents` | number | Number of cancelled documents in the bulk job. |
| `completed_documents` | number | Number of completed documents in the bulk job. |
| `document_count` | number | Number of documents successfully created by the bulk job. |
| `in_progress_documents` | number | Number of in-progress documents in the bulk job. |
| `origin_template` | object | Template metadata associated with the bulk job. |

## Native endpoint

Through the native Xodo Sign API, this operation is `GET /bulk_job/:bulkSendingJobId/status` (base URL `https://api.eversign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-job-status.md) for the provider-specific parameters and requirements.

