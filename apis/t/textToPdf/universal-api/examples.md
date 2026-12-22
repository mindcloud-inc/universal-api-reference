# Text to pdf Universal API Examples

These examples use the MindCloud API key and Text to pdf connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Download File

Retrieves a file from Text to PDF by file ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/download-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arguments": {},
    "arguments.fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/download-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "arguments": {},
      "arguments.fileId": "string"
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
      "data": {
        "content": {
          "mimetype": "string",
          "name": "Ava Chen",
          "s3url": "https://example.com"
        }
      },
      "error": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

See the full [Download File action reference](actions/download-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/textToPdf/latest/actions/download-file).

## Convert Text to PDF

Creates a PDF document from text in Text to PDF.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/convert-text-to-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arguments": {},
    "arguments.text": "string",
    "arguments.fileType": "txt"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/convert-text-to-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "arguments": {},
      "arguments.text": "string",
      "arguments.fileType": "txt"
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
      "data": {
        "file": {
          "mimetype": "string",
          "name": "Ava Chen",
          "s3url": "https://example.com"
        }
      },
      "error": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

See the full [Convert Text to PDF action reference](actions/convert-text-to-pdf.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/textToPdf/latest/actions/convert-text-to-pdf).
