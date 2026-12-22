# Cloudmersive Document Conversion: Convert HTML String to PDF

Converts an HTML string to PDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-html-string-to-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Document Conversion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-html-string-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "html": "<h1>Cloudmersive Document Conversion</h1>"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDocumentConversion/actions/convert-html-string-to-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "html": "<h1>Cloudmersive Document Conversion</h1>"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `html` | string | yes | HTML string to render into a PDF. Default: `<h1>Cloudmersive Document Conversion</h1>`. |
| `extraLoadingWait` | number | no | Optional extra wait time in milliseconds for dynamic content. Maximum is 30000. Default: `0`. |
| `includeBackgroundGraphics` | boolean | no | Optional. Set true to include background graphics in the PDF; default is true. Default: `true`. |
| `scaleFactor` | number | no | Optional scale factor percentage. Default is 100. Default: `100`. |
| `autoSanitize` | boolean | no | Optional. Automatically sanitize unsafe HTML elements. Default is true. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "outputFile": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `outputFile` | string | Converted PDF file content returned by Cloudmersive. |

## Native endpoint

Through the native Cloudmersive Document Conversion API, this operation is `POST /convert/web/html/to/pdf` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-html-string-to-pdf.md) for the provider-specific parameters and requirements.

