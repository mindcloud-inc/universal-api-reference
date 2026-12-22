# Amazing Marvin: Set Reminders

Sets one or more reminders in Amazing Marvin.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/set-reminders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazing Marvin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/set-reminders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reminders[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/set-reminders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reminders[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reminders[]` | array<object> | yes | Array of reminder objects to create or update. |
| `reminders[].time` | number | no | Unix timestamp for the reminder. |
| `reminders[].offset` | number | no | Minutes ahead of time to remind; use -1 for the Marvin default. |
| `reminders[].reminderId` | string | no | Unique reminder identifier, usually a task ID or random ID. |
| `reminders[].type` | string | no | Reminder type code such as T, M, DT, DP, or t. |
| `reminders[].title` | string | no | Reminder title shown in the notification. |
| `reminders[].snooze` | number | no | Snooze duration in minutes. |
| `reminders[].autoSnooze` | boolean | no | Whether the reminder should auto-snooze. |
| `reminders[].canTrack` | boolean | no | Whether the reminder can start time tracking. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native Amazing Marvin API, this operation is `POST /reminder/set` (base URL `https://serv.amazingmarvin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-reminders.md) for the provider-specific parameters and requirements.

