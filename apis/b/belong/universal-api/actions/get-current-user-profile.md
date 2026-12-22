# Belong: Get Current User Profile

Retrieves the current user profile from Belong.

```
POST https://connect.mindcloud.co/v2/universal/apps/belong/actions/get-current-user-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Belong `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/belong/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/belong/actions/get-current-user-profile/run', {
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
      "biography": "string",
      "email": "ava@example.com",
      "id": "string",
      "name": {},
      "phoneNumber": {},
      "proGaslessCollection": true,
      "username": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `biography` | string | Profile biography text. |
| `email` | string | Primary email address for the authenticated user. |
| `id` | string | Belong user ID. |
| `name` | object | Structured name object returned by Belong. |
| `phoneNumber` | object |  |
| `proGaslessCollection` | boolean | Whether gasless collection support is enabled for the user. |
| `username` | object |  |

## Native endpoint

Through the native Belong API, this operation is `GET /me` (base URL `https://api.belong.net/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user-profile.md) for the provider-specific parameters and requirements.

