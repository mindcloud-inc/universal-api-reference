# JigsawStack: Run Deep Research



```
POST https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/run-deep-research/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JigsawStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/run-deep-research/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/run-deep-research/run', {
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
      "geo_results": [
        {}
      ],
      "image_urls": [
        "https://example.com"
      ],
      "links": [
        "https://example.com"
      ],
      "log_id": "string",
      "query": "string",
      "results": "string",
      "sources": [
        {}
      ],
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
| `geo_results` | array<object> |  |
| `image_urls` | array<string> |  |
| `links` | array<string> |  |
| `log_id` | string |  |
| `query` | string |  |
| `results` | string |  |
| `sources` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native JigsawStack API, this operation is `POST /v1/web/deep_research` (base URL `https://api.jigsawstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-deep-research.md) for the provider-specific parameters and requirements.

