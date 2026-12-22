# DotCMS: Get Current User

Retrieves the authenticated user from DotCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DotCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/get-current-user/run', {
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
      "admin": true,
      "email": "ava@example.com",
      "givenName": "Ava Chen",
      "loginAs": true,
      "roleId": "string",
      "surname": "Ava Chen",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin` | boolean | Whether the current user has administrative access. |
| `email` | string | Email address of the current DotCMS user. |
| `givenName` | string | Given name of the current DotCMS user. |
| `loginAs` | boolean | Whether the current session is in login-as mode. |
| `roleId` | string | Primary role identifier for the current DotCMS user. |
| `surname` | string | Surname of the current DotCMS user. |
| `userId` | string | DotCMS user identifier. |

## Native endpoint

Through the native DotCMS API, this operation is `GET /api/v1/users/current` (base URL `https://demo.dotcms.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

