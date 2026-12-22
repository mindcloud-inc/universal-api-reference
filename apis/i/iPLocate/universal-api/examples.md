# IPLocate Universal API Examples

These examples use the MindCloud API key and IPLocate connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Lookup Current IP



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-current-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-current-ip/run', {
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
      "abuse": {},
      "asn": {},
      "calling_code": "string",
      "city": "string",
      "company": {},
      "continent": "string",
      "country": "string",
      "country_code": "string",
      "currency_code": "string",
      "hosting": {},
      "ip": "string",
      "is_anycast": true,
      "is_eu": true,
      "is_satellite": true,
      "latitude": 1,
      "longitude": 1,
      "postal_code": "string",
      "privacy": {},
      "subdivision": "string",
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Lookup Current IP action reference](actions/lookup-current-ip.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iPLocate/latest/actions/lookup-current-ip).
