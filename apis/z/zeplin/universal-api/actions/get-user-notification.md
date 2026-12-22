# Zeplin: Get User Notification

Retrieves an user notification from Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-user-notification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-user-notification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "notificationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-user-notification/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "notificationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `notificationId` | string | yes | Notification id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "actor": {},
      "context": {},
      "id": "string",
      "is_read": true,
      "resource": {},
      "timestamp": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `actor` | object |  |
| `context` | object |  |
| `id` | string |  |
| `is_read` | boolean |  |
| `resource` | object |  |
| `timestamp` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Zeplin API, this operation is `GET /users/me/notifications/{notification_id}` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-notification.md) for the provider-specific parameters and requirements.

