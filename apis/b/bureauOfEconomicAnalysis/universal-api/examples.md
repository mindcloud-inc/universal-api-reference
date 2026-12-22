# Bureau of Economic Analysis Universal API Examples

These examples use the MindCloud API key and Bureau of Economic Analysis connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Dataset List

Retrieves available datasets from the Bureau of Economic Analysis.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-dataset-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-dataset-list/run', {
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
      "BEAAPI": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Dataset List action reference](actions/get-dataset-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bureauOfEconomicAnalysis/latest/actions/get-dataset-list).
