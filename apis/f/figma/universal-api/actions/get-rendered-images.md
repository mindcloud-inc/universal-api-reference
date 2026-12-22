# Figma: Get Rendered Images

Retrieves rendered images from a Figma file.

```
POST https://connect.mindcloud.co/v2/universal/apps/figma/actions/get-rendered-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Figma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/figma/actions/get-rendered-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string",
    "ids": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/figma/actions/get-rendered-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string",
      "ids": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | Key of the file to render images from. |
| `ids` | string | yes | Comma-separated node IDs to render. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `version` | string | no | Version ID to render from. |
| `scale` | number | no | Scale factor for rendered images. |
| `format` | string | no | Image format to render (jpg, png, svg, pdf). |
| `svgOutlineText` | boolean | no | Whether to outline text in SVG output. |
| `svgIncludeId` | boolean | no | Whether to include IDs in SVG output. |
| `svgIncludeNodeId` | boolean | no | Whether to include node IDs in SVG output. |
| `svgSimplifyStroke` | boolean | no | Whether to simplify stroke geometry in SVG output. |
| `contentsOnly` | boolean | no | Whether to render only node contents without effects. |
| `useAbsoluteBounds` | boolean | no | Whether to use absolute bounds for rendering. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "err": "string",
      "images": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `err` | string |  |
| `images` | object |  |

## Native endpoint

Through the native Figma API, this operation is `GET /images/:key` (base URL `https://api.figma.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rendered-images.md) for the provider-specific parameters and requirements.

