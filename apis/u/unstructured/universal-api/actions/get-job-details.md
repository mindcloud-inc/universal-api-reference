# Unstructured: Get Job Details

Retrieves job details from Unstructured.

```
POST https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/get-job-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unstructured `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/get-job-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unstructured/actions/get-job-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedAt": "string",
      "completedFiles": 1,
      "createdAt": "string",
      "failedFiles": 1,
      "id": "string",
      "outputNodeFiles": [
        [
          {}
        ]
      ],
      "startedAt": "string",
      "status": "string",
      "totalFiles": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedAt` | string | Processing completion timestamp. |
| `completedFiles` | number | Completed file count. |
| `createdAt` | string | Creation timestamp. |
| `failedFiles` | number | Failed file count. |
| `id` | string | Job ID. |
| `outputNodeFiles[]` | array<object> | Output node files. |
| `startedAt` | string | Processing start timestamp. |
| `status` | string | Job status. |
| `totalFiles` | number | Total number of files in the job. |

## Native endpoint

Through the native Unstructured API, this operation is `GET /jobs/:job_id/details` (base URL `https://platform.unstructuredapp.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-details.md) for the provider-specific parameters and requirements.

