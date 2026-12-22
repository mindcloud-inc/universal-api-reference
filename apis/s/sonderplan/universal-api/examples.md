# Sonderplan Universal API Examples

These examples use the MindCloud API key and Sonderplan connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Instance



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-instance/run', {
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
      "created": 1,
      "createdId": 1,
      "domain": "string",
      "name": "Ava Chen",
      "updated": 1,
      "updatedId": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Instance action reference](actions/get-instance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sonderplan/latest/actions/get-instance).

## Bulk Bookings



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/bulk-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/bulk-bookings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {}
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
      "delete": {},
      "save": {}
    }
  ],
  "meta": {}
}
```

See the full [Bulk Bookings action reference](actions/bulk-bookings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sonderplan/latest/actions/bulk-bookings).
