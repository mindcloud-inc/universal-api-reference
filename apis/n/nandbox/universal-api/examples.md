# nandbox Universal API Examples

These examples use the MindCloud API key and nandbox connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Download Media File

Retrieves a media file from nandbox by media ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nandbox/actions/download-media-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": "123456789.jpg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nandbox/actions/download-media-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": "123456789.jpg"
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
      "response": {}
    }
  ],
  "meta": {}
}
```

See the full [Download Media File action reference](actions/download-media-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nandbox/latest/actions/download-media-file).
