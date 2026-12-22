# Longreads: Get OEmbed Metadata

Retrieves Longreads oEmbed metadata for a URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-oembed-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Longreads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-oembed-metadata/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/longreads/actions/get-oembed-metadata/run', {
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
| `url` | string | yes | The public URL to generate oEmbed metadata for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author_name": "Ava Chen",
      "author_url": "https://example.com",
      "height": 1,
      "html": "string",
      "provider_name": "Ava Chen",
      "provider_url": "https://example.com",
      "thumbnail_url": "https://example.com",
      "title": "string",
      "type": "string",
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
| `author_name` | string |  |
| `author_url` | string |  |
| `height` | number |  |
| `html` | string |  |
| `provider_name` | string |  |
| `provider_url` | string |  |
| `thumbnail_url` | string |  |
| `title` | string |  |
| `type` | string |  |
| `version` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Longreads API, this operation is `GET /oembed/1.0/embed` (base URL `https://longreads.com/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-oembed-metadata.md) for the provider-specific parameters and requirements.

