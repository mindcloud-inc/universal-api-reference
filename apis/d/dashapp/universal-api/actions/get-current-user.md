# Dash.app: Get Current User

Retrieves the current user from Dash.app.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dash.app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-current-user/run', {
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
      "accountId": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "lastLogin": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "name": "Ava Chen",
      "permissions": {},
      "picture": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastLogin` | date |  |
| `lastName` | string |  |
| `name` | string |  |
| `permissions` | object |  |
| `picture` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Dash.app API, this operation is `GET /current-user` (base URL `https://api-v2.dash.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

