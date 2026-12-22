# RUIAN Universal API Examples

These examples use the MindCloud API key and RUIAN connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get all layers and tables

Retrieves layers and tables from RUIAN API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/get-all-layers-and-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rUIANAPI/actions/get-all-layers-and-tables/run', {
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
      "layers": [
        {}
      ],
      "tables": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get all layers and tables action reference](actions/get-all-layers-and-tables.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rUIANAPI/latest/actions/get-all-layers-and-tables).
