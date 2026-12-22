# Codeberg: List User Teams



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-user-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-user-teams/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-user-teams/run', {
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
      "can_create_org_repo": true,
      "description": "string",
      "id": 1,
      "includes_all_repositories": true,
      "name": "Ava Chen",
      "organization": {
        "id": 1,
        "name": "Ava Chen",
        "username": "Ava Chen"
      },
      "permission": "string",
      "units": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `can_create_org_repo` | boolean |  |
| `description` | string |  |
| `id` | number |  |
| `includes_all_repositories` | boolean |  |
| `name` | string |  |
| `organization.id` | number |  |
| `organization.name` | string |  |
| `organization.username` | string |  |
| `permission` | string |  |
| `units` | array<string> |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/teams` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-teams.md) for the provider-specific parameters and requirements.

