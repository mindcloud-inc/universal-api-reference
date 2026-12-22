# PDF Blocks: Add Image Watermark

Updates a PDF document with an image watermark in PDF Blocks.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDFBlocks/actions/add-image-watermark/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF Blocks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFBlocks/actions/add-image-watermark/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string",
    "image": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFBlocks/actions/add-image-watermark/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string",
      "image": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | The input PDF document. |
| `image` | file | yes | The image to add as a watermark. |
| `transparency` | number | no | The transparency level for the image watermark. |
| `margin` | number | no | The distance in inches from the border of the page to the image watermark. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PDF Blocks API returns.

## Native endpoint

Through the native PDF Blocks API, this operation is `POST /v1/add_watermark/image` (base URL `https://api.pdfblocks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-image-watermark.md) for the provider-specific parameters and requirements.

