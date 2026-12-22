# Mighty Networks: List Posts

Retrieves posts from a Mighty Networks network.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Networks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "networkId": "{{credentials.networkId}}"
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
| `networkId` | string | yes | Network ID. Default: `{{credentials.networkId}}`. |
| `spaceId` | number | no | Return only posts from a specific space. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentsEnabled": true,
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creatorId": 1,
      "description": "string",
      "id": 1,
      "lastActivityAt": "2026-05-07T12:00:00.000Z",
      "permalink": "https://example.com",
      "postType": "string",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "spaceId": 1,
      "status": "string",
      "summary": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentsEnabled` | boolean |  |
| `contentType` | string |  |
| `createdAt` | date |  |
| `creatorId` | number |  |
| `description` | string |  |
| `id` | number |  |
| `lastActivityAt` | date |  |
| `permalink` | string |  |
| `postType` | string |  |
| `publishedAt` | date |  |
| `spaceId` | number |  |
| `status` | string |  |
| `summary` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Mighty Networks API, this operation is `GET /networks/:network_id/posts` (base URL `https://api.mn.co/admin/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-posts.md) for the provider-specific parameters and requirements.

