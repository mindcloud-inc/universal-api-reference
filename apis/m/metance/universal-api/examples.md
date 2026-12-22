# Metance Universal API Examples

These examples use the MindCloud API key and Metance connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Company

Retrieves the current company from Metance.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-company/run', {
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
      "countryCode": "string",
      "id": 1,
      "logoPath": "string",
      "membersCount": 1,
      "name": "Ava Chen",
      "status": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current Company action reference](actions/get-current-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/metance/latest/actions/get-current-company).
