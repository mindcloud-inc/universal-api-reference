# SCRNIFY.com Universal API Examples

These examples use the MindCloud API key and SCRNIFY.com connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Capture Screenshot or Video

Captures a screenshot or video with SCRNIFY.com.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-or-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "format": "0",
    "type": "0",
    "width": "1280"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sCRNIFYcom/actions/capture-screenshot-or-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "format": "0",
      "type": "0",
      "width": "1280"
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

See the full [Capture Screenshot or Video action reference](actions/capture-screenshot-or-video.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sCRNIFYcom/latest/actions/capture-screenshot-or-video).
