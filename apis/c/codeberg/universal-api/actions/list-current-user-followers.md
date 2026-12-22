# Codeberg: List Current User Followers



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-followers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-followers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-followers/run', {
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
      "starred_repos_count": 1,
      "username": "Ava Chen",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `avatar_url` | string |  |
| `created` | date |  |
| `email` | string |  |
| `followers_count` | number |  |
| `following_count` | number |  |
| `full_name` | string |  |
| `html_url` | string |  |
| `id` | number |  |
| `is_admin` | boolean |  |
| `language` | string |  |
| `last_login` | date |  |
| `login` | string |  |
| `starred_repos_count` | number |  |
| `username` | string |  |
| `visibility` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/followers` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-current-user-followers.md) for the provider-specific parameters and requirements.

