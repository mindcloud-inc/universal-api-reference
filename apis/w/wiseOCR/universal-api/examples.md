# WiseOCR Universal API Examples

These examples use the MindCloud API key and WiseOCR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract Receipt Data From Text

Retrieves extracted receipt data from WiseOCR using text.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiseOCR/actions/extract-receipt-data-from-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiseOCR/actions/extract-receipt-data-from-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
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

See the full [Extract Receipt Data From Text action reference](actions/extract-receipt-data-from-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wiseOCR/latest/actions/extract-receipt-data-from-text).
