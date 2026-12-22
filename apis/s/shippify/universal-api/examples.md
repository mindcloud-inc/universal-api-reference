# Shippify Universal API Examples

These examples use the MindCloud API key and Shippify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Countries

Retrieves the list of supported countries from Shippify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/list-countries/run', {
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
      "createdAt": "string",
      "defaultCityId": 1,
      "defaultCityName": "Ava Chen",
      "id": 1,
      "isSaasVisible": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Countries action reference](actions/list-countries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/shippify/latest/actions/list-countries).

## Add Deliveries To Route

Adds deliveries to an existing route in Shippify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/add-deliveries-to-route/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "routeId": "string",
    "deliveries[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/add-deliveries-to-route/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "routeId": "string",
      "deliveries[]": ["string"]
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
      "code": "string",
      "data": {
        "jobs": [
          [
            {}
          ]
        ]
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Deliveries To Route action reference](actions/add-deliveries-to-route.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/shippify/latest/actions/add-deliveries-to-route).
