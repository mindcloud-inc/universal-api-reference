# Vybit: Update Reminder



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/update-reminder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/update-reminder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string",
    "reminderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/update-reminder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string",
      "reminderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cron` | string | no | Updated cron expression |
| `imageUrl` | string | no | Updated image URL |
| `key` | string | yes | The unique key of the vybit. |
| `linkUrl` | string | no | Updated link URL |
| `log` | string | no | Updated log content |
| `message` | string | no | Updated notification message |
| `reminderId` | string | yes | The unique ID of the reminder. |
| `timeZone` | string | no | Updated IANA time zone |

## Response

```json
{
  "success": true,
  "data": [
    {
      "reminder": {},
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `reminder` | object |  |
| `result` | number |  |

## Native endpoint

Through the native Vybit API, this operation is `PATCH /vybit/{{key}}/reminders/{{reminderId}}` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-reminder.md) for the provider-specific parameters and requirements.

