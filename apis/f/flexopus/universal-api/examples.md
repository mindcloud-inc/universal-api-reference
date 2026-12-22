# Flexopus Universal API Examples

These examples use the MindCloud API key and Flexopus connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Buildings

Retrieves a list of buildings from Flexopus.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-buildings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-buildings/run', {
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
      "data": [
        {
          "address": "string",
          "id": 1,
          "locations": [
            {
              "code": "string",
              "id": 1,
              "name": "Ava Chen"
            }
          ],
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Buildings action reference](actions/list-buildings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flexopus/latest/actions/list-buildings).

## Create Booking

Creates a new booking in Flexopus.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/create-booking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookableId": 1,
    "toTime": "2026-05-07T12:00:00.000Z",
    "userId": 1,
    "locationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/create-booking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookableId": 1,
      "toTime": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "locationId": 1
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
      "data": [
        {
          "bookable": {
            "id": 1,
            "name": "Ava Chen",
            "status": 1,
            "type": 1
          },
          "from": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "livemap": "string",
          "to": "2026-05-07T12:00:00.000Z",
          "user": {
            "email": "ava@example.com",
            "extensionAttributes": {},
            "id": 1,
            "name": "Ava Chen"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Create Booking action reference](actions/create-booking.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flexopus/latest/actions/create-booking).
