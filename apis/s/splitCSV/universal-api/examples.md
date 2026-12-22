# Split CSV Universal API Examples

These examples use the MindCloud API key and Split CSV connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Profile

Retrieves the current user profile from Split CSV.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/retrieve-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/retrieve-profile/run', {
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
      "defaultRetention": 1,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "perFileNotifications": true,
      "provider": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Profile action reference](actions/retrieve-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/splitCSV/latest/actions/retrieve-profile).

## Create Order

Creates a new file-processing order in Split CSV.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/create-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "https://raw.githubusercontent.com/cs109/2014_data/master/countries.csv",
    "method": "filecount"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/create-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "https://raw.githubusercontent.com/cs109/2014_data/master/countries.csv",
      "method": "filecount"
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
      "id": "string",
      "order": {
        "created": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "name": "Ava Chen"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Create Order action reference](actions/create-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/splitCSV/latest/actions/create-order).
