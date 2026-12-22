# Action1: Get Current User Settings

Retrieves current user settings from Action1.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-current-user-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-current-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/get-current-user-settings/run', {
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
      "email": "ava@example.com",
      "emailVerified": "ava@example.com",
      "enabled": "string",
      "firstName": "Ava",
      "id": "string",
      "identityProvider": "string",
      "impersonating": "string",
      "lastName": "Chen",
      "mfa": "string",
      "phone": "string",
      "roles": "string",
      "self": "string",
      "sessionTimeout": 1,
      "system": "string",
      "systemRole": "string",
      "timezone": "string",
      "type": "string",
      "userType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `emailVerified` | string |  |
| `enabled` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `identityProvider` | string |  |
| `impersonating` | string |  |
| `lastName` | string |  |
| `mfa` | string |  |
| `phone` | string |  |
| `roles` | string |  |
| `self` | string |  |
| `sessionTimeout` | number |  |
| `system` | string |  |
| `systemRole` | string |  |
| `timezone` | string |  |
| `type` | string |  |
| `userType` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /me` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user-settings.md) for the provider-specific parameters and requirements.

