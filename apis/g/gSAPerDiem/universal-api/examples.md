# GSA Per Diem Universal API Examples

These examples use the MindCloud API key and GSA Per Diem connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List CONUS M&IE Breakdown Rates

Retrieves CONUS M&IE breakdown rates from GSA Per Diem.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-mie-breakdown-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "year": "2026"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPerDiem/actions/list-conus-mie-breakdown-rates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "year": "2026"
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
      "breakfast": 1,
      "dinner": 1,
      "FirstLastDay": 1,
      "incidental": 1,
      "lunch": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

See the full [List CONUS M&IE Breakdown Rates action reference](actions/list-conus-mie-breakdown-rates.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gSAPerDiem/latest/actions/list-conus-mie-breakdown-rates).
