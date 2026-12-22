# Better Stack Uptime: Get On-Call Calendar

Retrieves an on-call schedule from Better Stack Uptime.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/get-on-call-calendar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Stack Uptime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/get-on-call-calendar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/get-on-call-calendar/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduleId` | string | yes | On-call schedule ID. Use default for the team default schedule. |
| `date` | string | no | ISO-8601 date or date-time to inspect the schedule at a specific time. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Better Stack Uptime API returns.

## Native endpoint

Through the native Better Stack Uptime API, this operation is `GET /v2/on-calls/:scheduleId` (base URL `https://uptime.betterstack.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-on-call-calendar.md) for the provider-specific parameters and requirements.

