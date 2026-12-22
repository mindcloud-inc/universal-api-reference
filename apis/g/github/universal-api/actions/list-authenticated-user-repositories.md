# GitHub: List Authenticated User Repositories

Lists GitHub repositories for the authenticated user.

```
POST https://connect.mindcloud.co/v2/universal/apps/github/actions/list-authenticated-user-repositories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/list-authenticated-user-repositories/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/github/actions/list-authenticated-user-repositories/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `visibility` | list<string> | no | Repository visibility to return. One of: `all`, `private`, `public`. |
| `affiliation` | list<string> | no | Repository affiliation values to include. One of: `collaborator`, `organization_member`, `owner`. Accepts multiple values in one string, delimited by `,`. |
| `type` | list<string> | no | Repository type to return. GitHub ignores this parameter when visibility or affiliation is supplied. One of: `all`, `member`, `owner`, `private`, `public`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `since` | string | no | Only show repositories updated after this time (ISO 8601). |
| `before` | string | no | Only show repositories updated before this time (ISO 8601). |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GitHub API returns.

## Native endpoint

Through the native GitHub API, this operation is `GET /user/repos` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-authenticated-user-repositories.md) for the provider-specific parameters and requirements.

