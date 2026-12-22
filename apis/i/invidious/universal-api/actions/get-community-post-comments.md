# Invidious: Get Community Post Comments



```
POST https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-community-post-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invidious `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-community-post-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
    "id": "Ugkx..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-community-post-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
      "id": "Ugkx..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel UCID for the post comments. Example: `UC_x5XG1OV2P6uZZ5FSM9Ttw`. |
| `id` | string | yes | Community post ID. Example: `Ugkx...`. |
| `sortBy` | string | no | Comment sort order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentCount": 1,
      "comments": [
        {}
      ],
      "continuation": "string",
      "postId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentCount` | number |  |
| `comments` | array<object> |  |
| `continuation` | string |  |
| `postId` | string |  |

## Native endpoint

Through the native Invidious API, this operation is `GET /post/:id/comments` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-community-post-comments.md) for the provider-specific parameters and requirements.

