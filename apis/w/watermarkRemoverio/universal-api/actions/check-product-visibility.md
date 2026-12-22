# WatermarkRemover.io: Check Product Visibility

Checks product visibility in a file with WatermarkRemover.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/watermarkRemoverio/actions/check-product-visibility/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WatermarkRemover.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/watermarkRemoverio/actions/check-product-visibility/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/watermarkRemoverio/actions/check-product-visibility/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cloudName` | string | no | PixelBin cloud name from the CDN URL. |
| `filePath` | string | no | Path to the image inside PixelBin storage. |
| `zone` | string | no | PixelBin zone slug from the CDN URL. |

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
| `data` | array<number> | Binary response bytes for the generated image or document. |
| `type` | string | Runtime body type returned by PixelBin for binary transform responses. |

## Native endpoint

Through the native WatermarkRemover.io API, this operation is `GET /v2/[:cloudName]/[:zone]/cpv.detect()/[:filePath]` (base URL `https://cdn.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-product-visibility.md) for the provider-specific parameters and requirements.

