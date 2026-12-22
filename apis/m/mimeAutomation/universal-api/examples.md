# Mime Automation Universal API Examples

These examples use the MindCloud API key and Mime Automation connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract Files From TNEF

Retrieves attachments from a TNEF-encoded file in Mime Automation.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-tnef/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "Paste base64-encoded TNEF content"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-tnef/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "Paste base64-encoded TNEF content"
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
      "content": "string",
      "fileName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Extract Files From TNEF action reference](actions/extract-files-from-tnef.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mimeAutomation/latest/actions/extract-files-from-tnef).
