# Google Analytics Universal API Examples

These examples use the MindCloud API key and Google Analytics connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Account Summaries



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAnalytics/actions/list-account-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAnalytics/actions/list-account-summaries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "account": "string",
      "displayName": "Ava Chen",
      "name": "Ava Chen",
      "propertySummaries": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Account Summaries action reference](actions/list-account-summaries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/googleAnalytics/latest/actions/list-account-summaries).
