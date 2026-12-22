# Icon Horse Universal API Examples

These examples use the MindCloud API key and Icon Horse connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Icon

Retrieves a website icon from Icon Horse by hostname.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iconHorse/actions/get-icon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hostname": "github.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iconHorse/actions/get-icon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hostname": "github.com"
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

See the full [Get Icon action reference](actions/get-icon.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iconHorse/latest/actions/get-icon).
