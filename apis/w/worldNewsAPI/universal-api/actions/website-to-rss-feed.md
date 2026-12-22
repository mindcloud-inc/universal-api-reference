# World News API: Website to RSS Feed

Converts a website to an RSS feed using World News API.

```
POST https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/website-to-rss-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a World News API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/website-to-rss-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://www.cnn.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worldNewsAPI/actions/website-to-rss-feed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://www.cnn.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extractNews` | boolean | no | When true, extract full news details into the RSS output. |
| `url` | string | yes | Website URL to convert into an RSS feed. Default: `https://www.cnn.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rss": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rss` | string | Generated RSS feed content in XML format. |

## Native endpoint

Through the native World News API API, this operation is `GET /feed.rss` (base URL `https://api.worldnewsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/website-to-rss-feed.md) for the provider-specific parameters and requirements.

