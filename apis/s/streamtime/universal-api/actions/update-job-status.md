# Streamtime: Update Job Status



```
POST https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/update-job-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Streamtime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/update-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "601",
    "jobStatusId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/update-job-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "601",
      "jobStatusId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | number | yes | Job ID Example: `601`. |
| `jobStatusId` | number | yes | Job Status ID (5=Paused, 1=In Play, 2=Done, 3=Deleted, 4=Archived) Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "modelSet": [
        "string"
      ],
      "primaryModel": {},
      "primaryModelClassName": "Ava Chen",
      "removedEntityIds": [
        "string"
      ],
      "syncKeyReplacementSet": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `modelSet` | array |  |
| `primaryModel` | object |  |
| `primaryModelClassName` | string |  |
| `removedEntityIds` | array |  |
| `syncKeyReplacementSet` | object |  |

## Native endpoint

Through the native Streamtime API, this operation is `PUT /jobs/:job_id/job_status` (base URL `https://api.streamtime.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-job-status.md) for the provider-specific parameters and requirements.

