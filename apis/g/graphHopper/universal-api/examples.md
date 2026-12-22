# GraphHopper Universal API Examples

These examples use the MindCloud API key and GraphHopper connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Geocode Location

Retrieves geocoding results for a query in GraphHopper.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/get-geocode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/get-geocode/run', {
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
      "hits": [
        {}
      ],
      "locale": "string"
    }
  ],
  "meta": {}
}
```

See the full [Geocode Location action reference](actions/get-geocode.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/graphHopper/latest/actions/get-geocode).

## Create Custom Routing Profile

Creates a custom routing profile in GraphHopper.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/create-custom-routing-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestBody": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/create-custom-routing-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestBody": {}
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
      "bounds": {},
      "custom_model": {},
      "id": "string",
      "profile": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Custom Routing Profile action reference](actions/create-custom-routing-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/graphHopper/latest/actions/create-custom-routing-profile).
