# FraudSentinel Universal API Examples

These examples use the MindCloud API key and FraudSentinel connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get IP Risk



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraudSentinel/actions/get-ip-risk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraudSentinel/actions/get-ip-risk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string"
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
      "flag": "string",
      "geo": "string",
      "ip": "string",
      "timestamp": 1,
      "userAgent": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get IP Risk action reference](actions/get-ip-risk.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fraudSentinel/latest/actions/get-ip-risk).
