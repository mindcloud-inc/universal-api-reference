# Microsoft Clarity Universal API Examples

These examples use the MindCloud API key and Microsoft Clarity connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Project Live Insights

Retrieves project live insights from Microsoft Clarity.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftClarity/actions/get-project-live-insights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftClarity/actions/get-project-live-insights/run', {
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
      "information": [
        {}
      ],
      "metricName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Project Live Insights action reference](actions/get-project-live-insights.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/microsoftClarity/latest/actions/get-project-live-insights).
