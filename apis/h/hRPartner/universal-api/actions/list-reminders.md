# HR Partner: List Reminders



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-reminders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-reminders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-reminders/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "description": "string",
      "employee": {},
      "id": 1,
      "module": "string",
      "moduleId": 1,
      "notificationSent": true,
      "remindAt": "2026-05-07T12:00:00.000Z",
      "sendNotification": true,
      "setBy": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `description` | string |  |
| `employee` | object |  |
| `id` | number |  |
| `module` | string |  |
| `moduleId` | number |  |
| `notificationSent` | boolean |  |
| `remindAt` | date |  |
| `sendNotification` | boolean |  |
| `setBy` | object |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /reminders` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reminders.md) for the provider-specific parameters and requirements.

