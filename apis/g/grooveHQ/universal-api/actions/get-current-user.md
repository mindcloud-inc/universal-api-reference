# GrooveHQ: Get Current User

Retrieves the current user from GrooveHQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrooveHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/get-current-user/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "lastSignInAt": "2026-05-07T12:00:00.000Z",
      "links": {},
      "preferredMailboxId": "string",
      "role": "string",
      "state": "string",
      "subdomain": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | User creation timestamp. |
| `email` | string | Current user email. |
| `firstName` | string | Current user first name. |
| `id` | string | Current user identifier. |
| `lastName` | string | Current user last name. |
| `lastSignInAt` | date | Last sign-in timestamp. |
| `links` | object | Provider links for related resources. |
| `preferredMailboxId` | string | Preferred mailbox identifier. |
| `role` | string | Current user role. |
| `state` | string | Current user state. |
| `subdomain` | string | Workspace subdomain. |
| `username` | string | Current user username. |

## Native endpoint

Through the native GrooveHQ API, this operation is `GET /me` (base URL `https://api.groovehq.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

