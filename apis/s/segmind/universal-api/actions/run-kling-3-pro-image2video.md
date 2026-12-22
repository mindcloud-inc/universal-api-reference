# Segmind: Run Kling 3 Pro Image to Video



```
POST https://connect.mindcloud.co/v2/universal/apps/segmind/actions/run-kling-3-pro-image2video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Segmind `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/segmind/actions/run-kling-3-pro-image2video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/segmind/actions/run-kling-3-pro-image2video/run', {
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
      "metadata": {},
      "outputUrl": "https://example.com",
      "outputUrls": [
        "https://example.com"
      ],
      "requestId": "string",
      "status": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metadata` | object |  |
| `outputUrl` | string |  |
| `outputUrls` | array<string> |  |
| `requestId` | string |  |
| `status` | string |  |
| `text` | string |  |

## Native endpoint

Through the native Segmind API, this operation is `POST /v1/kling-3-pro-image2video` (base URL `https://api.segmind.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-kling-3-pro-image2video.md) for the provider-specific parameters and requirements.

