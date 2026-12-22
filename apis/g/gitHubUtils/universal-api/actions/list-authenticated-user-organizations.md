# GitHub Utils: List Authenticated User Organizations

Retrieves organizations for the authenticated GitHub user.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-authenticated-user-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub Utils `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-authenticated-user-organizations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-authenticated-user-organizations/run', {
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
      "events_url": "https://example.com",
      "hooks_url": "https://example.com",
      "id": 1,
      "issues_url": "https://example.com",
      "login": "string",
      "members_url": "https://example.com",
      "node_id": "string",
      "public_members_url": "https://example.com",
      "repos_url": "https://example.com",
      "url": "https://example.com"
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
| `events_url` | string |  |
| `hooks_url` | string |  |
| `id` | number |  |
| `issues_url` | string |  |
| `login` | string |  |
| `members_url` | string |  |
| `node_id` | string |  |
| `public_members_url` | string |  |
| `repos_url` | string |  |
| `url` | string |  |

## Native endpoint

Through the native GitHub Utils API, this operation is `GET /user/orgs` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-authenticated-user-organizations.md) for the provider-specific parameters and requirements.

