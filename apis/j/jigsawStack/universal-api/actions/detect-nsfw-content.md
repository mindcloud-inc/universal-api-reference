# JigsawStack: Detect NSFW Content



```
POST https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/detect-nsfw-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JigsawStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/detect-nsfw-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/detect-nsfw-content/run', {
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
      "_usage": {},
      "gore": true,
      "gore_score": 1,
      "log_id": "string",
      "nsfw": true,
      "nsfw_score": 1,
      "nudity": true,
      "nudity_score": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_usage` | object |  |
| `gore` | boolean |  |
| `gore_score` | number |  |
| `log_id` | string |  |
| `nsfw` | boolean |  |
| `nsfw_score` | number |  |
| `nudity` | boolean |  |
| `nudity_score` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native JigsawStack API, this operation is `POST /v1/validate/nsfw` (base URL `https://api.jigsawstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-nsfw-content.md) for the provider-specific parameters and requirements.

