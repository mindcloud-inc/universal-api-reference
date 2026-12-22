# Codeberg: List Current User Organizations



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-organizations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-organizations/run', {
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
      "avatar_url": "https://example.com",
      "description": "string",
      "email": "ava@example.com",
      "full_name": "Ava Chen",
      "id": 1,
      "location": "string",
      "name": "Ava Chen",
      "repo_admin_change_team_access": true,
      "username": "Ava Chen",
      "visibility": "string",
      "website": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar_url` | string |  |
| `description` | string |  |
| `email` | string |  |
| `full_name` | string |  |
| `id` | number |  |
| `location` | string |  |
| `name` | string |  |
| `repo_admin_change_team_access` | boolean |  |
| `username` | string |  |
| `visibility` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/orgs` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-current-user-organizations.md) for the provider-specific parameters and requirements.

