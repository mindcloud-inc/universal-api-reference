# HIPAAtizer Universal API Examples

These examples use the MindCloud API key and HIPAAtizer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List All Locations

Retrieves all account locations from HIPAAtizer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hIPAAtizer/actions/list-all-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hIPAAtizer/actions/list-all-locations/run', {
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
      "address": "string",
      "createdAt": "string",
      "defaultScheduleId": "string",
      "description": "string",
      "email": "ava@example.com",
      "id": "string",
      "isDefault": true,
      "lat": 1,
      "lng": 1,
      "name": "Ava Chen",
      "phone": "string",
      "timeZoneId": "string"
    }
  ],
  "meta": {}
}
```

See the full [List All Locations action reference](actions/list-all-locations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hIPAAtizer/latest/actions/list-all-locations).
