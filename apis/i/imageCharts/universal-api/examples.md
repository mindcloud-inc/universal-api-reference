# Image-Charts Universal API Examples

These examples use the MindCloud API key and Image-Charts connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Create Base64-Encoded Chart.js Image Chart

Creates a Base64-encoded Chart.js image chart with Image-Charts.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-base64-encoded-chart-js-image-chart/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chart": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-base64-encoded-chart-js-image-chart/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chart": "string"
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Base64-Encoded Chart.js Image Chart action reference](actions/create-base64-encoded-chart-js-image-chart.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/imageCharts/latest/actions/create-base64-encoded-chart-js-image-chart).
