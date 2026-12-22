# TPS API Universal API Examples

These examples use the MindCloud API key and TPS API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Screen Phone Numbers

Screens phone numbers against TPS and CTPS lists in TPS API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tPSAPI/actions/screen-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumbers": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tPSAPI/actions/screen-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumbers": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Screen Phone Numbers action reference](actions/screen-phone-numbers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tPSAPI/latest/actions/screen-phone-numbers).
