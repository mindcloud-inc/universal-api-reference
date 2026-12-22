# Pdfless Universal API Examples

These examples use the MindCloud API key and Pdfless connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate PDF



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pdfless/actions/generate-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pdfless/actions/generate-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "downloadUrl": "https://example.com",
      "expires": "2026-05-07T12:00:00.000Z",
      "referenceId": "string",
      "templateId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Generate PDF action reference](actions/generate-pdf.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pdfless/latest/actions/generate-pdf).
