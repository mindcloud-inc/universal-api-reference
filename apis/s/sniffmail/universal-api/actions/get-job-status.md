# Sniffmail: Get Job Status

Retrieves the status of a bulk verification job.

```
POST https://connect.mindcloud.co/v2/universal/apps/sniffmail/actions/get-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sniffmail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sniffmail/actions/get-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "job_abc123xyz"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sniffmail/actions/get-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "job_abc123xyz"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Provide the Sniffmail bulk job ID returned by Create Bulk Job. Example: `job_abc123xyz`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "job": {
        "completedAt": "string",
        "createdAt": "string",
        "errorMessage": "string",
        "id": "string",
        "invalidEmails": 1,
        "processedEmails": 1,
        "progress": 1,
        "status": "string",
        "totalEmails": 1,
        "validEmails": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `job.completedAt` | string | When Sniffmail completed the bulk job, if available. |
| `job.createdAt` | string | When Sniffmail created the bulk job. |
| `job.errorMessage` | string | Any provider error message attached to the job. |
| `job.id` | string | The Sniffmail bulk job identifier. |
| `job.invalidEmails` | number | How many job emails Sniffmail classified as invalid. |
| `job.processedEmails` | number | How many email addresses Sniffmail has already processed. |
| `job.progress` | number | The reported completion percentage for the job. |
| `job.status` | string | The current bulk job status. |
| `job.totalEmails` | number | How many email addresses were submitted in the job. |
| `job.validEmails` | number | How many job emails Sniffmail classified as valid. |

## Native endpoint

Through the native Sniffmail API, this operation is `GET /jobs/:jobId` (base URL `https://api.sniffmail.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-status.md) for the provider-specific parameters and requirements.

