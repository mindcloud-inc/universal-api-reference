# Jitbit Helpdesk Universal API Examples

These examples use the MindCloud API key and Jitbit Helpdesk connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Attachment



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/get-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "fileId": 1,
      "fileName": "Ava Chen",
      "fileSize": 1,
      "issueId": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Attachment action reference](actions/get-attachment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/jitbitHelpdesk/latest/actions/get-attachment).
