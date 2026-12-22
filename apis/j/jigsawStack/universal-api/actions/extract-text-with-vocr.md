# JigsawStack: Extract Text with vOCR



```
POST https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/extract-text-with-vocr/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JigsawStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/extract-text-with-vocr/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/extract-text-with-vocr/run', {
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
      "context": {},
      "has_text": true,
      "height": 1,
      "sections": [
        {}
      ],
      "success": true,
      "tags": [
        "string"
      ],
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_usage` | object |  |
| `context` | object |  |
| `has_text` | boolean |  |
| `height` | number |  |
| `sections` | array<object> |  |
| `success` | boolean |  |
| `tags` | array<string> |  |
| `width` | number |  |

## Native endpoint

Through the native JigsawStack API, this operation is `POST /v1/vocr` (base URL `https://api.jigsawstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text-with-vocr.md) for the provider-specific parameters and requirements.

