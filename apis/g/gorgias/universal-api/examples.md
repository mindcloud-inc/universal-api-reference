# Gorgias Universal API Examples

These examples use the MindCloud API key and Gorgias connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Account

Retrieves account details from Gorgias.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-account/run', {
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
      "created_datetime": "string",
      "current_subscription": {},
      "deactivated_datetime": "string",
      "domain": "string",
      "meta": {},
      "settings": [
        {}
      ],
      "status": {}
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Account action reference](actions/retrieve-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gorgias/latest/actions/retrieve-account).
