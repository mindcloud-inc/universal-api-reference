# Codeberg: Search Users



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/search-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/search-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/search-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "data": [
        {
          "active": true,
          "avatar_url": "https://example.com",
          "created": "2026-05-07T12:00:00.000Z",
          "email": "ava@example.com",
          "followers_count": 1,
          "following_count": 1,
          "full_name": "Ava Chen",
          "html_url": "https://example.com",
          "id": 1,
          "is_admin": true,
          "language": "string",
          "last_login": "2026-05-07T12:00:00.000Z",
          "login": "string",
          "username": "Ava Chen",
          "visibility": "string"
        }
      ],
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].active` | boolean |  |
| `data[].avatar_url` | string |  |
| `data[].created` | date |  |
| `data[].email` | string |  |
| `data[].followers_count` | number |  |
| `data[].following_count` | number |  |
| `data[].full_name` | string |  |
| `data[].html_url` | string |  |
| `data[].id` | number |  |
| `data[].is_admin` | boolean |  |
| `data[].language` | string |  |
| `data[].last_login` | date |  |
| `data[].login` | string |  |
| `data[].username` | string |  |
| `data[].visibility` | string |  |
| `ok` | boolean |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /users/search` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-users.md) for the provider-specific parameters and requirements.

