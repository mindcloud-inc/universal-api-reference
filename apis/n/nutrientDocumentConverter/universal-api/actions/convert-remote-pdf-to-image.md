# Nutrient Document Converter: Convert Remote PDF to Image

Converts a remote PDF to images in Nutrient.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/convert-remote-pdf-to-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutrient Document Converter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/convert-remote-pdf-to-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfUrl": "https://example.com/document.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/convert-remote-pdf-to-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfUrl": "https://example.com/document.pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pdfUrl` | string | yes | Publicly reachable PDF URL. Example: `https://example.com/document.pdf`. |
| `format` | string | no | Image format to output. Default: `jpg`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageStart` | number | no | Zero-based first page to render. Default: `0`. |
| `pageEnd` | number | no | Zero-based last page to render; use -1 for all pages. Default: `0`. |
| `width` | number | no | Optional output width in pixels. Default: `768`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "outputFile": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string | Response content type. |
| `outputFile` | string | Generated image or ZIP binary response. |

## Native endpoint

Through the native Nutrient Document Converter API, this operation is `POST /build` (base URL `https://api.nutrient.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-remote-pdf-to-image.md) for the provider-specific parameters and requirements.

