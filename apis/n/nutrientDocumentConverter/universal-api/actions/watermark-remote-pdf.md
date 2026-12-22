# Nutrient Document Converter: Watermark Remote PDF

Adds a watermark to a remote PDF in Nutrient.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/watermark-remote-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutrient Document Converter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/watermark-remote-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfUrl": "https://example.com/document.pdf",
    "text": "CONFIDENTIAL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/watermark-remote-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfUrl": "https://example.com/document.pdf",
      "text": "CONFIDENTIAL"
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
| `text` | string | yes | Text to add as a watermark. Default: `CONFIDENTIAL`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `opacity` | number | no | Watermark opacity from 0 to 1. Default: `0.5`. |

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
| `outputFile` | string | Watermarked PDF binary response. |

## Native endpoint

Through the native Nutrient Document Converter API, this operation is `POST /build` (base URL `https://api.nutrient.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/watermark-remote-pdf.md) for the provider-specific parameters and requirements.

