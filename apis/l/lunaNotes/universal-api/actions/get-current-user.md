# LunaNotes: Get Current User

Retrieves the current user from LunaNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LunaNotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/get-current-user/run', {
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
      "creditBalance": {},
      "email": "ava@example.com",
      "id": "string",
      "isVerified": true,
      "name": "Ava Chen",
      "subscriptionStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditBalance` | object | User credit balance details |
| `email` | string | User email |
| `id` | string | User ID |
| `isVerified` | boolean | Email verification status |
| `name` | string | User name |
| `subscriptionStatus` | string | Current subscription status |

## Native endpoint

Through the native LunaNotes API, this operation is `GET /v1/me` (base URL `https://api.lunanotes.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

