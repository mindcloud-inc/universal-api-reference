# Imgflip: List Popular Memes



```
POST https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/list-popular-memes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Imgflip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/list-popular-memes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/list-popular-memes/run', {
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
| `type` | list | no | Optional type: image, gif, or the documented comma-separated combination such as gif,image. Defaults to image. One of: `gif`, `gif,image`, `image`. Default: `image`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "box_count": 1,
      "captions": 1,
      "height": 1,
      "id": "string",
      "name": "Ava Chen",
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `box_count` | number | Default caption-box count. |
| `captions` | number | Estimated all-time captions. |
| `height` | number | Template height in pixels. |
| `id` | string | Imgflip template ID. |
| `name` | string | Template name. |
| `url` | string | Template image URL. |
| `width` | number | Template width in pixels. |

## Native endpoint

Through the native Imgflip API, this operation is `GET /get_memes` (base URL `https://api.imgflip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-popular-memes.md) for the provider-specific parameters and requirements.

