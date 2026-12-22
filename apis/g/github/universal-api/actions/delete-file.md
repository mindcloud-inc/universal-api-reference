# GitHub: Delete File

Deletes a file from a GitHub repository.

```
POST https://connect.mindcloud.co/v2/universal/apps/github/actions/delete-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/delete-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "repo": "string",
    "path": "string",
    "message": "string",
    "sha": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/github/actions/delete-file/run', {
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
      "path": "string",
      "message": "string",
      "sha": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `owner` | string | yes | Repository owner or organization login. |
| `repo` | string | yes | Repository name. |
| `path` | string | yes | Path to the file within the repository. |
| `message` | string | yes | The commit message. |
| `sha` | string | yes | The blob SHA of the file being deleted. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branch` | string | no | The branch name. Defaults to the repository default branch. |
| `committer` | object | no | Committer information. |
| `committer.name` | string | no | The name of the committer. |
| `committer.email` | string | no | The email of the committer. |
| `author` | object | no | Author information. |
| `author.name` | string | no | The name of the author. |
| `author.email` | string | no | The email of the author. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GitHub API returns.

## Native endpoint

Through the native GitHub API, this operation is `DELETE /repos/:owner/:repo/contents/:path` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-file.md) for the provider-specific parameters and requirements.

