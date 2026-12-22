# Vimeo: List Video Tags

Retrieves tags for a Vimeo video.

```
POST https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-video-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vimeo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-video-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "1077404152"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-video-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "1077404152"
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
| `videoId` | number | yes | The ID of the video. Example: `1077404152`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canonical": "string",
      "metadata": {},
      "name": "Ava Chen",
      "resourceKey": "string",
      "tag": "string",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canonical` | string | Canonical tag slug. |
| `metadata` | object | Tag metadata. |
| `name` | string | Tag display name. |
| `resourceKey` | string | Tag resource key. |
| `tag` | string | Tag label. |
| `uri` | string | Tag URI. |

## Native endpoint

Through the native Vimeo API, this operation is `GET /videos/:video_id/tags` (base URL `https://api.vimeo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-video-tags.md) for the provider-specific parameters and requirements.

