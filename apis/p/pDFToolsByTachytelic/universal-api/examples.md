# PDF Tools by Tachytelic Universal API Examples

These examples use the MindCloud API key and PDF Tools by Tachytelic connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract PDF Pages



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

Example response:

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

See the full [Extract PDF Pages action reference](actions/extract-pdf-pages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pDFToolsByTachytelic/latest/actions/extract-pdf-pages).
