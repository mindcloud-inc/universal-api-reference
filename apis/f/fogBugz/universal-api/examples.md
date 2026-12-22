# FogBugz Universal API Examples

These examples use the MindCloud API key and FogBugz connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Projects

Retrieves projects from FogBugz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-projects/run', {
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
      "fDeleted": true,
      "fInbox": true,
      "ixPersonOwner": 1,
      "ixProject": 1,
      "ixWorkflow": 1,
      "sEmail": "ava@example.com",
      "sPersonOwner": "string",
      "sPhone": "string",
      "sProject": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Projects action reference](actions/list-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fogBugz/latest/actions/list-projects).
