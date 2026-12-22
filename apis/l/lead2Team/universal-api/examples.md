# Lead2Team Universal API Examples

These examples use the MindCloud API key and Lead2Team connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Widget ID



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lead2Team/actions/get-widget-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lead2Team/actions/get-widget-id/run', {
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
      "key": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Widget ID action reference](actions/get-widget-id.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lead2Team/latest/actions/get-widget-id).
