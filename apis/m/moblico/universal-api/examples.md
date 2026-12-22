# Moblico Universal API Examples

These examples use the MindCloud API key and Moblico connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check User Exists



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moblico/actions/check-user-exists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moblico/actions/check-user-exists/run', {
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
      "message": "string",
      "statusType": 1
    }
  ],
  "meta": {}
}
```

See the full [Check User Exists action reference](actions/check-user-exists.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/moblico/latest/actions/check-user-exists).
