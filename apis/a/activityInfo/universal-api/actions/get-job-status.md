# ActivityInfo: Get Job Status

Retrieves a job's status from ActivityInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-job-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-job-status/run', {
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
| `jobId` | string | yes | ActivityInfo long-running job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "descriptor": {},
      "error": {},
      "id": "string",
      "jobResult": {},
      "percentComplete": 1,
      "state": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `descriptor` | object | Job descriptor. |
| `error` | object | Failure reason, when failed. |
| `id` | string | Job ID. |
| `jobResult` | object | Job result. |
| `percentComplete` | number | Completion percentage. |
| `state` | string | Job state. |
| `userId` | string | User that started the job. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/jobs/:jobId` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-status.md) for the provider-specific parameters and requirements.

