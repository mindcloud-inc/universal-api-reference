# Bulk24SMS Universal API Examples

These examples use the MindCloud API key and Bulk24SMS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## View Own Profile

Retrieves your user profile from Bulk24SMS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulk24SMS/actions/view-own-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulk24SMS/actions/view-own-profile/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [View Own Profile action reference](actions/view-own-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bulk24SMS/latest/actions/view-own-profile).
