# Lex Fridman Podcast: Get OEmbed Embed

Retrieves oEmbed data for a URL from Lex Fridman Podcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-oembed-embed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lex Fridman Podcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-oembed-embed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://lexfridman.com/podcast/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lexFridmanPodcast/actions/get-oembed-embed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://lexfridman.com/podcast/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The resource URL to embed. Default: `https://lexfridman.com/podcast/`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authorName": "Ava Chen",
      "authorUrl": "https://example.com",
      "height": 1,
      "html": "string",
      "providerName": "Ava Chen",
      "providerUrl": "https://example.com",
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
| `authorName` | string |  |
| `authorUrl` | string |  |
| `height` | number |  |
| `html` | string |  |
| `providerName` | string |  |
| `providerUrl` | string |  |
| `title` | string |  |
| `type` | string |  |
| `version` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Lex Fridman Podcast API, this operation is `GET /wp-json/oembed/1.0/embed` (base URL `https://lexfridman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-oembed-embed.md) for the provider-specific parameters and requirements.

