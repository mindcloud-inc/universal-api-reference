# PBX Yeastar Universal API Examples

These examples use the MindCloud API key and PBX Yeastar connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Query PBX Information

Retrieves PBX information from PBX Yeastar.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/query-pbx-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/query-pbx-information/run', {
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
  "data": [
    {
      "data": {},
      "errcode": 1,
      "errmsg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Query PBX Information action reference](actions/query-pbx-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pBXYeastar/latest/actions/query-pbx-information).
