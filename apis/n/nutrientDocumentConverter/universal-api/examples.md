# Nutrient Document Converter Universal API Examples

These examples use the MindCloud API key and Nutrient Document Converter connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Convert Markdown to PDF

Converts Markdown to PDF in Nutrient.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/convert-markdown-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "markdown": "# Hello from Nutrient\\n\\nThis PDF was generated from Markdown."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentConverter/actions/convert-markdown-to-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "markdown": "# Hello from Nutrient\\n\\nThis PDF was generated from Markdown."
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
      "contentType": "string",
      "outputFile": "string"
    }
  ],
  "meta": {}
}
```

See the full [Convert Markdown to PDF action reference](actions/convert-markdown-to-pdf.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nutrientDocumentConverter/latest/actions/convert-markdown-to-pdf).
