# Api2Convert: List Job Threads

Retrieves processing threads for a job from Api2Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/list-job-threads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Api2Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/list-job-threads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/list-job-threads/run', {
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
| `jobId` | string | yes | Unique identifier of the job whose threads should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "exec_time": 1,
      "hash": "string",
      "info": "string",
      "modified_at": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | Creation timestamp. |
| `exec_time` | number | Thread execution time in seconds. |
| `hash` | string | Thread identifier. |
| `info` | string | Additional thread information. |
| `modified_at` | string | Last modification timestamp. |
| `status` | number | Thread status code. |

## Native endpoint

Through the native Api2Convert API, this operation is `GET /jobs/:job_id/threads` (base URL `https://api.api2convert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-job-threads.md) for the provider-specific parameters and requirements.

