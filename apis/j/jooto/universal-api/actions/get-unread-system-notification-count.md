# Jooto: Get Unread System Notification Count



```
POST https://connect.mindcloud.co/v2/universal/apps/jooto/actions/get-unread-system-notification-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jooto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jooto/actions/get-unread-system-notification-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jooto/actions/get-unread-system-notification-count/run', {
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
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Unread system notification count. |

## Native endpoint

Through the native Jooto API, this operation is `GET /api/v1/system_notifications/get_number_of_unread_system_notifications` (base URL `https://app.jooto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-unread-system-notification-count.md) for the provider-specific parameters and requirements.

