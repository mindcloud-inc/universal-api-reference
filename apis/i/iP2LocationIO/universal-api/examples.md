# IP2Location IO Universal API Examples

These examples use the MindCloud API key and IP2Location IO connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get IP Geolocation



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationIO/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "8.8.8.8"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2LocationIO/actions/get-ip-geolocation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "8.8.8.8"
    }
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
      "as": "string",
      "asn": "string",
      "city_name": "Ava Chen",
      "country_code": "string",
      "country_name": "Ava Chen",
      "ip": "string",
      "is_proxy": true,
      "latitude": 1,
      "longitude": 1,
      "region_name": "Ava Chen",
      "time_zone": "string",
      "zip_code": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get IP Geolocation action reference](actions/get-ip-geolocation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iP2LocationIO/latest/actions/get-ip-geolocation).
