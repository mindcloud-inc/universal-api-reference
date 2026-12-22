# NeverBounce: Start Job

Updates an existing NeverBounce job by starting verification.

```
POST https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/start-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NeverBounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/start-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neverBounce/actions/start-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | number | yes | NeverBounce job identifier. |
| `runSample` | boolean | no | Run the sample flow before processing the full job. |
| `allowManualReview` | boolean | no | Allow NeverBounce manual review for this job run. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "executionTime": 1,
      "queueId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `executionTime` | number |  |
| `queueId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native NeverBounce API, this operation is `POST /jobs/start` (base URL `https://api.neverbounce.com/v4.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-job.md) for the provider-specific parameters and requirements.

