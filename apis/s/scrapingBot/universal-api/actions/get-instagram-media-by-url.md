# ScrapingBot: Get Instagram Media by URL



```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/get-instagram-media-by-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/get-instagram-media-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://www.instagram.com/reel/DXE_iyngGUJ/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/get-instagram-media-by-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://www.instagram.com/reel/DXE_iyngGUJ/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Instagram post or reel URL. Default: `https://www.instagram.com/reel/DXE_iyngGUJ/`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsUsed": 1,
      "display_url": "https://example.com",
      "duration": "string",
      "id": "string",
      "is_video": true,
      "owner": {},
      "shortcode": "string",
      "statusCode": 1,
      "taken_at_timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsUsed` | number |  |
| `display_url` | string |  |
| `duration` | string |  |
| `id` | string |  |
| `is_video` | boolean |  |
| `owner` | object |  |
| `shortcode` | string |  |
| `statusCode` | number |  |
| `taken_at_timestamp` | number |  |

## Native endpoint

Through the native ScrapingBot API, this operation is `POST /instagram` (base URL `https://scrapingbot.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-instagram-media-by-url.md) for the provider-specific parameters and requirements.

