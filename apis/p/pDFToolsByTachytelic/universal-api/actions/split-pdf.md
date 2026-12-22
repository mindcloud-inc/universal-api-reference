# PDF Tools by Tachytelic: Split PDF



```
POST https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/split-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF Tools by Tachytelic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/split-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pdfFileContent": "Base64 PDF content",
    "splitType": "NumberOfPages"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFToolsByTachytelic/actions/split-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pdfFileContent": "Base64 PDF content",
      "splitType": "NumberOfPages"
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
| `splitType` | list | yes | How to split the PDF: NumberOfPages or SpecifiedRanges. One of: `0`, `1`. Default: `NumberOfPages`. |
| `pagesPerSplit` | number | no | Number of pages per output file when Split Type is NumberOfPages. Default: `1`. Example: `1`. |
| `pageRanges` | string | no | Page ranges to split by when Split Type is SpecifiedRanges, for example 1-2,4. Example: `1-2,4`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "SplitPdfs": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `SplitPdfs` | array<string> | Base64-encoded PDF files produced by the split operation. |

## Native endpoint

Through the native PDF Tools by Tachytelic API, this operation is `POST /split` (base URL `https://pdf.tachytelic.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/split-pdf.md) for the provider-specific parameters and requirements.

