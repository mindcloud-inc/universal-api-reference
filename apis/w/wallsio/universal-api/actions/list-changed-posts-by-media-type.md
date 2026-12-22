# Walls.io: List Changed Posts By Media Type

Finds updated posts in Walls.io by media type.

```
POST https://connect.mindcloud.co/v2/universal/apps/wallsio/actions/list-changed-posts-by-media-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walls.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wallsio/actions/list-changed-posts-by-media-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wallsio/actions/list-changed-posts-by-media-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `media_types` | string | no | Comma-separated list of media types to include. |
| `since` | string | no | UNIX timestamp; returns posts changed after this time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "current_time": 1,
      "data": [
        {}
      ],
      "info": [
        "string"
      ],
      "query": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `current_time` | number |  |
| `data` | array<object> |  |
| `info` | array<string> |  |
| `query` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Walls.io API, this operation is `GET /posts/changed` (base URL `https://api.walls.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-changed-posts-by-media-type.md) for the provider-specific parameters and requirements.

