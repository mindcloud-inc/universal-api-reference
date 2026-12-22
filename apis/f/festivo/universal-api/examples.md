# Festivo Universal API Examples

These examples use the MindCloud API key and Festivo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Available Countries

Retrieves available country codes from Festivo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/festivo/actions/list-available-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/festivo/actions/list-available-countries/run', {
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
      "code": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Available Countries action reference](actions/list-available-countries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/festivo/latest/actions/list-available-countries).
