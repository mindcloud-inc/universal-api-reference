# snapADDY: List Organization Users



```
POST https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/list-organization-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a snapADDY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/list-organization-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/list-organization-users/run', {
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
      "id": "string",
      "isAdmin": true,
      "isTerminalUser": true,
      "name": "Ava Chen",
      "organizationId": "string",
      "organizationName": "Ava Chen",
      "permissions": [
        "string"
      ],
      "profile": {},
      "userId": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `isAdmin` | boolean |  |
| `isTerminalUser` | boolean |  |
| `name` | string |  |
| `organizationId` | string |  |
| `organizationName` | string |  |
| `permissions` | array<string> |  |
| `profile` | object |  |
| `userId` | string |  |
| `username` | string |  |

## Native endpoint

Through the native snapADDY API, this operation is `GET /organization/v1/usernames` (base URL `https://api.snapaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-users.md) for the provider-specific parameters and requirements.

