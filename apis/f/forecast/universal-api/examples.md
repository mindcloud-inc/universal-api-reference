# Forecast Universal API Examples

These examples use the MindCloud API key and Forecast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Forecast

Generates forecasts in Forecast.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forecast/actions/generate-forecast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "SKU-12345",
    "data": {},
    "periods": "6",
    "frequency": "M",
    "data[].date": "2024-01-01",
    "data[].value": "120"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forecast/actions/generate-forecast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "SKU-12345",
      "data": {},
      "periods": "6",
      "frequency": "M",
      "data[].date": "2024-01-01",
      "data[].value": "120"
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
      "date": "2026-05-07T12:00:00.000Z",
      "forecast": 1,
      "lower": 1,
      "period": 1,
      "upper": 1
    }
  ],
  "meta": {}
}
```

See the full [Generate Forecast action reference](actions/generate-forecast.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/forecast/latest/actions/generate-forecast).
