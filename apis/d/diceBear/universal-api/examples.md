# DiceBear Universal API Examples

These examples use the MindCloud API key and DiceBear connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Avatar Metadata



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/get-avatar-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "styleName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/get-avatar-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "styleName": "Ava Chen"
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
      "options": {},
      "svg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Avatar Metadata action reference](actions/get-avatar-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/diceBear/latest/actions/get-avatar-metadata).
