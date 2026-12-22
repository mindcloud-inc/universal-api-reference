# DocuPipe: Get Job Count

Retrieves the job count from DocuPipe.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/get-job-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPipe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/get-job-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/get-job-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeDailyUsage` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dailyUsage": [
        {}
      ],
      "summaryAllTime": {},
      "summaryRecent": {},
      "totalVisibleJobs": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dailyUsage` | array<object> | Daily credit usage broken down by job type. |
| `summaryAllTime` | object | Summary of the total number of jobs and credits used by job type (deleted jobs count as well). |
| `summaryRecent` | object | Summary of the recent (since last billing cycle) number of jobs and credits used by job type. |
| `totalVisibleJobs` | number | Total number of visible jobs (not deleted). |

## Native endpoint

Through the native DocuPipe API, this operation is `GET /jobs/summary` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-count.md) for the provider-specific parameters and requirements.

