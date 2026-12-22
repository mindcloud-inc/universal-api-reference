# GitHub: List Assignees

Retrieves the users who can be assigned to issues in a GitHub repository.

```
POST https://connect.mindcloud.co/v2/universal/apps/github/actions/list-assignees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/list-assignees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "repo": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/github/actions/list-assignees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "owner": "string",
      "repo": "string"
    },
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
| `owner` | string | yes | The account owner of the repository. The name is not case sensitive. |
| `repo` | string | yes | The name of the repository without the .git extension. The name is not case sensitive. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "login": "Ava Chen",
      "htmlUrl": "https://example.com",
      "type": "string",
      "id": 1,
      "siteAdmin": true,
      "avatarUrl": "https://example.com",
      "eventsUrl": "https://example.com",
      "followersUrl": "https://example.com",
      "followingUrl": "https://example.com",
      "gistsUrl": "https://example.com",
      "gravatarId": "string",
      "nodeId": "string",
      "organizationsUrl": "https://example.com",
      "receivedEventsUrl": "https://example.com",
      "reposUrl": "https://example.com",
      "starredUrl": "https://example.com",
      "subscriptionsUrl": "https://example.com",
      "url": "https://example.com",
      "userViewType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `login` | string |  |
| `htmlUrl` | string |  |
| `type` | string |  |
| `id` | number |  |
| `siteAdmin` | boolean |  |
| `avatarUrl` | string |  |
| `eventsUrl` | string |  |
| `followersUrl` | string |  |
| `followingUrl` | string |  |
| `gistsUrl` | string |  |
| `gravatarId` | string |  |
| `nodeId` | string |  |
| `organizationsUrl` | string |  |
| `receivedEventsUrl` | string |  |
| `reposUrl` | string |  |
| `starredUrl` | string |  |
| `subscriptionsUrl` | string |  |
| `url` | string |  |
| `userViewType` | string |  |

## Native endpoint

Through the native GitHub API, this operation is `GET /repos/:owner/:repo/assignees` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assignees.md) for the provider-specific parameters and requirements.

