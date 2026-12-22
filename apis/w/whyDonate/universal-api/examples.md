# WhyDonate Universal API Examples

These examples use the MindCloud API key and WhyDonate connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Widget Styles



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-widget-styles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-widget-styles/run', {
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
      "data": {
        "styles": [
          {}
        ]
      },
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [List Widget Styles action reference](actions/list-widget-styles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/whyDonate/latest/actions/list-widget-styles).
