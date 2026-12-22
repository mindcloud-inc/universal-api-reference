# PagePixels: Get Website Domain Research Job Status



```
POST https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-website-domain-research-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PagePixels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-website-domain-research-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-website-domain-research-job-status/run', {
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
| `jobId` | string | yes | The PagePixels domain research job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedDomains": 1,
      "failedDomains": 1,
      "jobId": "string",
      "name": "Ava Chen",
      "percentComplete": 1,
      "status": "string",
      "totalDomains": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedDomains` | number | The number of domains processed successfully so far. |
| `failedDomains` | number | The number of domains that failed processing. |
| `jobId` | string | The unique identifier for the domain research job. |
| `name` | string | The name of the domain research job. |
| `percentComplete` | number | The completion percentage reported by PagePixels. |
| `status` | string | The current provider status for the job. |
| `totalDomains` | number | The total number of domains included in the job. |

## Native endpoint

Through the native PagePixels API, this operation is `GET /api/domain_research_requests/:job_id/status` (base URL `https://api.pagepixels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-website-domain-research-job-status.md) for the provider-specific parameters and requirements.

