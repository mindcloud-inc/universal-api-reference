# Zillow Econ Universal API Examples

These examples use the MindCloud API key and Zillow Econ connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get region metadata

Retrieves region metadata from Zillow Econ.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-region-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stateCodeFIPS": "48"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-region-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stateCodeFIPS": "48"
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
      "municipalCodeFIPS": "string",
      "region": "string",
      "regionCity": "string",
      "regionCounty": "string",
      "regionID": 1,
      "regionMetro": "string",
      "regionState": "string",
      "stateCodeFIPS": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get region metadata action reference](actions/get-region-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zillowEcon/latest/actions/get-region-metadata).
