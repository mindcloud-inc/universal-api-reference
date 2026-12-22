# Bridge Interactive Platform Universal API Examples

These examples use the MindCloud API key and Bridge Interactive Platform connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List agents

Retrieves agent records from Bridge Interactive Platform.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "test"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/list-agents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "test"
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
      "MemberEmail": "ava@example.com",
      "MemberFullName": "Ava Chen",
      "MemberKey": "string",
      "MemberMlsId": "string",
      "MemberStatus": "string",
      "OfficeKey": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List agents action reference](actions/list-agents.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bridgeInteractivePlatform/latest/actions/list-agents).
