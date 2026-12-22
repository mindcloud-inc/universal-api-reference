# Precisely Universal API Examples

These examples use the MindCloud API key and Precisely connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Typeahead Locations

Finds address suggestions in Precisely by partial location input.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/precisely/actions/typeahead-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/precisely/actions/typeahead-locations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchText": "string"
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
      "address": {
        "addressLastLine": "string",
        "addressNumber": "string",
        "areaName1": "Ava Chen",
        "areaName3": "Ava Chen",
        "country": "string",
        "formattedAddress": "string",
        "mainAddressLine": "string",
        "placeName": "Ava Chen",
        "postCode": "string",
        "streetName": "Ava Chen"
      },
      "geometry": {
        "coordinates": [
          1
        ],
        "type": "string"
      },
      "ranges": [
        {}
      ],
      "totalUnitCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Typeahead Locations action reference](actions/typeahead-locations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/precisely/latest/actions/typeahead-locations).
