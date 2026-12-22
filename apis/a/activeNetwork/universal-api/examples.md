# Active Network Universal API Examples

These examples use the MindCloud API key and Active Network connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Assets

Finds activity assets in Active Network.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeNetwork/actions/search-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activeNetwork/actions/search-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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

See the full [Search Assets action reference](actions/search-assets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/activeNetwork/latest/actions/search-assets).
