# Ahrefs Universal API Examples

These examples use the MindCloud API key and Ahrefs connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Limits And Usage



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-limits-and-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-limits-and-usage/run', {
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
      "limits_and_usage": {
        "api_key_expiration_date": "2026-05-07T12:00:00.000Z",
        "subscription": "string",
        "units_limit_api_key": 1,
        "units_limit_workspace": 1,
        "units_usage_api_key": 1,
        "units_usage_workspace": 1,
        "usage_reset_date": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Limits And Usage action reference](actions/get-limits-and-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ahrefs/latest/actions/get-limits-and-usage).
