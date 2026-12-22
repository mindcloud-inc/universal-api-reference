# DocMaker: Get Remaining Credits From Job Status

Retrieves remaining credits from a DocMaker job.

```
POST https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/get-remaining-credits-from-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocMaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/get-remaining-credits-from-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "7f901fa7-4cb5-46d3-9a83-c9f5a0c860a2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/get-remaining-credits-from-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "7f901fa7-4cb5-46d3-9a83-c9f5a0c860a2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The unique identifier of the DocMaker job. Example: `7f901fa7-4cb5-46d3-9a83-c9f5a0c860a2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "jobId": "string",
      "jsonRequest": "string",
      "name": "Ava Chen",
      "remaining_credits": 1,
      "result_file": "string",
      "route": "string",
      "status": "string",
      "status_code": 1,
      "updatedAt": 1,
      "userId": "string",
      "workflowID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | When the job was created. |
| `jobId` | string | The DocMaker job identifier. |
| `jsonRequest` | string | The request payload DocMaker stored for the job. |
| `name` | string | The output file name for the job. |
| `remaining_credits` | number | Remaining DocMaker credits after the job. |
| `result_file` | string | The generated file URL when available. |
| `route` | string | The DocMaker endpoint route that created the job. |
| `status` | string | The current DocMaker job status. |
| `status_code` | number | The HTTP-like status code reported by DocMaker. |
| `updatedAt` | number | When the job was last updated. |
| `userId` | string | The DocMaker user identifier for the job owner. |
| `workflowID` | string | The DocMaker workflow identifier for the job. |

## Native endpoint

Through the native DocMaker API, this operation is `GET /jobs/:jobId` (base URL `https://api.v2.docmaker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-remaining-credits-from-job-status.md) for the provider-specific parameters and requirements.

