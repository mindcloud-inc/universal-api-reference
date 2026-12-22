# Memix Universal API Examples

These examples use the MindCloud API key and Memix connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate GIF Memix

Retrieves a generated GIF from Memix.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memix/actions/generate-gif-memix/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template_slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memix/actions/generate-gif-memix/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "template_slug": "string"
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

See the full [Generate GIF Memix action reference](actions/generate-gif-memix.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/memix/latest/actions/generate-gif-memix).
