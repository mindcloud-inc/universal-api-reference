# OneDeck: List Users

Retrieves a list of users from OneDeck.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneDeck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-users/run', {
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
      "createDate": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "image": {},
      "isLanguageRtl": {},
      "lastName": "Chen",
      "role": "string",
      "status": "string",
      "twoFaEnabled": true,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "username": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createDate` | date |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `image` | object |  |
| `isLanguageRtl` | object |  |
| `lastName` | string |  |
| `role` | string |  |
| `status` | string |  |
| `twoFaEnabled` | boolean |  |
| `updatedAt` | date |  |
| `username` | object |  |

## Native endpoint

Through the native OneDeck API, this operation is `GET /users` (base URL `https://{{credentials.accountName}}.onedeck.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

