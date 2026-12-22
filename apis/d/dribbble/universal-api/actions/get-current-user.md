# Dribbble: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/dribbble/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dribbble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dribbble/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dribbble/actions/get-current-user/run', {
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
      "avatarUrl": "https://example.com",
      "bio": "string",
      "canUploadShot": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "followersCount": 1,
      "htmlUrl": "https://example.com",
      "id": 1,
      "links": {},
      "location": "string",
      "login": "string",
      "name": "Ava Chen",
      "pro": true,
      "teams": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string |  |
| `bio` | string |  |
| `canUploadShot` | boolean |  |
| `createdAt` | date |  |
| `email` | string |  |
| `followersCount` | number |  |
| `htmlUrl` | string |  |
| `id` | number |  |
| `links` | object |  |
| `location` | string |  |
| `login` | string |  |
| `name` | string |  |
| `pro` | boolean |  |
| `teams` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native Dribbble API, this operation is `GET /user` (base URL `https://api.dribbble.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

