# Lookify Universal API Examples

These examples use the MindCloud API key and Lookify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Lookup Carrier



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lookify/actions/lookup-carrier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lookify/actions/lookup-carrier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nid": "string"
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
      "billingPeriod": "string",
      "billingPeriodUsage": 1,
      "carrier": "string",
      "country": "string",
      "nid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Lookup Carrier action reference](actions/lookup-carrier.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lookify/latest/actions/lookup-carrier).
