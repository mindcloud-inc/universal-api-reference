# ScrapingBot: List Instagram Media Comments



```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/list-instagram-media-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/list-instagram-media-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "media_id": "3874501047187694857"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingBot/actions/list-instagram-media-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "media_id": "3874501047187694857"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | number | no | Number of comments to return. Default: `3`. |
| `media_id` | string | yes | Instagram media ID. Default: `3874501047187694857`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "creditsUsed": 1,
      "duration": "string",
      "edges": [
        {}
      ],
      "page_info": {},
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `creditsUsed` | number |  |
| `duration` | string |  |
| `edges` | array<object> |  |
| `page_info` | object |  |
| `statusCode` | number |  |

## Native endpoint

Through the native ScrapingBot API, this operation is `POST /instagram` (base URL `https://scrapingbot.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-instagram-media-comments.md) for the provider-specific parameters and requirements.

