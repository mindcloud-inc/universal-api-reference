# Scrape do: Get async job details

Retrieves async job details from Scrape do.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-async-job-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape do `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-async-job-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-async-job-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobID` | string | yes | The async job identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AcquiredConcurrency": 1,
      "Canceled": true,
      "EndTime": "string",
      "JobID": "string",
      "LimitConcurrency": 1,
      "StartTime": "string",
      "Status": "string",
      "TaskIDs": [
        "string"
      ],
      "Tasks": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AcquiredConcurrency` | number | Concurrency consumed by the job. |
| `Canceled` | boolean | Whether the job was canceled. |
| `EndTime` | string | Job end timestamp. |
| `JobID` | string | Job identifier. |
| `LimitConcurrency` | number | Configured job concurrency limit. |
| `StartTime` | string | Job start timestamp. |
| `Status` | string | Job execution status. |
| `TaskIDs` | array<string> | Task identifiers in the job. |
| `Tasks` | array<object> | Task status records. |

## Native endpoint

Through the native Scrape do API, this operation is `GET https://q.scrape.do/api/v1/jobs/:jobID` (base URL `https://api.scrape.do`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-async-job-details.md) for the provider-specific parameters and requirements.

