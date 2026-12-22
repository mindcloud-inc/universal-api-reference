# Cursion: Get Schedule

Retrieves an existing schedule from Cursion.

```
POST https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cursion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduleId": "placeholder-schedule-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduleId": "placeholder-schedule-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduleId` | string | yes | The schedule identifier. Default: `placeholder-schedule-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alert": "string",
      "begin_date": "string",
      "crontab_id": "string",
      "extras": {},
      "frequency": "string",
      "id": "string",
      "page": "string",
      "periodic_task_id": "string",
      "site": "string",
      "status": "string",
      "task": "string",
      "task_type": "string",
      "time": "string",
      "time_created": "string",
      "timezone": "string",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alert` | string |  |
| `begin_date` | string |  |
| `crontab_id` | string |  |
| `extras` | object |  |
| `frequency` | string |  |
| `id` | string |  |
| `page` | string |  |
| `periodic_task_id` | string |  |
| `site` | string |  |
| `status` | string |  |
| `task` | string |  |
| `task_type` | string |  |
| `time` | string |  |
| `time_created` | string |  |
| `timezone` | string |  |
| `user` | string |  |

## Native endpoint

Through the native Cursion API, this operation is `GET /schedule/{{scheduleId}}` (base URL `https://api.cursion.dev/v1/ops`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule.md) for the provider-specific parameters and requirements.

