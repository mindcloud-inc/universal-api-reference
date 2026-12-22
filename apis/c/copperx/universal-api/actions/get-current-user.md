# Copperx: Get Current User

Retrieves the current user from Copperx.

```
POST https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Copperx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-current-user/run', {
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
      "accountType": "string",
      "address": {},
      "createdAt": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "flags": {},
      "id": "string",
      "lastName": "Chen",
      "organization": {},
      "phone": "string",
      "position": "string",
      "profilePicture": "string",
      "role": "string",
      "status": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountType` | string |  |
| `address` | object |  |
| `createdAt` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `flags` | object |  |
| `id` | string |  |
| `lastName` | string |  |
| `organization` | object |  |
| `phone` | string |  |
| `position` | string |  |
| `profilePicture` | string |  |
| `role` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Copperx API, this operation is `GET /auth/me` (base URL `https://api.copperx.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

