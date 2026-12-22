# Range: Get Auth User

Retrieve the authenticated user and active organization session details.

```
POST https://connect.mindcloud.co/v2/universal/apps/range/actions/get-auth-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Range `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/range/actions/get-auth-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/range/actions/get-auth-user/run', {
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
      "accessToken": "string",
      "cues": {},
      "intercomUserHash": "string",
      "loginExpiresAt": "string",
      "org": {},
      "permissions": {},
      "sessionExpiresAt": "string",
      "sessionMaxAge": 1,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessToken` | string |  |
| `cues` | object |  |
| `intercomUserHash` | string |  |
| `loginExpiresAt` | string |  |
| `org` | object |  |
| `permissions` | object |  |
| `sessionExpiresAt` | string |  |
| `sessionMaxAge` | number |  |
| `user` | object |  |

## Native endpoint

Through the native Range API, this operation is `GET /v1/users/auth-user` (base URL `https://api.range.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-auth-user.md) for the provider-specific parameters and requirements.

