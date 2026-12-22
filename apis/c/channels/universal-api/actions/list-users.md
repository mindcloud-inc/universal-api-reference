# Channels: List Users

Retrieves users from Channels.

```
POST https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-users/run', {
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
      "": [
        {
          "doNotAcceptIncomingCalls": true,
          "enabled": true,
          "id": 1,
          "missedIncomingCallsNotification": true,
          "msisdns": [
            "string"
          ],
          "name": "Ava Chen",
          "privatePhoneNumber": "string",
          "role": "string",
          "roleId": 1,
          "state": "string",
          "surname": "Ava Chen",
          "username": "Ava Chen"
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
| `[].doNotAcceptIncomingCalls` | boolean |  |
| `[].enabled` | boolean |  |
| `[].id` | number |  |
| `[].missedIncomingCallsNotification` | boolean |  |
| `[].msisdns[]` | string |  |
| `[].name` | string |  |
| `[].privatePhoneNumber` | string |  |
| `[].role` | string |  |
| `[].roleId` | number |  |
| `[].state` | string |  |
| `[].surname` | string |  |
| `[].username` | string |  |

## Native endpoint

Through the native Channels API, this operation is `GET /api/v1/users` (base URL `https://api.channels.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

