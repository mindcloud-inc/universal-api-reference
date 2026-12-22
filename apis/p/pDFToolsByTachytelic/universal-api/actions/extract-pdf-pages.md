# PDF Tools by Tachytelic: Extract PDF Pages



```
POST https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-pdf-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF Tools by Tachytelic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-pdf-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfFileContent": "Base64 PDF content",
    "pageRange": "1-3,7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-pdf-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfFileContent": "Base64 PDF content",
      "pageRange": "1-3,7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pdfFileContent` | string | yes | Base64-encoded PDF file content. Example: `Base64 PDF content`. |
| `pageRange` | string | yes | Page range to extract, for example 1-3,7. Example: `1-3,7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ExtractedPdf": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ExtractedPdf` | string | Base64-encoded PDF containing the requested pages. |

## Native endpoint

Through the native PDF Tools by Tachytelic API, this operation is `POST /extractpages` (base URL `https://pdf.tachytelic.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-pdf-pages.md) for the provider-specific parameters and requirements.

