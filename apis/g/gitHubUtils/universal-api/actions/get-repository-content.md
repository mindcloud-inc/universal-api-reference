# GitHub Utils: Get Repository Content

Retrieves repository content from GitHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-repository-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub Utils `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-repository-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "owner": "string",
    "repo": "string",
    "path": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/get-repository-content/run', {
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
      "path": "string"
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
| `path` | string | yes | File or directory path in the repository. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "content": "string",
      "download_url": "https://example.com",
      "encoding": "string",
      "git_url": "https://example.com",
      "html_url": "https://example.com",
      "name": "Ava Chen",
      "path": "string",
      "sha": "string",
      "size": 1,
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object |  |
| `content` | string |  |
| `download_url` | string |  |
| `encoding` | string |  |
| `git_url` | string |  |
| `html_url` | string |  |
| `name` | string |  |
| `path` | string |  |
| `sha` | string |  |
| `size` | number |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native GitHub Utils API, this operation is `GET /repos/:owner/:repo/contents/:path` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-repository-content.md) for the provider-specific parameters and requirements.

