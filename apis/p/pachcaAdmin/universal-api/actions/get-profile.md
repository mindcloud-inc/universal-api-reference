# Pachca (Admin): Get Profile

Retrieves your profile from the Pachca Admin API.

```
POST https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pachca (Admin) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-profile/run', {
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
      "data": {
        "bot": true,
        "createdAt": "string",
        "department": {},
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": 1,
        "imageUrl": {},
        "inviteStatus": "string",
        "lastActivityAt": "string",
        "lastName": "Chen",
        "nickname": "Ava Chen",
        "phoneNumber": {},
        "role": "string",
        "sso": true,
        "suspended": true,
        "timeZone": "string",
        "title": {},
        "userStatus": {}
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.bot` | boolean |  |
| `data.createdAt` | string |  |
| `data.department` | object |  |
| `data.email` | string |  |
| `data.firstName` | string |  |
| `data.id` | number |  |
| `data.imageUrl` | object |  |
| `data.inviteStatus` | string |  |
| `data.lastActivityAt` | string |  |
| `data.lastName` | string |  |
| `data.nickname` | string |  |
| `data.phoneNumber` | object |  |
| `data.role` | string |  |
| `data.sso` | boolean |  |
| `data.suspended` | boolean |  |
| `data.timeZone` | string |  |
| `data.title` | object |  |
| `data.userStatus` | object |  |

## Native endpoint

Through the native Pachca (Admin) API, this operation is `GET /profile` (base URL `https://api.pachca.com/api/shared/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile.md) for the provider-specific parameters and requirements.

