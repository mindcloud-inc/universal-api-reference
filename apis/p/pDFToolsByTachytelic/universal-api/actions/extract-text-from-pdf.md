# PDF Tools by Tachytelic: Extract Text from PDF



```
POST https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-text-from-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF Tools by Tachytelic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-text-from-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfFileContent": "Base64 PDF content"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/extract-text-from-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfFileContent": "Base64 PDF content"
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
| `startPage` | number | no | Optional page number to start text extraction from. Example: `1`. |
| `endPage` | number | no | Optional page number to stop text extraction at, inclusive. Example: `3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ExtractedText": "string",
      "ExtractedTextByPage": [
        {
          "Page": 1,
          "Text": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ExtractedText` | string | Combined text extracted from the selected PDF pages. |
| `ExtractedTextByPage` | array<object> | Text extracted from each page. |
| `ExtractedTextByPage[].Page` | number | Page number for this extracted text entry. |
| `ExtractedTextByPage[].Text` | string | Text extracted from this page. |

## Native endpoint

Through the native PDF Tools by Tachytelic API, this operation is `POST /extracttext` (base URL `https://pdf.tachytelic.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text-from-pdf.md) for the provider-specific parameters and requirements.

