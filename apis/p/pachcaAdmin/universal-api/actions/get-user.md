# Pachca (Admin): Get User

Retrieves a user from the Pachca Admin API.

```
POST https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pachca (Admin) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The Pachca user ID. |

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

Through the native Pachca (Admin) API, this operation is `GET /users/:id` (base URL `https://api.pachca.com/api/shared/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

