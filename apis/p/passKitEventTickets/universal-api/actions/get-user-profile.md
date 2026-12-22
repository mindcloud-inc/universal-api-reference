# PassKit Event Tickets: Get User Profile

Retrieves your user profile from PassKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/get-user-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Event Tickets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/get-user-profile/run', {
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
      "companyId": "string",
      "companyName": "Ava Chen",
      "companyStatus": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "expiresAt": "string",
      "regionId": "string",
      "userId": "string",
      "username": "Ava Chen",
      "userPermissions": "string",
      "userStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | string |  |
| `companyName` | string |  |
| `companyStatus` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `expiresAt` | string |  |
| `regionId` | string |  |
| `userId` | string |  |
| `username` | string |  |
| `userPermissions` | string |  |
| `userStatus` | string |  |

## Native endpoint

Through the native PassKit Event Tickets API, this operation is `GET /user/profile` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-profile.md) for the provider-specific parameters and requirements.

