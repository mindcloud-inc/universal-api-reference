# Gyazo: Get Image OEmbed

Retrieves oEmbed data for a Gyazo image.

```
POST https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-image-o-embed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gyazo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-image-o-embed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://gyazo.com/8980c52421e452ac3355ca3e5cfe7a0c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-image-o-embed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://gyazo.com/8980c52421e452ac3355ca3e5cfe7a0c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The Gyazo image page URL to resolve through oEmbed. Example: `https://gyazo.com/8980c52421e452ac3355ca3e5cfe7a0c`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "height": 1,
      "provider_name": "Ava Chen",
      "provider_url": "https://example.com",
      "type": "string",
      "url": "https://example.com",
      "version": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `height` | number |  |
| `provider_name` | string |  |
| `provider_url` | string |  |
| `type` | string |  |
| `url` | string |  |
| `version` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Gyazo API, this operation is `GET /api/oembed` (base URL `https://api.gyazo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image-o-embed.md) for the provider-specific parameters and requirements.

