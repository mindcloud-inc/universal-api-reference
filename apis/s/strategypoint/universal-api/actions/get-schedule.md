# Strategypoint: Get Schedule

Retrieves a schedule from Strategypoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/get-schedule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strategypoint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/get-schedule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/get-schedule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduleId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduleId` | number | yes | The unique schedule identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "enabled": true,
      "lastRun": "string",
      "name": "Ava Chen",
      "nextRun": "string",
      "recurrence": "string",
      "scheduleId": 1,
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the schedule is active. |
| `enabled` | boolean | Whether the schedule is enabled. |
| `lastRun` | string | The last run timestamp. |
| `name` | string | The schedule name. |
| `nextRun` | string | The next scheduled run timestamp. |
| `recurrence` | string | The recurrence rule for the schedule. |
| `scheduleId` | number | The unique schedule identifier. |
| `state` | string | The current schedule state. |

## Native endpoint

Through the native Strategypoint API, this operation is `GET /schedules/{scheduleId}` (base URL `https://app.clearpointstrategy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schedule.md) for the provider-specific parameters and requirements.

