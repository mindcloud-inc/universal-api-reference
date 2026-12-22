# KYVE Universal API Examples

These examples use the MindCloud API key and KYVE connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Pools Parameters



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-pools-parameters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-pools-parameters/run', {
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
      "bundles_params": {},
      "funders_params": {},
      "global_params": {},
      "gov_params": {},
      "pool_params": {},
      "stakers_params": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Pools Parameters action reference](actions/get-pools-parameters.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kYVE/latest/actions/get-pools-parameters).
