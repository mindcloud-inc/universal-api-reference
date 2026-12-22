# HTML/CSS to Image app: Get Image



```
POST https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/get-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HTML/CSS to Image app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/get-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageId": "string",
    "format": "png"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/get-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageId": "string",
      "format": "png"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageId` | string | yes |  |
| `format` | string | yes | Default: `png`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `width` | number | no |  |
| `height` | number | no |  |
| `dpi` | number | no |  |
| `download` | boolean | no |  |
| `aspectRatio` | string | no |  |
| `xOrigin` | string | no |  |
| `yOrigin` | string | no |  |
| `x1` | string | no |  |
| `x2` | string | no |  |
| `y1` | string | no |  |
| `y2` | string | no |  |
| `cropWidth` | string | no |  |
| `cropHeight` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Binary image bytes returned by the wrapper. |
| `type` | string | Buffer marker for the returned binary image payload. |

## Native endpoint

Through the native HTML/CSS to Image app API, this operation is `GET /v1/image/:imageId.:format` (base URL `https://hcti.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image.md) for the provider-specific parameters and requirements.

