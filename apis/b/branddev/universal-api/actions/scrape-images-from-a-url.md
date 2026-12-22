# Brand.dev: Scrape Images from a URL

Retrieves images from a URL using Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/scrape-images-from-a-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/scrape-images-from-a-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/scrape-images-from-a-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Full URL to scrape images from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "images": [
        [
          {}
        ]
      ],
      "success": true,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images[]` | array<object> |  |
| `images[].alt` | object |  |
| `images[].element` | string |  |
| `images[].src` | string |  |
| `images[].type` | string |  |
| `success` | boolean |  |
| `url` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `GET /web/scrape/images` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scrape-images-from-a-url.md) for the provider-specific parameters and requirements.

