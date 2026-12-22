# LOBSTR.IO: Get User Profile

Retrieves your user profile from LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-user-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-user-profile/run', {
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
      "creditInterval": "string",
      "email": "ava@example.com",
      "emailVerified": true,
      "firstName": "Ava",
      "isStaff": true,
      "lastName": "Chen",
      "loginCount": 1,
      "plan": [
        {}
      ],
      "profileImage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditInterval` | string |  |
| `email` | string |  |
| `emailVerified` | boolean |  |
| `firstName` | string |  |
| `isStaff` | boolean |  |
| `lastName` | string |  |
| `loginCount` | number |  |
| `plan` | array<object> |  |
| `profileImage` | string |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `GET /v1/me` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-profile.md) for the provider-specific parameters and requirements.

