# EODHD Universal API Examples

These examples use the MindCloud API key and EODHD connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Supported Exchanges

Retrieves supported exchanges from EODHD API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-supported-exchanges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-supported-exchanges/run', {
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
      "Code": "string",
      "Country": "string",
      "CountryISO2": "string",
      "CountryISO3": "string",
      "Currency": "string",
      "Name": "Ava Chen",
      "OperatingMIC": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Supported Exchanges action reference](actions/list-supported-exchanges.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eODHDAPI/latest/actions/list-supported-exchanges).
