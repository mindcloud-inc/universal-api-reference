# Outlign: Get Current User

Retrieves the current authenticated user from Outlign.

```
POST https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Outlign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/outlign/actions/get-current-user/run', {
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
      "avatar": {},
      "avatarUrl": {},
      "capacity": {},
      "colour": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "emailNotificationFrequency": "ava@example.com",
      "emailVerifiedAt": {},
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "isDemo": true,
      "isGuest": 1,
      "lastName": "Chen",
      "position": "string",
      "timezone": "string",
      "twoFactorRecoveryCodes": {},
      "twoFactorSecret": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | object |  |
| `avatarUrl` | object |  |
| `capacity` | object |  |
| `colour` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `emailNotificationFrequency` | string |  |
| `emailVerifiedAt` | object |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | number |  |
| `isDemo` | boolean |  |
| `isGuest` | number |  |
| `lastName` | string |  |
| `position` | string |  |
| `timezone` | string |  |
| `twoFactorRecoveryCodes` | object |  |
| `twoFactorSecret` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Outlign API, this operation is `GET /me` (base URL `https://go.outlign.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

