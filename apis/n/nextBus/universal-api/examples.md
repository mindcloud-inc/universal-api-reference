# NextBus Universal API Examples

These examples use the MindCloud API key and NextBus connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Agencies

Retrieves transit agencies from NextBus.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/list-agencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/list-agencies/run', {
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
      "regionTitle": "string",
      "shortTitle": "string",
      "tag": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Agencies action reference](actions/list-agencies.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nextBus/latest/actions/list-agencies).
