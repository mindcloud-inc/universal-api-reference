# Mighty Networks: List Post Comments

Retrieves comments for a Mighty Networks post.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-post-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Networks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-post-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}",
    "postId": "123456789"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-post-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "networkId": "{{credentials.networkId}}",
      "postId": "123456789"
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
| `networkId` | string | yes | The Mighty Networks network ID or subdomain for the request path. Default: `{{credentials.networkId}}`. |
| `postId` | number | yes | The ID of the post whose comments you want to list. Example: `123456789`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorId": 1,
      "cheerCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "depth": 1,
      "id": 1,
      "permalink": "https://example.com",
      "replyable": true,
      "replyCount": 1,
      "replyToId": 1,
      "spaceId": 1,
      "targetableId": 1,
      "targetableType": "string",
      "text": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorId` | number |  |
| `cheerCount` | number |  |
| `createdAt` | date |  |
| `depth` | number |  |
| `id` | number |  |
| `permalink` | string |  |
| `replyable` | boolean |  |
| `replyCount` | number |  |
| `replyToId` | number |  |
| `spaceId` | number |  |
| `targetableId` | number |  |
| `targetableType` | string |  |
| `text` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Mighty Networks API, this operation is `GET /networks/:network_id/posts/:post_id/comments` (base URL `https://api.mn.co/admin/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-post-comments.md) for the provider-specific parameters and requirements.

