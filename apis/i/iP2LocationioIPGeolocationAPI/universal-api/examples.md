# IP2Location.io IP Geolocation Universal API Examples

These examples use the MindCloud API key and IP2Location.io IP Geolocation connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get IP Geolocation

Retrieves IP geolocation details from IP2Location.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/get-ip-geolocation/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/get-ip-geolocation/run', {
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
      "cityName": "Ava Chen",
      "countryCode": "string",
      "countryName": "Ava Chen",
      "ip": "string",
      "isProxy": true,
      "latitude": 1,
      "longitude": 1,
      "regionName": "Ava Chen",
      "timeZone": "string",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get IP Geolocation action reference](actions/get-ip-geolocation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iP2LocationioIPGeolocationAPI/latest/actions/get-ip-geolocation).
