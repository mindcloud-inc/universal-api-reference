# PDF Tools by Tachytelic: Merge PDFs



```
POST https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/merge-pdfs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF Tools by Tachytelic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/merge-pdfs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfFiles[]": "base64Pdf1,base64Pdf2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/merge-pdfs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfFiles[]": "base64Pdf1,base64Pdf2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pdfFiles[]` | array<string> | yes | Array of base64-encoded PDF files to merge. Accepts multiple values as an array. Example: `base64Pdf1,base64Pdf2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "MergedPdf": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `MergedPdf` | string | Base64-encoded merged PDF. |

## Native endpoint

Through the native PDF Tools by Tachytelic API, this operation is `POST /merge` (base URL `https://pdf.tachytelic.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-pdfs.md) for the provider-specific parameters and requirements.

