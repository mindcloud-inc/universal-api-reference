# Syften: Get Settings

Retrieves keyword alert settings from Syften.

```
POST https://connect.mindcloud.co/v2/universal/apps/syften/actions/get-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syften `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syften/actions/get-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syften/actions/get-settings/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "api_token": "string",
      "keywords": [
        "string"
      ],
      "options": "string",
      "rss_token": "string",
      "slack": {},
      "slacks": [
        "string"
      ],
      "twitter_keywords": [
        "string"
      ],
      "youtube_keywords": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_token` | string |  |
| `keywords` | array<string> |  |
| `options` | string |  |
| `rss_token` | string |  |
| `slack` | object |  |
| `slacks` | array<string> |  |
| `twitter_keywords` | array<string> |  |
| `youtube_keywords` | array<string> |  |

## Native endpoint

Through the native Syften API, this operation is `POST /api/0.0/settings/get` (base URL `https://syften.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-settings.md) for the provider-specific parameters and requirements.

