# Edworking Universal API Examples

These examples use the MindCloud API key and Edworking connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Notifications

Retrieves notifications from Edworking, optionally filtered by project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edworking/actions/list-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edworking/actions/list-notifications/run', {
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

See the full [List Notifications action reference](actions/list-notifications.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/edworking/latest/actions/list-notifications).
