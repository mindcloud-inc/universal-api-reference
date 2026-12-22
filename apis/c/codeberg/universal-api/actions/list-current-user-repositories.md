# Codeberg: List Current User Repositories



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-repositories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-repositories/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-repositories/run', {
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
      "archived": true,
      "clone_url": "https://example.com",
      "created_at": "2026-05-07T12:00:00.000Z",
      "default_branch": "string",
      "description": "string",
      "empty": true,
      "fork": true,
      "forks_count": 1,
      "full_name": "Ava Chen",
      "html_url": "https://example.com",
      "id": 1,
      "name": "Ava Chen",
      "open_issues_count": 1,
      "owner": {
        "login": "string"
      },
      "private": true,
      "size": 1,
      "ssh_url": "https://example.com",
      "stars_count": 1,
      "updated_at": "2026-05-07T12:00:00.000Z",
      "watchers_count": 1,
      "website": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `clone_url` | string |  |
| `created_at` | date |  |
| `default_branch` | string |  |
| `description` | string |  |
| `empty` | boolean |  |
| `fork` | boolean |  |
| `forks_count` | number |  |
| `full_name` | string |  |
| `html_url` | string |  |
| `id` | number |  |
| `name` | string |  |
| `open_issues_count` | number |  |
| `owner.login` | string |  |
| `private` | boolean |  |
| `size` | number |  |
| `ssh_url` | string |  |
| `stars_count` | number |  |
| `updated_at` | date |  |
| `watchers_count` | number |  |
| `website` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/repos` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-current-user-repositories.md) for the provider-specific parameters and requirements.

