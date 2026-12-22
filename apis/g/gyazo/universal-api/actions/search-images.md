# Gyazo: Search Images

Finds images in Gyazo by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/search-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gyazo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/search-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "invoice screenshot"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/search-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "invoice screenshot"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query text, maximum 200 characters. Example: `invoice screenshot`. |
| `page` | number | no | Page number. |
| `per` | number | no | Number of results per page, maximum 100. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "image_id": "string",
      "metadata": {},
      "mp4_url": "https://example.com",
      "ocr": {},
      "permalink_url": "https://example.com",
      "thumb_url": "https://example.com",
      "type": "string",
      "url": "https://example.com",
      "video_length": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `image_id` | string |  |
| `metadata` | object |  |
| `mp4_url` | string |  |
| `ocr` | object |  |
| `permalink_url` | string |  |
| `thumb_url` | string |  |
| `type` | string |  |
| `url` | string |  |
| `video_length` | number |  |

## Native endpoint

Through the native Gyazo API, this operation is `GET /api/search` (base URL `https://api.gyazo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-images.md) for the provider-specific parameters and requirements.

