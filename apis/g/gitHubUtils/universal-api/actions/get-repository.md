# GitHub Utils: Get Repository

Retrieves a repository from GitHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-repository/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub Utils `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-repository/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "repo": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-repository/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "default_branch": "string",
      "description": "string",
      "fork": true,
      "forks_count": 1,
      "full_name": "Ava Chen",
      "homepage": "string",
      "html_url": "https://example.com",
      "id": 1,
      "language": "string",
      "name": "Ava Chen",
      "node_id": "string",
      "open_issues_count": 1,
      "owner": {},
      "private": true,
      "pushed_at": "2026-05-07T12:00:00.000Z",
      "stargazers_count": 1,
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "watchers_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `default_branch` | string |  |
| `description` | string |  |
| `fork` | boolean |  |
| `forks_count` | number |  |
| `full_name` | string |  |
| `homepage` | string |  |
| `html_url` | string |  |
| `id` | number |  |
| `language` | string |  |
| `name` | string |  |
| `node_id` | string |  |
| `open_issues_count` | number |  |
| `owner` | object |  |
| `private` | boolean |  |
| `pushed_at` | date |  |
| `stargazers_count` | number |  |
| `updated_at` | date |  |
| `url` | string |  |
| `watchers_count` | number |  |

## Native endpoint

Through the native GitHub Utils API, this operation is `GET /repos/:owner/:repo` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-repository.md) for the provider-specific parameters and requirements.

