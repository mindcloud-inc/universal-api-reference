# Scrape Creators: Get TikTok Video Info

Retrieves TikTok video details from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-tik-tok-video-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-tik-tok-video-info/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-tik-tok-video-info/run', {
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
| `url` | string | yes | TikTok video URL |
| `getTranscript` | boolean | no | Include transcript in the video response when supported |
| `region` | string | no | Proxy region |
| `trim` | boolean | no | Return a trimmed response |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aweme_detail": {},
      "credits_remaining": 1,
      "success": true,
      "transcript": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aweme_detail` | object |  |
| `credits_remaining` | number |  |
| `success` | boolean |  |
| `transcript` | string |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v2/tiktok/video` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tik-tok-video-info.md) for the provider-specific parameters and requirements.

