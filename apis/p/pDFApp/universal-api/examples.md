# PDF-app Universal API Examples

These examples use the MindCloud API key and PDF-app connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Analyze File With AI

Retrieves AI analysis from a file in PDF-app.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/analyze-file-with-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/analyze-file-with-ai/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Analyze File With AI action reference](actions/analyze-file-with-ai.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pDFApp/latest/actions/analyze-file-with-ai).

## Add Watermark

Updates a PDF with a watermark in PDF-app.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/add-watermark/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFApp/actions/add-watermark/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileUrl": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"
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
      "creditsConsumed": 1,
      "creditsRemaining": 1,
      "job_id": "string",
      "message": "string",
      "presignedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Add Watermark action reference](actions/add-watermark.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pDFApp/latest/actions/add-watermark).
