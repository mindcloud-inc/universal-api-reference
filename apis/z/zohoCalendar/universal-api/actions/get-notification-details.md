# Zoho Calendar: Get Notification Details

Retrieves notification details from Zoho Calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCalendar/actions/get-notification-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Calendar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCalendar/actions/get-notification-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCalendar/actions/get-notification-details/run', {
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
      "notification": [
        {
          "agendanotify": "string",
          "emailformat": "ava@example.com",
          "notifyemail": "ava@example.com",
          "remindernotify": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `notification[].agendanotify` | string |  |
| `notification[].emailformat` | string |  |
| `notification[].notifyemail` | string |  |
| `notification[].remindernotify` | string |  |

## Native endpoint

Through the native Zoho Calendar API, this operation is `GET /notification` (base URL `https://calendar.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notification-details.md) for the provider-specific parameters and requirements.

