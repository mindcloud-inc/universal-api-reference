# SearchAPI - Google Search Universal API Examples

These examples use the MindCloud API key and SearchAPI - Google Search connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Usage

Retrieves current account usage details from SearchAPI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchAPIGoogleSearch/actions/get-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/searchAPIGoogleSearch/actions/get-account-usage/run', {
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
      "account": {},
      "api_usage": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Account Usage action reference](actions/get-account-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/searchAPIGoogleSearch/latest/actions/get-account-usage).
