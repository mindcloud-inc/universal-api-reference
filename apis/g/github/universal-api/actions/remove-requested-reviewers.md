# GitHub: Remove Requested Reviewers



```
POST https://connect.mindcloud.co/v2/universal/apps/github/actions/remove-requested-reviewers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/remove-requested-reviewers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "repo": "string",
    "pull_number": 1,
    "reviewers[]": "octocat"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/github/actions/remove-requested-reviewers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "owner": "string",
      "repo": "string",
      "pull_number": 1,
      "reviewers[]": "octocat"
    }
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
| `pull_number` | number | yes | The number that identifies the pull request. |
| `reviewers[]` | array<string> | yes | User logins that will be removed as requested reviewers. Example: `octocat`. |
| `team_reviewers[]` | array<string> | no | Team slugs that will be removed as requested reviewers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "draft": true,
      "htmlUrl": "https://example.com",
      "id": 1,
      "nodeId": "string",
      "number": 1,
      "requestedReviewers": [
        {
          "login": "Ava Chen"
        }
      ],
      "requestedTeams": [
        {
          "slug": "string"
        }
      ],
      "state": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {
        "login": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `draft` | boolean |  |
| `htmlUrl` | string |  |
| `id` | number |  |
| `nodeId` | string |  |
| `number` | number |  |
| `requestedReviewers[].login` | string |  |
| `requestedTeams[].slug` | string |  |
| `state` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `user.login` | string |  |

## Native endpoint

Through the native GitHub API, this operation is `DELETE /repos/:owner/:repo/pulls/:pull_number/requested_reviewers` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-requested-reviewers.md) for the provider-specific parameters and requirements.

