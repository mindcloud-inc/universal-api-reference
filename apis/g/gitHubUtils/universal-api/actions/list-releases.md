# GitHub Utils: List Releases

Retrieves releases from a GitHub repository.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-releases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitHub Utils `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-releases/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitHubUtils/actions/list-releases/run', {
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
| `owner` | string | yes | Repository owner or organization login. |
| `repo` | string | yes | Repository name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": [
        {}
      ],
      "assets_url": "https://example.com",
      "author": {},
      "body": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "draft": true,
      "html_url": "https://example.com",
      "id": 1,
      "immutable": true,
      "name": "Ava Chen",
      "node_id": "string",
      "prerelease": true,
      "published_at": "2026-05-07T12:00:00.000Z",
      "tag_name": "Ava Chen",
      "tarball_url": "https://example.com",
      "target_commitish": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "upload_url": "https://example.com",
      "url": "https://example.com",
      "zipball_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assets` | array<object> |  |
| `assets_url` | string |  |
| `author` | object |  |
| `body` | string |  |
| `created_at` | date |  |
| `draft` | boolean |  |
| `html_url` | string |  |
| `id` | number |  |
| `immutable` | boolean |  |
| `name` | string |  |
| `node_id` | string |  |
| `prerelease` | boolean |  |
| `published_at` | date |  |
| `tag_name` | string |  |
| `tarball_url` | string |  |
| `target_commitish` | string |  |
| `updated_at` | date |  |
| `upload_url` | string |  |
| `url` | string |  |
| `zipball_url` | string |  |

## Native endpoint

Through the native GitHub Utils API, this operation is `GET /repos/:owner/:repo/releases` (base URL `https://api.github.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-releases.md) for the provider-specific parameters and requirements.

