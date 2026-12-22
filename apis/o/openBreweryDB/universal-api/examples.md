# Open Brewery DB Universal API Examples

These examples use the MindCloud API key and Open Brewery DB connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Breweries

Retrieves breweries from Open Brewery DB.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openBreweryDB/actions/list-breweries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openBreweryDB/actions/list-breweries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "address_1": "string",
      "address_2": "string",
      "address_3": "string",
      "brewery_type": "string",
      "city": "string",
      "country": "string",
      "id": "string",
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "phone": "string",
      "postal_code": "string",
      "state": "string",
      "state_province": "string",
      "street": "string",
      "website_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Breweries action reference](actions/list-breweries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openBreweryDB/latest/actions/list-breweries).
