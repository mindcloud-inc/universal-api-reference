# Qntrl Universal API Examples

These examples use the MindCloud API key and Qntrl connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Organization Details

Retrieves organization details from Qntrl.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-organization-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-organization-details/run', {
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
      "orgDomain": "string",
      "orgId": "string",
      "orgUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Organization Details action reference](actions/get-organization-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/qntrl/latest/actions/get-organization-details).
