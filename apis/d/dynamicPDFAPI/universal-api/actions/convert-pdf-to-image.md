# DynamicPDF: Convert PDF To Image

Converts a PDF to images in DynamicPDF API.

```
POST https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/convert-pdf-to-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DynamicPDF `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/convert-pdf-to-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdf": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynamicPDFAPI/actions/convert-pdf-to-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdf": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pdf` | file | yes | The PDF document to convert to images. |
| `imageFormat` | list | no | The output image format. One of: `0`, `1`, `2`, `3`, `4`. |
| `pageCount` | number | no | How many pages to rasterize. Zero returns all pages. Example: `0`. |
| `startPageNumber` | number | no | The first page number to rasterize. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "horizontalDpi": 1,
      "images": [
        {
          "billedPages": 1,
          "data": "string",
          "height": 1,
          "pageNumber": "string",
          "width": 1
        }
      ],
      "verticalDpi": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string |  |
| `horizontalDpi` | number |  |
| `images[].billedPages` | number |  |
| `images[].data` | string |  |
| `images[].height` | number |  |
| `images[].pageNumber` | string |  |
| `images[].width` | number |  |
| `verticalDpi` | number |  |

## Native endpoint

Through the native DynamicPDF API, this operation is `POST /v1.0/pdf-image` (base URL `https://api.dpdf.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-pdf-to-image.md) for the provider-specific parameters and requirements.

