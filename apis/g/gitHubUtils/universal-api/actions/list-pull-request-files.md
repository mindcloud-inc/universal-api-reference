# GitHub Utils: List Pull Request Files

Retrieves files from a GitHub pull request.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-pull-request-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub Utils `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-pull-request-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "repo": "string",
    "pull_number": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-pull-request-files/run', {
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
      "pull_number": 1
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
| `owner` | string | yes | Repository owner or organization login. |
| `repo` | string | yes | Repository name. |
| `pull_number` | number | yes | Pull request number in the repository. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additions": 1,
      "blob_url": "https://example.com",
      "changes": 1,
      "contents_url": "https://example.com",
      "deletions": 1,
      "filename": "Ava Chen",
      "patch": "string",
      "raw_url": "https://example.com",
      "sha": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additions` | number |  |
| `blob_url` | string |  |
| `changes` | number |  |
| `contents_url` | string |  |
| `deletions` | number |  |
| `filename` | string |  |
| `patch` | string |  |
| `raw_url` | string |  |
| `sha` | string |  |
| `status` | string |  |

## Native endpoint

Through the native GitHub Utils API, this operation is `GET /repos/:owner/:repo/pulls/:pull_number/files` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-pull-request-files.md) for the provider-specific parameters and requirements.

