# Nutrient - PDF OCR Universal API Examples

These examples use the MindCloud API key and Nutrient - PDF OCR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## OCR Document

Retrieves a searchable PDF from Nutrient using OCR.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientPDFOCR/actions/ocr-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "Upload a scanned PDF or image file",
    "data.language": "english"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientPDFOCR/actions/ocr-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "Upload a scanned PDF or image file",
      "data.language": "english"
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
      "pdf": "string"
    }
  ],
  "meta": {}
}
```

See the full [OCR Document action reference](actions/ocr-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nutrientPDFOCR/latest/actions/ocr-document).
