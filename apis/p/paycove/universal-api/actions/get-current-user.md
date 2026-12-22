# Paycove: Get Current User

Retrieves the current user from Paycove.

```
POST https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paycove `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paycove/actions/get-current-user/run', {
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
      "account": {
        "uniqueId": "string"
      },
      "accountId": 1,
      "createdAt": "string",
      "deletedAt": {},
      "email": "ava@example.com",
      "id": 1,
      "isAdmin": 1,
      "logins": 1,
      "name": "Ava Chen",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.uniqueId` | string |  |
| `accountId` | number |  |
| `createdAt` | string |  |
| `deletedAt` | object |  |
| `email` | string |  |
| `id` | number |  |
| `isAdmin` | number |  |
| `logins` | number |  |
| `name` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Paycove API, this operation is `GET user` (base URL `https://paycove.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

